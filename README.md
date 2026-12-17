# TwoTrees Sapphire Plus V3 — Marlin 2.1.3 port

This repository is being used to track the Marlin 2.1.3 migration for the user's TwoTrees Sapphire Plus V3 (MKS Robin Nano V1.2, MKS TFT35).

## Baseline received
- Original Marlin configuration files identify themselves as Marlin 2.1.2.
- Mainboard: `BOARD_MKS_ROBIN_NANO`.
- Display: `MKS_ROBIN_TFT35`, `TFT_COLOR_UI`, `TOUCH_SCREEN`.
- Existing X/Y input-shaping values must be preserved: X 66.6 Hz / 0.15 damping; Y 57.1 Hz / 0.15 damping.
- Existing PID calibration, motion tuning, steps/mm, driver definitions, and other machine-specific settings must be preserved unless explicitly changed.

## Approved configuration deltas (port work in progress)
- Probe offset: `{ 0, -44, -3.3 }` (X/Y unchanged).
- Marlin 2.1.3 adds `INPUT_SHAPING_Z`; Z shaping is intended, but its frequency must be measured/tuned on the belt-synchronized Z axis. A 40 Hz value is only a firmware starting default, not a validated machine resonance.

## Important unresolved hardware verification
- Hotend is a TZ V6 2.0 ceramic hotend. The exact thermistor model/table has not yet been verified from a manufacturer datasheet.
- Bed sensor identity must remain unchanged until verified.
- Do not lower MINTEMP or enable thermal protection with a guessed thermistor table. The requested ambient condition is down to -5 C.
- Thermal protection is currently disabled for hotend and bed in the supplied config; this is being treated as a safety-critical migration item, not silently altered.
- PID auto-tuning is supported by Marlin G-code (M303); a dedicated TFT35 touchscreen workflow requires a separately built and flashed MKS TFT firmware modification. It is not provided by the Marlin firmware binary alone.

## Build status
No Marlin 2.1.3 firmware binary has been built or validated yet. The supplied `Robin_nano35.bin` is an original baseline artifact and must not be mistaken for the new build. No printer flashing has been performed.
