# Phronesis brand assets

The original Phi symbol is preserved: a circle of radius 60, crossed by a vertical line from 20 to 180, both with stroke width 10 in a 200-unit canvas. The original lowercase `phronesis` wordmark and `FRAMEWORK` subtitle are retained.

## Palette

Software orange `#FF7037`; gradient `#FFC17E` → `#FF7037` → `#EF5429`; dark ink `#111820`; white `#FFFFFF`.

## Variants

| Asset | Use |
| --- | --- |
| `phronesis-banner.svg` | Approved 1600 × 400 README banner with original symbol |
| `lockup/lockup-horizontal.svg` | Original logo on the orange gradient |
| `lockup/lockup-vertical.svg` | Stacked logo on orange |
| `*-transparent.svg` | Dark artwork, transparent background |
| `*-dark.svg` | White artwork on dark ink |
| `*-light.svg` | White artwork, transparent background |
| `*-monochrome.svg` | Black artwork, transparent background |
| `symbol/symbol.svg` | Original symbol in dark ink |
| `symbol/symbol-color.svg` | Orange symbol for neutral backgrounds |
| `avatar/profile.svg` | Original symbol on orange |
| `favicon/` | Orange favicon, ICO, and monochrome Safari mask |
| `social/` | Open Graph 1200 × 630, Apple 180, Android 192/512 |
| `phronesis-master.svg` | Overview of logo and symbol sizes |

SVG sources are in `public/assets`, PNG exports in `public_png/assets`. PNG sizes: horizontal 2000 × 480; vertical 1200 × 1200; symbol/avatar 1024 × 1024; wordmark 1600 × 400; favicon 256 × 256; master 2000 × 2000. All listed SVG assets have PNG exports. Transparent variants preserve alpha.

## Regeneration and validation

From the assets repository, with Python and `rsvg-convert` on PATH:

```sh
python scripts/build-phronesis.py
python scripts/build-phronesis.py --sync
python scripts/build-phronesis.py --check --sync
```

`--sync` updates the sibling `branding`, `phronesis-framework`, `phronesis-web`, and organization profile assets. It only targets Phronesis. The original artwork and approved banner are kept in `sources/`. The older multi-brand `normalize-assets.py` is retained unchanged; it does not generate this orange package and should not be used to rebuild Phronesis.

The web's static metadata images use the exported favicon and Open Graph artwork. No remote font downloads are required.
