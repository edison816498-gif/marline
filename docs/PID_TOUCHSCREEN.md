# PID touchscreen enablement (Marlin 2.1.3)

The supplied Sapphire Plus configuration already has:
- `PIDTEMP` enabled (hotend)
- `PIDTEMPBED` enabled (bed)
- `EEPROM_SETTINGS` enabled

The migration edit enables these existing Marlin menu options in the `#if ANY(PIDTEMP, PIDTEMPBED, PIDTEMPCHAMBER)` block of `Configuration.h`:

```cpp
#define PID_EDIT_MENU
#define PID_AUTOTUNE_MENU
```

This exposes PID editing and PID autotune in Marlin's Advanced Settings / Temperature menu when the selected LCD UI implements the Marlin menu. The MKS TFT35 color UI still needs an on-device UI verification; the Marlin-side options alone do not prove every TFT35 screen path is visible.

Official G-code fallback:
- Hotend: `M303 E0 S200 C8 U1`
- Bed: `M303 E-1 S60 C8 U1` (hotend should remain cold during bed tuning)
- Save: `M500`
- Inspect: `M503`

`U1` applies the calculated PID values in RAM; `M500` is still required to persist them. Tune at the temperature and fan conditions actually used. Do not start bed tuning until its sensor and heater are confirmed operational.

Official reference: https://marlinfw.org/docs/gcode/M303.html
