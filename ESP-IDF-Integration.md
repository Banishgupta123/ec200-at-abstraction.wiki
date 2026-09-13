# ESP-IDF Integration

The repository doubles as an ESP-IDF component. Its root `CMakeLists.txt`
detects `ESP_PLATFORM` and calls `idf_component_register()` itself, so there
is no glue to write.

Verified in CI on **v5.2.2, v6.1 and latest**, target `esp32s3`.

---

## Three ways to add it

### 1. Component Manager (recommended)

In your project's `main/idf_component.yml`:

```yaml
dependencies:
  ec200-at-abstraction:
    git: "https://github.com/Banishgupta123/ec200-at-abstraction.git"
    version: "v2.0.0"
```

`idf.py build` fetches it. Then `#include "ec200.h"`.

Pin a tag, not a branch — `main` moves.

### 2. Git submodule

```sh
cd your-project
git submodule add https://github.com/Banishgupta123/ec200-at-abstraction.git \
    components/ec200-at-abstraction
cd components/ec200-at-abstraction && git checkout v2.0.0
```

Uses your own git credentials, so it also works for a private fork. Anything
under `components/` is picked up automatically.

### 3. Copy the sources

Drop `src/` and `include/` into a component you own. Zero tooling, no update
path. Fine for a vendored one-off.

---

## Your `main/CMakeLists.txt`

The library itself requires **no IDF component at all** — it is pure C99. Only
*your* callback code needs UART and GPIO, and those component names changed in
IDF 5.3, when the monolithic `driver` component was split into per-peripheral
`esp_driver_*` components.

If you support both sides of that split:

```cmake
if(IDF_VERSION_MAJOR GREATER 5 OR
   (IDF_VERSION_MAJOR EQUAL 5 AND IDF_VERSION_MINOR GREATER_EQUAL 3))
    set(MY_DRIVER_REQS esp_driver_uart esp_driver_gpio)
else()
    set(MY_DRIVER_REQS driver)
endif()

idf_component_register(
    SRCS "main.c"
    PRIV_REQUIRES ${MY_DRIVER_REQS} esp_hw_support
)
```

If you only target IDF ≥ 5.3, just use `esp_driver_uart esp_driver_gpio`.

> Getting this wrong produces
> `CMake Error: Failed to resolve component 'esp_driver_uart'` on older IDF.

---

## The three callbacks

```c
#define UART_NUM  UART_NUM_1

static int tx(const uint8_t *d, uint16_t n, void *ctx) {
    (void)ctx;
    return uart_write_bytes(UART_NUM, d, n);
}

static int rx(uint8_t *d, uint16_t n, uint32_t timeout_ms, void *ctx) {
    (void)ctx;
    return uart_read_bytes(UART_NUM, d, n, pdMS_TO_TICKS(timeout_ms));
}

static void dly(uint32_t ms, void *ctx) {
    (void)ctx;
    vTaskDelay(pdMS_TO_TICKS(ms));
}
```

`uart_read_bytes()` returns `0` when the timeout expires and `-1` only on a
real error — which is exactly the contract the library wants. See
[Porting to Other Platforms](Porting-to-Other-Platforms) for why that
distinction matters.

---

## Bring-up order

```c
ec200_handle_t modem;

/* 1. Probe FIRST. Only pulse PWRKEY if the module does not answer. */
ec200_status_t st = EC200_ERR_TIMEOUT;
for (int waited = 0; waited < 15000 && st != EC200_OK; waited += 1000) {
    st = ec200_init(&modem, tx, rx, dly, NULL);
    if (st != EC200_OK) vTaskDelay(pdMS_TO_TICKS(1000));
}
if (st != EC200_OK) { pwrkey_pulse(); /* then probe again */ }

/* 2. Verbose errors — the text is often the only diagnostic you get. */
ec200_at_send(&modem, "AT+CMEE=2", NULL, 0, 1000);

/* 3. Data, then whatever you need. */
ec200_pdp_context_t ctx = { .cid = 1, .type = EC200_PDP_TYPE_IP };
snprintf(ctx.apn, sizeof(ctx.apn), "internet");
ec200_data_connect(&modem, &ctx);
```

> **PWRKEY is a toggle, not a power-on.** Pulsing it while the module is
> already running powers it **off**. Always probe first. This is the single
> most common bring-up mistake — see [Troubleshooting](Troubleshooting).

---

## Do I have to compile the whole library?

Compile all of it; you link only what you call.

- The component builds to a static library. The linker pulls an object out of
  a `.a` only if you reference a symbol in it — never call `ec200_mqtt_*` and
  `ec200_mqtt.o` is never linked.
- ESP-IDF additionally builds with `-ffunction-sections -fdata-sections` and
  links with `--gc-sections`, so unused functions inside a linked object are
  dropped too.
- The modules are genuinely independent: each `src/ec200_<x>.c` includes only
  its own header plus `ec200_at.h` / `ec200_types.h`. There are no
  module-to-module dependencies. The only mandatory core is **`ec200.c` +
  `ec200_at.c`**.

What you pay regardless is **RAM**: `ec200_handle_t` is a fixed struct whether
you use one module or all of them. See
[Porting to Other Platforms](Porting-to-Other-Platforms#memory-footprint)
for the measured numbers.

To force it smaller, delete the `src/ec200_<module>.c` files you don't need
and remove them from the `SRCS` list in the root `CMakeLists.txt`. There is
no Kconfig selector for this today.

---

## Example project

[`examples/esp_idf/`](https://github.com/Banishgupta123/ec200-at-abstraction/tree/main/examples/esp_idf)
builds against the library via `override_path`.

```sh
cd examples/esp_idf
idf.py set-target esp32s3
idf.py build flash monitor
```

`main/CMakeLists.txt` selects one entry point:

- `ec200_test_harness.c` (default) — an exhaustive on-target API test, 227
  assertions across every module. **It sends two real SMS per run** when
  `main/test_secrets.h` defines `SMS_DEST`, and every reboot re-runs
  everything.
- `ec200_demo_main.c` — a smaller demo. Note it is not currently compiled by
  CI and pulses PWRKEY unconditionally; prefer the harness's bring-up code as
  a reference (`TECH_DEBT.md` E3).
