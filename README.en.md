# Pixel Rhythm

**Five pixel appearances for DeskOrder's rhythm bars** · [Chinese README](README.md)

A declarative `appearance` pack (`payload.visualizers`) that turns the media player's rhythm bars into
pixel blocks. Pure data — no code, no network, no file access. Install, enable, and it applies immediately.

![LED Matrix](preview-1.png)

## The five styles

| # | Style | id | One-liner |
|---|---|---|---|
| 01 | LED Matrix | `led-matrix` | Dot-matrix screen + ghost cells + 1-cell peak hold (recommended default) |
| 02 | Block Stack | `block-stack` | 10 px solid blocks, 8 steps, no grid lines |
| 03 | Dither Ramp | `dither-ramp` | Four moss-green tones + 4×4 ordered dithering |
| 04 | Binary Pulse | `binary-pulse` | On/off only, 10 Hz top-cell flicker |
| 05 | VFD Gauge | `vfd-gauge` | 6×3 segments + 1 px glow, no horizontal tick lines |

![All five](screenshots/00-overview.png)

### 01 LED Matrix (`led-matrix`)

6×6 cells / 2 px gap, 43 × 14 at 100% DPI; 14 levels; ghost cells drawn cell-by-cell at 5.5%;
600 ms peak hold shown as one same-hue cell above the bar.

![LED Matrix](screenshots/01-led.png)

### 02 Block Stack (`block-stack`)

10×10 / 3, 26 × 8; 8 steps; solid blocks only, top 2 px lighter and right 2 px darker.

![Block Stack](screenshots/02-block.png)

### 03 Dither Ramp (`dither-ramp`)

8×4 / 4×0, 29 × 28; four moss tones with 4×4 ordered dithering on the top half-cell.

![Dither Ramp](screenshots/03-dither.png)

### 04 Binary Pulse (`binary-pulse`)

4×4 / 2×1, 57 × 22; strictly on/off, top cell flickers at 10 Hz to fake a half level.

![Binary Pulse](screenshots/04-binary.png)

### 05 VFD Gauge (`vfd-gauge`)

6×3 / 3×4, 38 × 16; 16 levels; 1 px / 10% glow; lit and ghost cells are separated per cell, no
horizontal ticks; wrapped in a 2 px rounded window frame.

![VFD Gauge](screenshots/05-vfd.png)

## Pixel chrome (on by default)

Selecting any pixel style also pixelates the player chrome:

- **Divider**: 1 px line → 3 px blocks with 2 px gaps
- **Control icons**: vector strokes → built-in 7×7 pixel glyphs (prev / play-pause / next)
- **Title**: 15 → 13.5 px with a dotted pixel underline (colored by the brightest stop of the style ramp)

All three live in each `visualizers/*.json` under `chrome`; all five styles ship with them on, and a pack
author can turn any of them off per style.

| Before: native chrome | After: pixel chrome (default) |
|---|---|
| ![Native chrome](screenshots/06-chrome-off.png) | ![Pixel chrome](screenshots/07-chrome-on.png) |

## Colors

The pack palette (`palette.ramp`) is used by default. The player's properties panel has an
**"Override pack colors"** switch: single color / gradient / auto color cycling all work, and the number of
bands stays the same as the pack (4 for dither, 16 for VFD). Both ends of the ramp can still be replaced by
the host's cover-accent feature.

| Single `#FF8A1F` | Gradient `#FFC24A → #FF3D9A` |
|---|---|
| ![Single color](screenshots/08-colors-single.png) | ![Gradient](screenshots/09-colors-gradient.png) |

## Animated

![LED Matrix animation](screenshots/demo-led.gif)

![Dither Ramp animation](screenshots/demo-dither.gif)

## Install

Requires **DeskOrder 1.2.4 or newer** (`payload.visualizers` landed in that version).

1. Download `appearance-pixelbars-1.0.0.dopkg` from the [Releases](https://github.com/Three-Freezen/DeskOrder-Plugin-PixelRhythm/releases) page;
2. DeskOrder → Plugins → **Import from file…** and pick the `.dopkg`;
3. Install and **enable** the pack;
4. Right-click the player → **Settings** → *Bars* section → **Bar style** and pick one.

The first entry is always the built-in bars, so you can switch back at any time; each player instance
picks its own style.

![Properties panel](screenshots/10-panel.png)

Disabling/uninstalling the pack removes the five entries from the dropdown and reverts to the built-in bars;
the saved selection is kept and restored when the pack is enabled again.

## Details

- **Pure data**: no DLLs, no windows, no file access; `permissions` is empty.
- **Geometry**: cell size and gap are adjustable in pixel mode; bar count / width / corner style are derived
  from the cells and greyed out in the panel.
- **Chrome**: block divider / pixel icons / dotted title underline can each be disabled in the style JSON.
- **Fallback**: host older than 1.2.4 refuses the pack; disabling the plugin falls back silently.

## Package contents

```text
appearance-pixelbars-1.0.0.dopkg
├─ plugin.json               kind: appearance / apiVersion 0 / minAppVersion 1.2.4
├─ icon.png                  256×256
├─ preview-1.png             16:10 market preview (LED Matrix)
├─ preview-2.png             16:10 market preview (Dither Ramp)
├─ README.md
└─ visualizers/              five style JSON files
```

Installed keys look like `pack:three-freezen.pixel-rhythm:<id>`.

## Compatibility

- DeskOrder **1.2.4+**, Windows 10/11.
- Appearance API `apiVersion: 0`, declarative, **no signing required**, no restart.
- Measured at 125% DPI: LED Matrix 43 × 14 (8 device px cells + 2 px gaps), VFD Gauge 39 × 16; no
  right-edge clipping.

## Version

- **1.0.0** — first release: five bar appearances + pixel chrome + overridable palette.
  Also includes the per-cell split (ghost cells, same-hue peak cell, VFD ticks removed) and the 125% DPI
  rounding fix.

## Development

- Design boards, generators and device screenshots live in the host repo under `UI重构/像素律动/`;
- Author-facing spec: [`PLUGIN-SPEC.md` §4.2](https://github.com/Three-Freezen/DeskOrder-Plugins/blob/main/PLUGIN-SPEC.md);
- Repack with `plugin-community/tools/build-pixelbars.ps1` (a `.dopkg` is a zip with `plugin.json` at the root).

## License

Apache-2.0 · by Three-Freezen
