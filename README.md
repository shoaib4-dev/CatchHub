# Catchhub — Task #01

Recreation of `design.jpg` in HTML/CSS.

## How to use
1. Unzip this project.
2. Drop your image assets into the `assets/` folder using these exact filenames (matching your Catchhub asset folder):

| Filename          | Used for                                              |
|-------------------|--------------------------------------------------------|
| `logo.png`        | "Catchhub" script logo, top of hero section            |
| `favicon.jpg`     | Browser tab favicon                                     |
| `app_store.png`   | Apple "Download on the App Store" badge                |
| `play_store.png`  | Android "Available on the Android App Store" badge     |
| `for_screens.png` | Hero section phone mockups (Discover / Profile / Channels) |
| `sec_screens.png` | "CHANNELS" section phone mockups                        |
| `thhh_screens.png`| "MESSAGES" section phone mockups                        |
| `top_screens.png` | "IN FUTURE" section phone mockups                       |
| `peratude.png`    | Peratude logo in the footer                             |
| `vectors.png`     | Not used directly — the 6 icons (Events, Party, Metro, Jobs, Housing, Places) are hand-built as inline SVGs in `index.html` so they stay crisp at any size. If you'd rather use the actual icon sprite from `vectors.png`, swap out the `<svg>` blocks in the `.icon-strip` section for cropped `<img>` tags. |

3. Open `index.html` in a browser — no build step needed, it's plain HTML/CSS with a Google Fonts (Poppins) import.

## Notes on the build
- Layout is a straight top-to-bottom match of `design.jpg`: hero → Channels → Messages → icon strip → In Future → download footer.
- Alternating image/text rows use flexbox and stack vertically on mobile.
- Typography uses Poppins (bold/uppercase headings with letter-spacing, light gray body copy) to match the design's type feel.
- Subtle gray-to-white background curves behind the hero and Messages section echo the diagonal wave shapes visible behind the phone mockups in `design.jpg`.
- Fully responsive down to mobile widths.
