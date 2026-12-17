# Z-axis Input Shaping migration note

Marlin 2.1.3 adds `INPUT_SHAPING_Z`. The original supplied 2.1.2 configuration already enables X/Y shaping and uses:
- X: 66.6 Hz, damping 0.15
- Y: 57.1 Hz, damping 0.15

The port keeps those values unchanged and adds:
```cpp
#define INPUT_SHAPING_Z
#define SHAPING_FREQ_Z 40.0
#define SHAPING_ZETA_Z 0.15f
```

40 Hz / 0.15 is only Marlin's starting default, not a measured resonance value for this printer. The Sapphire Plus has belt-synchronized Z mechanics, so the Z frequency and damping must be measured and validated on the actual machine before treating them as calibrated. Do not enable FT Motion as part of this change.

Runtime tuning command (Marlin 2.1.3):
```gcode
M593 Z F<measured_frequency> D<damping>
M500
```

The runtime menu `SHAPING_MENU` is retained. Verify that the MKS TFT35 color UI exposes and correctly applies Z parameters after the Marlin build; otherwise a separate TFT firmware UI change is required.

Official release notes: https://github.com/MarlinFirmware/Marlin/releases/tag/2.1.3
