# embedkit

![Version](https://img.shields.io/github/v/tag/Krzysiek-Mistrz/embedkit) [![CI](https://github.com/Krzysiek-Mistrz/embedkit/actions/workflows/ci.yml/badge.svg)](https://github.com/Krzysiek-Mistrz/embedkit/actions/workflows/ci.yml) ![License](https://img.shields.io/badge/license-Modified%20MIT-blue) ![C11](https://img.shields.io/badge/C-11-informational)

C lib 4 embedded systems practice, tested using GoogleTest
and subsequently used—without modifications—on an nRF52840 (via Zephyr / nRF Connect SDK).
Can be used also on other embedded systems like esp32 or stm32 platforms...

```
lib/        bits, ringbuf, fsm, debounce, frame_parser   <- #0 hardware deps
transport/  transport_t interface + mem (any platform) & tty (posix only) backends
examples/   demo_loopback, demo_tty_listen
tests/      GoogleTest-based tests
```

## Features

- `bits`: bit ops, field extract / insert, byte packing in both endians, CRC-8, CRC-16 and CRC-32
- `ringbuf`: SPSC ring buffer, safe from an ISR to the main loop on Cortex-M
- `fsm`: table driven state machine, state + event -> next state + action
- `debounce`: fixed interval input debouncer
- `frame_parser`: `0x7E | len | payload | crc8` as a byte by byte fsm, plus `frame_encode`
- `transport_t`: byte pipe between a codec and an interface, mem and tty backends included

## Architecture

![architecture](docs/img/architecture.png)

Source in [docs/architecture.puml](docs/architecture.puml).

## Supported platforms and requirements

| Platform | Status |
|---|---|
| PC, Linux | unit tests + demos in CI |
| nRF52840 via Zephyr / nRF Connect SDK | used w/o modifications, see below |
| STM32F407 via CubeMX HAL | framed echo over CAN & udp verified on hardware, see [Examples](#examples) |
| ESP32 | no hardware deps in `lib/`, not tried on hardware |

Requirements: a C11 compiler, GCC or Clang for the `__atomic_*` built-ins. CMake 3.20+ and GoogleTest for the tests,
system gtest is used if found, else it is downloaded.

## Installation

```cmake
# as a git submodule, CMake firmware or PC project
add_subdirectory(embedkit)
target_link_libraries(app PRIVATE embedkit)
```

`#include "embedkit.h"` pulls in the whole lib, or include only the headers u need, ie. `ringbuf.h`.

Tests and demos r built only when embedkit is the top project, `-DEMBEDKIT_BUILD_TESTS=OFF` and
`-DEMBEDKIT_BUILD_EXAMPLES=OFF` switch them off. Zephyr: see the sample below, add the sources by hand.

## Build and testing on PC

```bash
cmake -S . -B build -G Ninja
cmake --build build
ctest --test-dir build --output-on-failure
```

U can also use sanitizers 2 detect undefined behavior, memory leaks, and race conditions...

```bash
cmake -S . -B build-asan -G Ninja \
-DCMAKE_C_FLAGS="-fsanitize=address,undefined -g" \
-DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -g" \
-DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
# use -fsanitize=thread for testing the SPSC ring buffer
```

## Sample usage on nRF52840

Principle: The `lib/` directory contains no includes 4m Zephyr or any HAL. Hardware-specific components -> UART, GPIO, timers reside within the application layer and merely *invoke* the library. Structure:

```
workspace/
├── embedkit/lib/...
└── my_app/ 
├── CMakeLists.txt 
├── prj.conf 
└── src/main.c
```

`my_app/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_app)

set(LIB ${CMAKE_CURRENT_SOURCE_DIR}/../embedkit/lib)
target_sources(app PRIVATE 
src/main.c 
${LIB}/bits.c ${LIB}/ringbuf.c ${LIB}/fsm.c ${LIB}/debounce.c ${LIB}/frame_parser.c
)
target_include_directories(app PRIVATE ${LIB})
```

`prj.conf` (to start): `CONFIG_GPIO=y`, `CONFIG_SERIAL=y`, `CONFIG_UART_INTERRUPT_DRIVEN=y`, `CONFIG_LOG=y`.

Build and flash:

```bash
west build -b nrf52840dk/nrf52840 my_app
west flash
```

### Example: UART RX (ISR) -> ringbuf -> parser - main loop

```c
static uint8_t rx_storage[256];
static ringbuf_t rx_rb;
static uint8_t frame_buf[64];
static frame_parser_t parser;

static void uart_isr(const struct device *dev, void *user)
{ 
  uint8_t b; 
  while (uart_irq_update(dev) && uart_irq_rx_ready(dev)) { 
    if (uart_fifo_read(dev, &b, 1) == 1) { 
      ringbuf_push(&rx_rb, b);
    }
  }
}

int main(void)
{
  ringbuf_init(&rx_rb, rx_storage, sizeof rx_storage); 
  frame_parser_init(&parser, frame_buf, sizeof frame_buf, on_frame, NULL); 
  for (;;) {
    uint8_t b; 
    while (ringbuf_pop(&rx_rb, &b)) {
      frame_parser_feed(&parser, b); 
    }
    k_msleep(1); 
  }
}
```

## Examples

| File | What it does |
|---|---|
| `examples/demo_loopback.c` | encode a frame, push it through `transport_mem`, parse it back, built & run in CI |
| `examples/demo_tty_listen.c` | read frames from a serial port, `build/demo_tty_listen /dev/ttyACM0` |

On real hardware: [eth_prj](https://github.com/Krzysiek-Mistrz/stm32_simple_projects/tree/main/eth_prj), STM32F407 + LAN8720.
It wraps lwIP udp into a `transport_t` in `transport_udp.c` and echoes frames w/ `frame_parser`, embedkit comes in as a git submodule.

[can_prj](https://github.com/Krzysiek-Mistrz/stm32_simple_projects/tree/main/can_prj), STM32F407 + SN65HVD230.
Same echo over CAN, the backend is `transport_can.c`.

## Notes

- **SPSC Ringbuf**: Single-Producer, Single-Consumer. Works in an ISR -> main context on Cortex-M
(due to atomic 32-bit load/store operations). Having two producers (e.g., two threads pushing data)
would require a lock (`k_mutex` / `irq_lock`). Zephyr provides its own `ring_buf` implementation—it is
worth comparing how it addresses these same challenges.
- **Debounce**: Call `debounce_update()` at a fixed interval (e.g., every 5 ms using a `k_timer`).
- **Frame parser**: The CRC is calculated over the `len` and `payload` fields. There is no byte-stuffing; 
if an error occurs, the parser reverts to searching for the `0x7E` start byte.
- **Transport**: `transport_t` (`transport/`) is a byte pipe (`write`, `read`, `ctx`) between a codec and an iface, so
codecs like `frame_parser` dont care if bytes come from uart, tty or memory. Shipped backends: `transport_mem`
(loopback, any platform) & `transport_tty` (posix only, PC side). Hardware specific backends (e.g. `transport_can.c`)
live in ur app: they call HAL / Zephyr API inside `write` / `read` & fill a `transport_t`, the lib stays untouched.
In a Zephyr app add only `transport/transport.c` to `target_sources`.
- The compiler used for nRF is `arm-none-eabi-gcc` from the Zephyr SDK; the library utilizes
`__atomic_*` built-ins (GCC/Clang). If using a different compiler, replace these with `<stdatomic.h>`.

## Contributing

Issues & PRs welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

> Sidenote:
> This prj is hella old, I decided 2 post it now cause better then never type shit...  Like I always want the things I create 2 be perfect which in reality is never and can never be a case unortunately

Built with ❤️ using C/Cpp
Modified MIT License © 2023