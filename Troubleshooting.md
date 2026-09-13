# Troubleshooting

Failures actually seen bringing this library up against real EC200U hardware,
and what caused them.

---

## The module was working, now it answers nothing

**You pulsed PWRKEY.** PWRKEY is a **toggle**, not a power-on line. Pulsing it
while the module is running powers it **off**, and the code that did it then
reports the module as unresponsive — pointing at wiring or power, which are
fine.

**Fix:** always probe before pulsing.

```c
ec200_status_t st = ec200_init(&modem, tx, rx, dly, NULL);
if (st != EC200_OK) {
    pwrkey_pulse();          /* only now */
    /* re-probe for ~15 s; a cold boot takes several seconds */
}
```

After a `AT+QPOWD` power-down, recovery needs roughly 15 s of settle plus
retries, and the module comes back with **echo enabled** — `ec200_init()`
disables it again.

---

## Every AT call returns `EC200_ERR_BUSY`

A PPP session is still marked active. `ec200_at_*` refuses to touch the UART
while `_ppp_data_mode` is set, because incoming bytes are PPP frames, not AT
lines.

Call `ec200_ppp_escape()` (sends `+++`) and then `ec200_ppp_disconnect()`.

⚠️ Known defect (`TECH_DEBT.md` D1): if the escape trips the engine's
64-line storm guard on residual PPP bytes it returns `EC200_ERR_OVERFLOW`,
the flag is **not** cleared, and the handle stays wedged with no recovery
short of re-initialising it.

---

## Errors come back as `-1`, or as a number with no meaning

Two separate things.

**`ec200_at_last_cme_error()` returns `-1`.** That is correct and deliberate:
under `AT+CMEE=2` the module answers with *text*, not a number, so there is no
integer to return. Use:

```c
const char *why = ec200_at_last_error_text(&modem);  /* "Operation not allowed" */
```

**You get a bare number instead of text.** You are at `CMEE=0` or `1`. Send
`AT+CMEE=2` right after init. Some commands (`AT+QFLST`) return numeric codes
even at `CMEE=2` — both forms occur, which is why both accessors exist.

---

## Data connects, `EC200_OK`, but traffic goes to the wrong APN

`ec200_data_connect()` probes the context address first and **returns early if
the context is already up — without sending `AT+CGDCONT`**. Your `apn`, `type`
and PAP/CHAP credentials are silently discarded.

This is common on LTE: cid 1 is already active on the carrier's attach APN
before you send a single command.

**Fix:** force it down first, or drive the steps yourself.

```c
ec200_data_deactivate(&modem, 1);
ec200_data_connect(&modem, &ctx);
/* or: ec200_data_set_pdp() then ec200_data_activate() */
```

Also note the "already up" test compares against the IPv4 zero address only,
so an inactive IPv6 or IPv4v6 context may not be detected as down.
(`TECH_DEBT.md` A2.)

---

## MQTT over TLS connects in plaintext, or fails with no reason

`ec200_mqtt_open()` sends `AT+QMTCFG="ssl"` keyed on `cfg->tcp_connect_id`,
but the session runs on `cfg->client_idx`. If those two differ, TLS is armed
on one client while the session uses another.

**Fix:** set `tcp_connect_id` and `client_idx` to the same value. (`TECH_DEBT.md` A3.)

Also: the module **persists** the SSL flag across sessions, so a previous
MQTTS session can leave TLS enabled for a later plaintext connect. The library
now sets it explicitly on every open.

---

## TLS handshake fails, and every retry fails too

Two causes, often together.

**The socket id is still allocated.** `ec200_ssl_socket_open()` does not issue
`AT+QSSLCLOSE` on a failed handshake, so the module keeps `conn_id` held and
every retry on that id fails until you close it explicitly:

```c
if (ec200_ssl_socket_open(...) != EC200_OK) {
    ec200_ssl_socket_close(&modem, conn_id);   /* before retrying */
}
```

Note also that TLS sockets and plain TCP sockets **share one id space** on the
module — a TLS socket and a TCP socket cannot both use id 3.

**The clock is wrong.** Certificate validity is checked against module time.
Sync first (`ec200_time_sync_ntp()`), or set
`ec200_ssl_config_t::ignore_localtime`.

⚠️ Do **not** use `ec200_time_get_network()` (`AT+QLTS`) to check the clock —
it returns a year around 4026 (`TECH_DEBT.md` A1). `ec200_time_get()`
(`AT+CCLK?`) is correct.

---

## A failed ping takes the full timeout and reports `EC200_ERR_TIMEOUT`

Expected, and wrong. When a ping fails the module emits a single
`+QPING: <err>`, but the parser only recognises the 7-field success summary,
so it waits for a summary that never arrives.

You cannot currently distinguish "host unreachable" from "modem stopped
responding" through this API. (`TECH_DEBT.md` A5.)

---

## The command after a DNS lookup misbehaves

`ec200_tcp_dns_resolve()` reads only the first address of a multi-address
answer and leaves the remaining `+QIURC: "dnsgip"` lines in the UART. The next
command then parses them as its own response.

Seen in practice as a second lookup returning `EC200_ERR_PARSE` immediately
after a successful one. (`TECH_DEBT.md` A6.)

**Workaround:** resolve single-A-record hosts, or poll
`ec200_at_poll_urc()` briefly afterwards to drain the leftovers.

---

## `ec200_sms_list()` returns fewer messages than the inbox holds

The response buffer (`EC200_SMS_LIST_BUF_LEN`, 1024 bytes — roughly four
messages) caps it, not just your `max_msgs`. Over-long lines are **dropped
silently** and the call still returns `EC200_OK`, so a short count does not
mean a short mailbox.

Worse, a dropped body line lets the next `+CMGL:` header be parsed as the
previous message's text.

**Fix:** raise `EC200_SMS_LIST_BUF_LEN` at compile time (it is
`#ifndef`-guarded), or list in smaller status-filtered batches.
(`TECH_DEBT.md` C6.)

---

## HTTPS GET times out no matter what timeout I pass

`ec200_http_read()` waits a fixed 1 second for the `CONNECT` prompt and
ignores your `timeout_ms`. Over TLS that prompt is slow. The same defect was
found and fixed for `ec200_http_post()` but exists at this second call site.

Same class of problem in `ec200_file_upload()` (1 s wait, though the command
declares a 60 s module-side timeout) and `ec200_http_post()`'s post-body wait
(hardcoded 10 s). (`TECH_DEBT.md` B1–B3.)

---

## Build and tooling

**`idf.py fullclean` fails with `PermissionError`** — OneDrive or another
sync client holds locks inside `build/`. Delete the directory directly
(`rm -rf build` / `Remove-Item -Recurse -Force build`).

**`Build directory ... configured for project ...`** — the CMake cache belongs
to a different machine or path. Same fix: delete `build/`.

**`Failed to resolve component 'esp_driver_uart'`** — you are on IDF < 5.3,
where the component is still called `driver`. See
[ESP-IDF Integration](ESP-IDF-Integration#your-maincmakeliststxt).

**Flashing does nothing / the board goes silent** — flash over the ESP32-S3's
**native USB port** (`VID_303A PID_1002`), not an FTDI adapter. Also, do not
drive DTR on the native USB-Serial-JTAG: that requests download mode.

**Port busy** — a `tools/serial_hub.py` from an earlier session still owns it.
Stop it first.

---

## Reporting something not listed here

Check [`TECH_DEBT.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/TECH_DEBT.md)
first — it is a ranked list of known defects with file and line citations.
Otherwise open an issue with the AT exchange, ideally captured with
`AT+CMEE=2` enabled.
