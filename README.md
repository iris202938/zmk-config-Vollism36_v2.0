# zmk-config-Vollism36

## Scroll snap

The `zmk-scroll-snap` module is included through `config/west.yml` and applied after
the XY-to-scroll mapper on the trackball and split-input scroll layers. It aligns
scroll input to the nearest axis using the module's default thresholds and sampling
settings.

## Layout shift

The `zmk-layout-shift` module provides a runtime US-to-JIS keycode mapping. Toggle
it from the former `K_CALC` key on the `BLE` layer. The NICOLA `TILDE` combo uses
the original key-press behavior so its output is unchanged while the mapping is on.

The `&layout_shift_jis_on` and `&layout_shift_jis_off` behaviors force the mapping
on or off and can be added to Bluetooth profile-selection macros. Profile slots
are not assigned a layout yet; the existing selection behaviors remain unchanged.