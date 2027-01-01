# STM32H743 Board Documentation

Photos, schematics, datasheets and demo videos for affordable STM32H743-based
boards. MicroPython with LVGL runs on them with the firmware of
[copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards).

These boards are commonly available on Aliexpress for around 60 EUR and
feature an STM32H743 MCU with external SDRAM, QSPI flash, USB, UART and
RGB display output via the LTDC peripheral.

## Boards

### DEV190806042

| Feature | Specification |
|---------|---------------|
| MCU | STM32H743IIT6 (480 MHz Cortex-M7) |
| SDRAM | 32 MB, 32-bit bus @ 120 MHz |
| QSPI Flash | 32 MB (W25Q256) |
| Display | RGB 24-bit via LTDC (Port I/J/K) |
| Touch | GT911 via SoftI2C |
| USB | Full-Speed CDC |
| SD Card | No |

### FK743M5-XIH6

| Feature | Specification |
|---------|---------------|
| MCU | STM32H743XIH6 (480 MHz Cortex-M7) |
| SDRAM | 32 MB, 16-bit bus @ 120 MHz |
| QSPI Flash | 8 MB (W25Q64) |
| Display | RGB 24-bit via LTDC (mixed ports) |
| Touch | GT911 via SoftI2C |
| USB | Full-Speed CDC |
| SD Card | Yes (SDMMC1) |

### STM32H7_CORE

Available in two hardware revisions with different pin assignments.

| Feature | V1.0 | V1.3 |
|---------|------|------|
| MCU | STM32H743IIT6 (480 MHz Cortex-M7) | same |
| SDRAM | 32 MB, 16-bit bus @ 120 MHz | same |
| QSPI Flash | 16 MB (W25Q128) | same |
| Display | RGB via LTDC (scattered pins) | RGB via LTDC (different pin mapping) |
| Touch | GT911 via HW I2C4 | GT911 via SoftI2C |
| USB | Full-Speed CDC | same |
| SD Card | Yes (SDMMC2) | Yes (SDMMC1) |
| User LED | PC13 | PB0 (red), PB1 (green) |
| User Button | No | PA1 |

## Repository structure

```
├── DEV190806042/
│   ├── photos/
│   └── docs/
│   
├── FK743M5-XIH6/
│   ├── photos/
│   └── docs/
├── STM32H7_CORE/
│   ├── V1.0/
│   │   ├── photos/
│   │   └── docs/
│   └── V1.3/
│       ├── photos/
│       └── docs/
└── videos/
```

## Earlier pull requests

These boards were first proposed to the LVGL MicroPython projects in March
2026. Both pull requests are closed and were not merged:

- **Board definitions:** [lvgl/lv_micropython#105](https://github.com/lvgl/lv_micropython/pull/105)
- **LTDC/Touch driver:** [lvgl/lv_binding_micropython#407](https://github.com/lvgl/lv_binding_micropython/pull/407)

The boards are supported today by
[copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards).

## Display panels tested

| Panel | Resolution | Interface | Touch |
|-------|-----------|-----------|-------|
| IPS 1024x600 | 1024 x 600 | RGB 24-bit | GT911 |
| RGB043M2 | 800 x 480 | RGB 24-bit | GT911 |

## About the author

This repository is a personal project. Its author works at STMicroelectronics, which
makes the STM32H743 on these boards; the repository is not part of that work and uses no
information from it. It is not sponsored or endorsed by ST or by any other manufacturer
of the boards and chips named here; their names only identify the hardware.

It is not affiliated with or endorsed by MicroPython or LVGL, whose names belong to
their owners.

## License

Text, photos and videos in this repository are by Nunzio Raciti and are
released under the MIT License (see [LICENSE](LICENSE)).

The schematics and datasheets (the PDF files in the `docs/` folders) are not
mine and are not covered by the MIT License. They belong to their owners,
named in the `README.txt` next to each file where the owner is known, with
all rights reserved. They are here only as a reference for people who own
these boards.

If you own one of these documents and want it removed, write to
copper.e.code@gmail.com and I will remove it.
