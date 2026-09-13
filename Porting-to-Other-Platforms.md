# Porting to Other Platforms

The library is C99 with no platform headers, no RTOS calls and no dynamic
allocation. Porting means writing three functions.

For ESP-IDF specifically, see [ESP-IDF Integration](ESP-IDF-Integration).

---

## The three callbacks

```c
ec200_status_t ec200_init(ec200_handle_t *h,
                          ec200_write_fn   write,
                          ec200_read_fn    read,
                          ec200_delay_fn   delay_ms,
                          void            *user_ctx);
```

### Write

```c
/* Return bytes accepted (short writes are retried), or <0 on fatal error. */
static int my_write(const uint8_t *data, uint16_t len, void *ctx);
```

Returning fewer bytes than asked is fine — the engine loops. Returning `0`
repeatedly is treated as backpressure: it delays and retries, then times out.

### Read — the one that matters

```c
/* Return >0 bytes read, 0 on TIMEOUT (no data), <0 on FATAL error only. */
static int my_read(uint8_t *data, uint16_t len, uint32_t timeout_ms, void *ctx);
```

**Returning `-1` for "nothing arrived" is the most common porting bug.** The
engine uses the `0` vs `<0` distinction to separate `EC200_ERR_TIMEOUT` from
`EC200_ERR_IO`. Get it wrong and every ordinary timeout looks like a dead
UART, and retry logic that would have worked gives up.

Returning **more** bytes than requested is treated as a defective callback and
yields `EC200_ERR_IO`.

### Delay

```c
static void my_delay_ms(uint32_t ms, void *ctx);
```

Busy-wait, `HAL_Delay`, `vTaskDelay` — anything that blocks for roughly that
long.

A template is in
[`examples/wrapper_template.c`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/examples/wrapper_template.c).

---

## Memory footprint

Measured with `sizeof` on a 64-bit host at v2.0.0:

| | Bytes |
|---|---|
| **`ec200_handle_t`** | **2888** |
| ├─ `_rx_buf` (line assembly) | 2048 |
| ├─ `_last_err_text` | 64 |
| └─ everything else | 776 |

The "everything else" is 3 callback pointers, `user_ctx`, an 8-entry URC
table (3 pointers each), error codes and flags. On a 32-bit MCU the pointers
halve, so expect **roughly 2.5 KB per handle**.

This is one static struct you declare — `ec200_handle_t modem;` — not a heap
allocation. It is the library's entire persistent RAM cost, and it does not
shrink if you use fewer modules.

Per-call structs, for sizing your own stack and statics:

| Type | Bytes |
|---|---|
| `ec200_mqtt_message_t` | 1596 |
| `ec200_sms_message_t` | 216 |
| `ec200_pdp_context_t` | 184 |

Stack peaks are bounded at build time with `-Wstack-usage=1280`; the SMS
functions are the deepest at roughly 1.2 KB.

### Shrinking it

`EC200_RX_BUFFER_SIZE` (2048) in `include/ec200_types.h` dominates. It is
sized for the longest single response line — a full `+CMGL` body, a
`+QHTTPREAD` header. 1024 is workable for non-SMS use.

⚠️ It is a plain `#define`, **not** `#ifndef`-guarded, so you cannot override
it from your build system today — you must edit the header. (The SMS buffers
`EC200_SMS_READ_BUF_LEN` and `EC200_SMS_LIST_BUF_LEN` *are* guarded and can be
overridden.)

---

## Integer width

The library assumes a **32-bit `int`** and does not currently say so.
`ec200_at_parse_int_field()` returns `int`, and it parses values that exceed
32767 — HTTP content lengths, `+QFLDS` free-space figures in the millions,
file sizes, clock fields.

On a 16-bit-`int` target (AVR) those wrap silently. Tracked as a portability
item in `TECH_DEBT.md`. **This has not been tested on any 16-bit target** —
it is a code-reading conclusion, not an observed failure.

32-bit targets (ARM Cortex-M, RISC-V, Xtensa) are unaffected.

---

## Arduino

It works, but the repo is not packaged as an Arduino library yet — there is no
`library.properties`, and the Arduino build system only adds `src/` to the
include path whereas this repo uses `include/` + `src/`. So today it is a
copy-in job: put both directories inside a library folder's `src/`, or add the
sources directly to your sketch folder.

The headers already carry `extern "C"` guards, so a `.ino` can include them
directly.

```cpp
static int tx(const uint8_t *d, uint16_t n, void *)  { return Serial1.write(d, n); }
static int rx(uint8_t *d, uint16_t n, uint32_t to, void *) {
    Serial1.setTimeout(to);
    return Serial1.readBytes(d, n);     // 0 on timeout — correct contract
}
static void dly(uint32_t ms, void *)   { delay(ms); }
```

`Stream::readBytes()` returns `0` on timeout and never negative, which matches
the read contract.

### Which boards

| Board | Verdict |
|---|---|
| Nano ESP32, Nano 33 IoT, Nano RP2040, Portenta, most STM32 cores | Fine |
| Mega 2560 (8 KB SRAM) | Handle fits, but AVR's 16-bit `int` applies |
| **Uno / Nano (ATmega328P, 2 KB SRAM)** | **No** |

The 328P cannot hold a 2888-byte handle in 2048 bytes of SRAM. Shrinking
`EC200_RX_BUFFER_SIZE` to 512 brings the handle to roughly 900 bytes, but
call-time stack (up to ~1.2 KB for SMS) plus the Arduino core's own buffers
still exceeds 2 KB. A very narrow subset might fit; it has not been attempted
or measured.

Flash is not the constraint — 32 KB is ample, and unused modules are
garbage-collected by the linker.

---

## Bare metal / other RTOS

Add every file in `src/` to your build and put `include/` on the include path.
No external dependencies beyond a C99 standard library (`stdint`, `string`,
`stdio` for `snprintf`/`sscanf`).

One handle per task. The library is **not thread-safe** — if two tasks must
talk to one modem, serialise them with your own mutex around the API calls.
