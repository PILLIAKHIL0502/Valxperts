# ValXperts Logo Package v1.0

Everything here was derived from the source wordmark: the artwork was lifted off its
dark background (edges unmatted, so no dark halo survives on light surfaces) and
re-traced to vector. Nothing was redrawn by eye.

## Pick the right file

| Situation | File |
|---|---|
| Website, app, anything that scales | `07-vector/valxperts-wordmark-on-dark.svg` or `-on-light.svg` |
| Dark background, raster needed | `02-transparent/valxperts-wordmark-on-dark.png` |
| Light background, raster needed | `02-transparent/valxperts-wordmark-on-light.png` |
| One-colour print, engraving, stamps, fax-grade docs | `03-monochrome/` |
| App icon / favicon / avatar | `04-icon/`, `05-favicon/` |
| LinkedIn, X, OG cards, slide covers | `06-social/` |

`07-vector/valxperts-wordmark-currentcolor.svg` inherits the CSS `color` of its parent for
the letters while keeping the gradient X. Useful for dark-mode toggles: one file, both themes.

## Folders

- **01-primary** - the finished lockup on its own plate (dark, paper, pure white)
- **02-transparent** - wordmark with a real alpha channel, two letter colours
- **03-monochrome** - single-colour wordmark, white and black
- **04-icon** - the X on its own, plus 1024px app-icon tiles
- **05-favicon** - 16 to 512px, `favicon.ico`, apple-touch, manifest, head snippet
- **06-social** - LinkedIn banner, X header, OG card, avatars, slide cover
- **07-vector** - SVG masters and `tokens.css`

## Colour

| Name | Hex | Role |
|---|---|---|
| Deep Ink | `#070B14` | Background, dark lockups, body text on light |
| Signal Blue | `#1F81B7` | Top of the X gradient; links, primary actions |
| Verify Teal | `#199E92` | Foot of the X gradient; charts, secondary accents |
| Pass Green | `#16B082` | The full stop. Status: compliant / approved. Sparingly |
| Paper | `#F4F7F7` | Light background, wordmark on dark |

The X gradient is vertical: Signal Blue at the top, Verify Teal at the foot.

## Rules worth keeping

- Clear space on all four sides equals the height of the X. Nothing enters it.
- Minimum width: 120px / 32mm for the wordmark, 24px / 8mm for the icon alone.
- Do not recolour the X, rotate the gradient, or drop the full stop.
- Do not stretch, skew, outline, or add shadow or glow.
- Do not place the colour wordmark on a mid-tone or busy background. Use the monochrome file.
- Do not re-type the name in another font. Use the supplied files.

See `brand-sheet.pdf` for the one-page version to hand to anyone else.

## Known limits

The vector files are a trace of a raster source, not the original type. They are accurate to
roughly a third of a pixel at the source resolution, which is invisible at any real size,
but the curves are traced rather than the original font outlines. If you ever find the
typeface the wordmark was set in, resetting the type would give marginally cleaner curves at
billboard scale. For every normal use, these are fine.
