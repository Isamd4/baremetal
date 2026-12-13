# Learning Bare-Metal STM32

This is a record of how I learned bare-metal programming on an **STM32F446ZE** (Cortex-M4) in late 2023.
I wrote every exercise against the registers directly, with no HAL, no LL drivers and no RTOS. The goal was to
understand what the vendor libraries do for you before relying on them.

The exercises are learning code, not a reusable driver library. They show how my understanding grew
step by step: from casting raw addresses to pointers, to struct overlays, to the CMSIS headers, to a small
UART driver split into its own module.

> **Where is the code?**
> The source lives on the [`stm32`](https://github.com/Isamd4/baremetal/tree/stm32) branch. `main` only holds this overview.
>
> ```sh
> git clone -b stm32 https://github.com/Isamd4/baremetal.git
> ```

---

## Hardware

| Item         | Value                                                          |
| ------------ | -------------------------------------------------------------- |
| MCU          | STM32F446ZETx (Cortex-M4F, 512 KB flash, 128 KB RAM)            |
| Board        | Nucleo-144 style board (NUCLEO-F446ZE)                          |
| LED          | User LED on **PB7**                                             |
| Button       | User button on **PC13**                                         |
| UART         | **USART2**: TX on **PA2** (AF7), 115200 8N1                      |
| Clock        | Default 16 MHz HSI with no PLL setup; APB1 = 16 MHz             |

> On Nucleo-144 boards the ST-LINK virtual COM port is wired to USART3, not USART2.
> To see the UART output, connect a USB-to-serial adapter to PA2 (and GND).

---

## What I worked through

The exercises are in the order I did them. Each one builds on the one before.

### 1. Raw registers

| Example               | What it teaches                                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `0_led_toggle_addr`   | Blinks PB7 using only `#define`d addresses: peripheral base → AHB1 → RCC / GPIOB → register offsets, accessed through `volatile` pointer casts. |
| `0_led_toggle_struct` | The same blink, but with hand-written `GPIO_STRUCT` / `RCC_STRUCT` overlays. This shows how CMSIS-style `GPIOB->ODR` access works under the hood. |

### 2. GPIO with CMSIS headers

| Example                 | What it teaches                                                                                          |
| ----------------------- | -------------------------------------------------------------------------------------------------------- |
| `02_gpio_output`        | Switches to the vendor `stm32f446xx.h` definitions and toggles PB7 through `ODR` (read-modify-write).      |
| `03_gpio_bit_set_reset` | Drives PB7 through `BSRR`, which sets and resets bits atomically without read-modify-write.               |
| `04_gpio_input_driver`  | Reads PC13 from `IDR` and mirrors its level onto the PB7 LED. The LED is on while PC13 reads low.          |

### 3. UART

| Example           | What it teaches                                                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `05_uart_tx`      | Brings up USART2 TX: GPIOA clock, PA2 alternate-function mode (AF7), USART2 clock, baud rate (`BRR = (f_pclk + baud/2) / baud`) and `CR1` TE/UE. Sends `'M'` repeatedly. |
| `06_uart_printf`  | Overrides `__io_putchar()` so that newlib's `printf()` writes to USART2.                                                                                      |
| `07_uart_modular` | Moves the UART driver into `Inc/uart.h` and `Src/uart.c`, which leaves `main.c` with only application code.                                                  |

### Shared code

`headers/CMSIS/` contains the ARM CMSIS core headers and the ST STM32F4xx device headers (`stm32f446xx.h`). Every example from `02_` onward uses them.

---

## Project layout

Each example is a separate STM32CubeIDE project with the same layout:

```
NN_example_name/
├── Src/                      main.c, syscalls.c, sysmem.c (+ driver .c files)
├── Inc/                      driver headers (07_ and later)
├── Startup/                  startup_stm32f446zetx.s   (vector table + Reset_Handler)
├── STM32F446ZETX_FLASH.ld    linker script (run from flash)
└── STM32F446ZETX_RAM.ld      linker script (run from RAM)
```

---

## Building and flashing

You need [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html), which bundles `arm-none-eabi-gcc` and the ST-LINK debugger.

1. Check out the `stm32` branch and open the repository folder as a CubeIDE **workspace**.
2. Run **File → Import → Existing Projects into Workspace** and select the example folders.
3. **Fix the include paths.** The projects currently point at an absolute path
   (`/home/isamd/Documents/Stm32f446_Baremetal_Workspace/headers/...`). In
   *Project → Properties → C/C++ Build → Settings → MCU GCC Compiler → Include paths*,
   replace it with `${workspace_loc}/headers/CMSIS/Include` and
   `${workspace_loc}/headers/CMSIS/Device/ST/STM32F4xx/Include`.
4. Build (`Ctrl+B`), then run it with the included `*.launch` debug configuration.

---

## References

- [STM32F446 Reference Manual (RM0390)](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf): register maps used throughout
- [STM32F446xC/E Datasheet](https://www.st.com/resource/en/datasheet/stm32f446mc.pdf): pinout and alternate-function table
- [Nucleo-144 User Manual (UM1974)](https://www.st.com/resource/en/user_manual/um1974-stm32-nucleo144-boards-mb1137-stmicroelectronics.pdf): board wiring
