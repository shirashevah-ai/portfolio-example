# DESIGN.md: Visual identity

## The feeling

Handmade, homemade, slow life. Rustic, vintage, close to nature, nostalgic. This is my brand personality online.

Think of a wooden table with a linen cloth, a notebook of handwritten pages, dried flowers pressed between them, old photos pinned with tape.
**But it's still a professional portfolio:** clear structure, fast to scan, easy to find the contact details. The warmth lives in textures, colors and small details, not in clutter.

**Avoid:** shiny gradients, neon colors, heavy shadows, stock "cottagecore" clip art, borrowed illustrations, and any decoration that makes text hard to read.

## Colors

All text/background pairs below have been checked for WCAG AA contrast.

| Name | Hex | Use | Contrast on paper |
|---|---|---|---|
| `--paper` | `#F4EEE1` | Main background (unbleached paper) | n/a |
| `--paper-light` | `#FBF7EE` | Cards, note frames | n/a |
| `--ink` | `#3B2F25` | Body text, headings (dark brown ink) | 11.2 : 1 |
| `--ink-soft` | `#6B5A4A` | Secondary text, captions, dates | 5.7 : 1 |
| `--clay` | `#9A4E2C` | Links, buttons, accents (terracotta) | 5.2 : 1 |
| `--moss` | `#55643A` | Second accent, tags, hover (moss green) | 5.6 : 1 |
| `--clay-light` | `#C47A52` | **Decoration only** (lines, sprigs). Never for text. | 2.9 : 1 |
| `--line` | `#D8CDB8` | Borders, dividers | n/a |

Put these in `:root` as CSS custom properties. No other colors without asking me.

## Fonts (Google Fonts)

| Role | Font | Notes |
|---|---|---|
| Body text | **Frank Ruhl Libre** (400, 500) | Classic Hebrew serif, gives a printed-book, vintage feel. 18px base on desktop, 17px on mobile, line-height 1.7. |
| Headings | **Frank Ruhl Libre** (700) | Same family keeps it calm and consistent. |
| Handwritten accents | **Amatic SC** (700) | Only for short decorative touches: the name in the hero, card labels, excerpt titles. Never for paragraphs or navigation. Always large (28px+). |

Verify both fonts load with the Hebrew subset. If Amatic SC's Hebrew doesn't render well at the sizes used, tell me and suggest an alternative instead of switching silently.
Load with `display=swap`. Fallbacks: `"Frank Ruhl Libre", "David", serif`.

## Texture and details

- **Paper texture:** a very subtle grain on the background, made with an inline SVG `feTurbulence` filter as a CSS background (no image file). Opacity low enough that text contrast isn't affected.
- **Hand-drawn dividers:** simple original inline SVGs: a slightly wavy line, a small sprig of leaves. Drawn with a slightly uneven stroke in `--clay-light` or `--moss`. Original shapes only.
- **Cards:** `--paper-light` background, thin `--line` border, slightly irregular feel (for example a tiny rotation of ±0.5° on some cards, or a "washi tape" strip at the top made with CSS). Keep it subtle.
- **Excerpt frames (writing):** look like a torn notebook page or typewriter sheet: lined background, slightly larger line-height, a small handwritten-font label.
- **Photos (when they arrive):** polaroid-style white frame with a caption beneath, a light warm tone (a slight `sepia(0.1)` at most). Never distort colors heavily.
- **Buttons:** solid `--clay` with `--paper-light` text, rounded slightly (6px), with a soft hover to `--moss`. Text in the body font, not the handwritten one.

## Layout

- Max content width ~1100px. Reading text max ~68 characters per line.
- Generous whitespace: slow life means room to breathe.
- Header: my name on the right (start side), navigation beside it. On mobile, a simple "תפריט" button opens the menu.
- Mobile first. Breakpoints at about 640px and 960px.

## Motion

- Minimal and slow: gentle fade-in of sections on scroll (opacity only, 400–600ms), soft hover transitions.
- Nothing bounces, slides fast or loops.
- Turn all motion off under `prefers-reduced-motion: reduce`.

## Images and video

- Showreel: YouTube embed through `youtube-nocookie.com`, 16:9, inside a frame matching the cards.
- Image files: WebP or JPG, max 1600px on the long side, compressed under ~300KB each.
- Favicon: a simple original monogram of my initials ([ראשי תיבות]) in `--clay` on `--paper`, as SVG.
- Open Graph image (`assets/img/og.jpg`, 1200×630): for now a simple card with my name on the paper texture. Replace with a portrait later.
