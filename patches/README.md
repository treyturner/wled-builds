# WLED Source Patches

This directory contains small patches that are applied to the checked-out
upstream WLED source before building. `scripts/apply_wled_patches.sh` applies
each `*.patch` file idempotently: it applies patches that still fit, accepts
patches that are already present, and fails if a patch no longer applies
cleanly.

These patches are intentionally narrow. They preserve mainline WLED behavior by
default and only change behavior for builds that opt into the new flags or use
the affected HUB75 path.

## `allow-256-matrix-dimension.patch`

### Need

The Lilygo T7 S3 MoonHub75 and Waveshare HUB75 targets can drive a 256x64 matrix
made from multiple HUB75 panels. WLED v16 rejects matrix dimensions above 255 in
`WS2812FX::setUpMatrix()`, which causes a valid 256-pixel-wide matrix to fall
back to 1D mode. Once that happens, 2D-only effects and matrix behavior are not
available even though the hardware and `MAX_LEDS` budget are otherwise valid.

The HUB75 bus constructor separately rejected a display whose pixel count was
exactly `MAX_LEDS`. A 256x64 chain is exactly the default ESP32 limit of 16,384,
so that boundary check left the otherwise-valid Waveshare bus disabled.

The same hard-coded 255 clamp is also used when loading dimensions from a
ledmap, so ledmap-provided matrix metadata would be narrowed in the same way.
The 2D setup page also capped each logical panel width and height input at 255,
so a firmware that accepted 256 still could not be configured through the UI.
Finally, the saved `Panel` width and height fields were 8-bit, which wrapped an
accepted value of 256 to zero while processing the form.

### Approach

The patch introduces `WLED_MAX_MATRIX_DIMENSION` in `wled00/const.h`, defaulting
to the upstream-compatible value of `255`. It then replaces the hard-coded `255`
checks in:

- `wled00/FX_2Dfcn.cpp`
- `wled00/FX.h`
- `wled00/FX_fcn.cpp`
- `wled00/bus_manager.cpp`
- `wled00/data/settings_2D.htm`
- `wled00/xml.cpp`

The custom Lilygo and Adafruit builds opt into
`-D WLED_MAX_MATRIX_DIMENSION=256` in `platformio_override.ini`. The upstream
Waveshare build opts in through its existing `WAVESHARE_S3_PINOUT` define.
`xml.cpp` exports the resulting build-time value into the 2D settings
JavaScript, and the page uses it for the generator and per-panel dimension
limits. Other targets continue to use WLED's default limit.

For HUB75, the patch also changes the pixel-count rejection from `>= MAX_LEDS`
to `> MAX_LEDS`, matching the global matrix and bus validation semantics and
allowing exactly 16,384 pixels.

### Removal Criteria

This patch can be removed if upstream WLED supports 256-wide matrix dimensions
directly, or if these HUB75 builds no longer need a 256-pixel-wide logical
matrix.

## `configurable-hub75-memory.patch`

### Need

Large HUB75 matrices consume substantial internal RAM for their DMA framebuffer.
Moving that framebuffer to PSRAM avoids the memory pressure, but the pinned
driver flushes the cache after every color-plane write. Full-frame updates then
become prohibitively slow.

### Approach

The patch adds `WLED_HUB75_LED_BUFFER_PSRAM`, an opt-in build setting that puts
WLED's separate HUB75 staging buffer in PSRAM.

The Waveshare target uses a 4-bit-per-channel internal DMA framebuffer and a
PSRAM staging buffer. `PIXEL_COLOR_DEPTH_BITS=4` is set in
`platformio_override.ini` so the driver's compile-time CIE lookup table and
framebuffer depth agree. Other HUB75 targets retain their existing behavior.

### Removal Criteria

This patch can be removed if upstream WLED exposes an equivalent staging-buffer
placement control, or if the target no longer needs those memory savings.
