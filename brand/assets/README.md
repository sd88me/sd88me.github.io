# SD88ME asset pack

Logos, marks, sigils, colours, textures and fonts for plugin skins, installers, release art and the web.
`preview.png` shows most of it at a glance.

## What's in here

| Folder | Contents |
|---|---|
| `logo/` | SD88ME with the sand-ring 88. `logo.svg` (full detail), `logo-nav.svg` (lighter, for small sizes), cream and orange versions. `png/` has transparent PNGs at 32–384 px tall. |
| `mark/` | The four rings on their own, drawn at four sizes: `mark-large` (dense sand), `mark-medium`, `mark-small` (bold rings), `mark-favicon`. Ink, cream and orange. Also `favicon`, `app-icon`, `stamp` and `seal` (filled and transparent). `png/` has 16–1024 px. |
| `skin/` | `badge-*`: compact mark + SD88ME lockup for plugin panel corners and splash screens. Ink, cream, orange. `png/` at 18, 24, 32 and 48 px tall. |
| `sigils/` | One Lissajous sigil per plugin and module, as SVG and 128 px PNG in ink, cream and orange. `sigils.json` lists each name and its ratio. |
| `colours/` | The palette as `palette.json`, `palette.css`, `palette.gpl` (GIMP, Inkscape, Krita) and `palette.ase` (Adobe, Affinity). |
| `textures/` | `grain-tile-256.png` (transparent grain to overlay), paper tiles in stone, paper and warm black, and `sand-plate-1024.png`. |
| `fonts/` | Big Shoulders Display, Mona Sans, Martian Mono and Instrument Serif, with their SIL Open Font Licences. |

## Using them in MPC skins

- **Pick the right size.** Use the smallest file that fits: `mark-small` / `badge-*` under 48 px, `mark-medium` up to about 120 px, `mark-large` and `logo.svg` only when large. The sand detail turns to mush if you shrink the large files.
- **Corner badge.** `skin/png/badge-cream-18.png` or `-24.png` sits well in the top or bottom corner of a dark panel. Use the ink version on light panels.
- **Sigils.** Put the plugin's own sigil next to its name or in an empty corner. On dark screens use cream, with orange for the active or highlighted state.
- **Colour.** Warm black `#1F1712` for screens, ink `#17140F` for panels, orange `#FF5A1A` for one accent (active tab, LED, rings), sand glow `#FFD08A` for highlights.
- **Fonts.** Any of these fonts can be baked into skin artwork. Live text drawn by MPC OS is limited to its own fonts (Titillium Web and Roboto), so keep live values in those.
- **Texture.** Lay `grain-tile-256.png` over flat panel colours at low opacity for the paper feel.

## Rules

- Write the name in capitals: SD88ME. Plugin folders stay lowercase: `sd88me - VST - Name`.
- Clear space around the logo: one ring's height.
- Don't replace the rings with a typed 88, outline the letters, add shadows, or colour the letters orange. Only the rings take the accent.

## Licences

The logo, marks, sigils and textures are © SD88ME: free to use for SD88ME plugins, skins, reviews and tutorials, not for branding other products. See `LICENSE.md`. The fonts are under the SIL Open Font License (see `fonts/OFL-*.txt`).
