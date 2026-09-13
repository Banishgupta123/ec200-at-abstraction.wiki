# ec200-at-abstraction

A platform-independent C99 AT-command wrapper for **Quectel EC200U** cellular
modules. No RTOS, no SoC headers, no dynamic allocation — you supply three
UART callbacks and the library does the rest.

Current release: **v2.0.0**.

## Where things live

This wiki covers the things that don't fit in the repo's own docs —
integration walkthroughs and failure diagnosis. Everything else is in the
repository:

| You want | Look in |
|---|---|
| What the library is, quick start, module list | [`README.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/README.md) |
| Every function signature | [`docs/api.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/docs/api.md) |
| Doxygen HTML | `doxygen Doxyfile` → `docs/html/index.html` |
| What changed, breaking changes, migration | [`CHANGELOG.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/CHANGELOG.md) |
| **Known bugs, ranked and cited** | [`TECH_DEBT.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/TECH_DEBT.md) |
| Building, gates, hardware rig, module quirks | [`docs/DEVELOPMENT.md`](https://github.com/Banishgupta123/ec200-at-abstraction/blob/main/docs/DEVELOPMENT.md) |

## Wiki pages

- **[ESP-IDF Integration](ESP-IDF-Integration)** — three ways to pull the
  library in, the IDF 5.3 component-name split, and what it costs you.
- **[Porting to Other Platforms](Porting-to-Other-Platforms)** — the three
  callbacks, the read-callback contract that matters, measured memory
  footprint, and notes on Arduino / STM32 / bare metal.
- **[Troubleshooting](Troubleshooting)** — real failures seen on hardware
  and what actually caused them.

## Read this before you trust a green build

`TECH_DEBT.md` lists defects that are **shipped deliberately and documented**
rather than fixed. Several return `EC200_OK` with a wrong result. The ones
most likely to bite:

- `ec200_time_get_network()` (`AT+QLTS`) returns a year around 4026.
  `ec200_time_get()` (`AT+CCLK?`) is fine.
- `ec200_data_connect()` silently ignores your APN if the PDP context is
  already active — common on LTE, where cid 1 is up before you send anything.
- `ec200_mqtt_open()` arms TLS on `cfg->tcp_connect_id` but the session runs
  on `cfg->client_idx`. **Set both to the same value.**

## Design in one paragraph

One `ec200_handle_t` per module, held by one task — the library is **not
thread-safe**. Every call is synchronous and bounded by a timeout. Unsolicited
result codes (URCs) are dispatched through a registration table, so an
incoming MQTT message or SMS notification reaches your callback while you wait
on something else. Nothing is allocated at runtime; the handle is one struct
you declare yourself.

## Licence

MIT.
