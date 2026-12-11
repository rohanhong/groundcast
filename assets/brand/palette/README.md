# Groundcast palette

Generated from `../brand.tokens.json` by `python -m groundcast.icon`; do not
edit. `palette.json` holds the resolved colours the drawing uses.

## Colours

| Token | Hex |
| --- | --- |
| `color.brand.teal` | `#0e3b3a` |
| `color.brand.cream` | `#fff4e0` |
| `color.brand.amber` | `#f0a23b` |
| `color.brand.amber-on-light` | `#d98a1e` |
| `color.brand.muted-on-light` | `#5b6d6a` |
| `color.brand.muted-on-dark` | `#a9b8b4` |
| `color.ground.light` | `#ffffff` |
| `color.ground.dark` | `#0d1117` |
| `color.tile.ground` | `#0e3b3a` |
| `color.tile.mark` | `#fff4e0` |
| `color.tile.bar` | `#f0a23b` |
| `color.light.mark` | `#0e3b3a` |
| `color.light.bar` | `#d98a1e` |
| `color.light.text` | `#0e3b3a` |
| `color.light.muted` | `#5b6d6a` |
| `color.dark.mark` | `#fff4e0` |
| `color.dark.bar` | `#f0a23b` |
| `color.dark.text` | `#fff4e0` |
| `color.dark.muted` | `#a9b8b4` |

## Contrast

WCAG 2.x ratios of the pairs in `../brand.config.json`; a pair whose minimum
is 0 in the config is reported, not enforced (see its token's description).

| Foreground | Background | Ratio | Minimum |
| --- | --- | --- | --- |
| `color.light.mark` | `color.ground.light` | 12.31:1 | 3:1 |
| `color.light.text` | `color.ground.light` | 12.31:1 | 3:1 |
| `color.light.muted` | `color.ground.light` | 5.47:1 | 4.5:1 |
| `color.light.bar` | `color.ground.light` | 2.76:1 | reported |
| `color.dark.mark` | `color.ground.dark` | 17.36:1 | 3:1 |
| `color.dark.text` | `color.ground.dark` | 17.36:1 | 3:1 |
| `color.dark.muted` | `color.ground.dark` | 9.19:1 | 4.5:1 |
| `color.dark.bar` | `color.ground.dark` | 8.95:1 | 3:1 |
| `color.tile.mark` | `color.tile.ground` | 11.30:1 | 3:1 |
| `color.tile.bar` | `color.tile.ground` | 5.83:1 | 3:1 |
| `color.dark.muted` | `color.tile.ground` | 5.98:1 | 4.5:1 |
