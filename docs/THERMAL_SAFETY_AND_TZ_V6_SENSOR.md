# TZ-V6 2.0 sensor and cold-environment safety

## Verified hardware information

The TZ-V6 2.0 kit manual identifies the supplied hotend thermistor as **NTC 100K Beta 3950 (1%)** and recommends a Generic 3950 profile. The manual lists a stable operating range up to 300 C. This is distinct from the Sapphire Plus bed thermistor.

Marlin 2.1.3 thermistor table 11 is a 100 kOhm, Beta 3950 K table with a 4.7 kOhm pull-up and covers temperatures down to -27 C. Table 13 is Beta 4100 K, so it is not the appropriate nominal match for the TZ-V6 2.0's stated Beta 3950 sensor. The user's prior hotend setting was type 1 (Beta 4092 K), so the migration-prep configuration now selects type 11 for the replacement hotend. The bed sensor remains type 1.

## Cold ambient settings prepared

The user's stated lowest ambient target is -5 C. The migration-prep configuration sets:
- `HEATER_0_MINTEMP -10` for the Beta 3950 hotend sensor (table 11 extends to -27 C).
- `BED_MINTEMP -10` while retaining the original bed sensor type 1 (table 1 extends to -15 C).
- `THERMAL_PROTECTION_HOTENDS` and `THERMAL_PROTECTION_BED` enabled.

These thresholds are below the stated ambient target with margin, while retaining Marlin's low-temperature sensor fault detection. They must still be checked against actual cold readings on the physical machine before regular use.

## PID implications

Existing PID coefficients are preserved in the migration-prep files. Because the hotend thermistor table changes from type 1 to type 11, the hotend temperature reading curve changes; run hotend PID autotune again after confirming the cold reading is plausible. The touchscreen configuration enables `PID_EDIT_MENU` and `PID_AUTOTUNE_MENU`.

## Firmware status

The attached migration-prep configuration files are still based on Marlin 2.1.2. They are not a Marlin 2.1.3 build and must not be flashed. The Marlin 2.1.3 source migration, compile, and on-device validation remain pending.

## References

- TZ-V6 2.0 manual: https://manuals.plus/ae/1005008683533314
- Marlin 2.1.3 thermistor table 11: https://github.com/MarlinFirmware/Marlin/blob/2.1.3/Marlin/src/module/thermistor/thermistor_11.h
- Marlin 2.1.3 thermistor table 13: https://github.com/MarlinFirmware/Marlin/blob/2.1.3/Marlin/src/module/thermistor/thermistor_13.h
- Marlin 2.1.3 Sapphire Plus example configuration: https://github.com/MarlinFirmware/Configurations/tree/import-2.1.x/config/examples/Two%20Trees/Sapphire%20Plus
