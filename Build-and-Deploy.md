# Build and Deploy

## Prerequisites

The project is built with the Raspberry Pi Pico SDK and targets `PICO_BOARD=pico2`.
The generated build artifacts are stored in `build/`.
I recommend working in VSCode with the Pico extension as it handles the Pico SDK for you.

## Flash / run

If using VSCode with the Pico extension, flashing the board is as easy as pressing "Run" in the bottom-right once the Pico has been connected in write-enable mode. One of my goals for 27 would personally be over-the-air updates so we didn't have to connect directly to the DAQ all the time but that's for a future steward.

## Useful notes

- `pico_enable_stdio_usb(FS26-DAQ 1)` enables USB serial output.
- `pico_enable_stdio_uart(FS26-DAQ 0)` disables default UART stdio so the GPS UART can stay dedicated.
- `pico_add_extra_outputs(FS26-DAQ)` generates UF2 and other standard Pico build artifacts.
