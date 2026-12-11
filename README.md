# cosmos-keyboard

[![Build](https://github.com/BetaISyn5243/cosmos-keyboard/actions/workflows/build.yml/badge.svg)](https://github.com/BetaISyn5243/cosmos-keyboard/actions/workflows/build.yml)

ZMK firmware for my hand-wired, 3D-printed curved split keyboard: two nice!nano compatible
nRF52840 boards connected over Bluetooth LE. A personal build, still being refined.

## Hardware

- Curved key wells, MX switches, one EC11 rotary encoder per half
- 5 x 7 matrix per half (14 GPIO including the encoder)
- LiPo battery in each half
- Case designed with the Cosmos keyboard generator (model files are not part of this repository)

## Firmware

- A custom shield (`boards/shields/cosmotylv1`) with separate pin maps per half, matching the hand wiring
- Layers for navigation, numbers and symbols, nvim commands and media, gaming and one-hand numpad
- Combos, including a deliberately awkward one that opens the bootloader layer
- ZMK Studio enabled on the left (central) half
- NFC pins P0.09/P0.10 reused as GPIO
- Power settings chosen by trial: TX power +8 dBm, deep sleep after 15 minutes

## Build

GitHub Actions builds the `.uf2` files for both halves and a settings reset image; download them from
the latest run's artifacts. Double-tap reset on the board and copy the matching file to the USB drive.

This is a cleaned copy of a private working repository.

## License

MIT
