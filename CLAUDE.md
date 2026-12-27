# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

ZMK firmware configuration for a Lily58 split keyboard. Hardware: nice!nano v2 controllers, nice!view displays, EC11 rotary encoder on each half.

## Building Firmware

Firmware is built via GitHub Actions — push to the repo and download artifacts from the Actions tab. There is no local build setup; the workflow uses the official ZMK build pipeline:

```
# Triggered automatically on push, or manually via workflow_dispatch
# Artifacts: lily58_left-nice_nano_v2-zmk.uf2, lily58_right-nice_nano_v2-zmk.uf2, settings_reset-nice_nano_v2-zmk.uf2
```

To flash: put the nice!nano into bootloader mode (double-tap reset), it mounts as a USB drive, then copy the `.uf2` file onto it.

## Repository Structure

- `config/lily58.conf` — Kconfig options (BLE, power, encoder, display settings)
- `config/lily58.keymap` — Keymap with layers and combos (devicetree syntax)
- `config/west.yml` — ZMK dependency pinned to `v0.3`
- `build.yaml` — Defines the three build targets (left, right, settings_reset)

## Split Keyboard Architecture

- **Left side = BLE central**: connects to the host (PC/phone). Set by `ZMK_SPLIT_ROLE_CENTRAL` default in the stock lily58 shield's `Kconfig.defconfig`
- **Right side = BLE peripheral**: connects to the left side only
- Both halves use the `nice_view_adapter nice_view` shield for the display
- The left half includes the `studio-rpc-usb-uart` snippet enabling ZMK Studio over USB

## Keymap Layers

| Index | Name   | Activated by        |
|-------|--------|---------------------|
| 0     | BASE   | default             |
| 1     | NAV    | hold left thumb key |
| 2     | SYMBOL | hold right thumb key|
| 3     | MOUSE  | both thumb keys held (mo 3 on both NAV and SYMBOL) |

Each half has an EC11 encoder. The stock shield defines only `left_encoder` (enabled on both halves, since it has no `status = "disabled"`), so both knobs were sensor index 0 and always hit the first `sensor-bindings` entry. `config/lily58.keymap` now defines a `right_encoder` node (same pins — mirrored PCB) and lists both in `&sensors`: left = sensor index 0, right = index 1. `config/lily58_right.overlay` enables `right_encoder` and disables `left_encoder`; `config/lily58_left.overlay` disables `right_encoder`. ZMK concatenates these per-shield overlays before the shield's own dtsi, so they must target nodes by path (`/encoder_left`, `/encoder_right`), not by label — top-level `&label` references there fail with "undefined node label". Each layer's `sensor-bindings` binds the two indices independently (left: volume up/down; right: page up/down).

## Key Config Options

`CONFIG_ZMK_SLEEP` and `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` control deep sleep on the peripheral. Deep sleep can cause the left side to fail to reconnect after waking — if the left side goes offline and requires a power cycle, investigate these settings first.

ZMK version is pinned in `config/west.yml`. To upgrade, change the `revision` field and update the workflow ref in `.github/workflows/build.yml` to match.
