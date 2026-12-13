# CLAUDE.md: Portfolio site of [שם מלא]

This is the main brief for building and maintaining my portfolio site. Read this file first, then the files in `docs/`:

- `docs/SITEMAP.md`: pages, sections, and what each page must do
- `docs/DESIGN.md`: visual identity, colors, fonts, components
- `docs/CONTENT.md`: all site copy (the only source of text)

## Who I am and who the site is for

I'm an actress and a writer. The site presents both as **one identity**, not two sites glued together.
The audience is people who might hire me: casting directors, directors, producers, editors and people who commission writing. They scan many portfolios and decide fast. Every page must make it easy to understand who I am and to contact me.

## Tech stack (decided)

- **Plain HTML + CSS, no build step, no framework.** A small amount of vanilla JS only where it's truly needed (the mobile menu, for example).
- Hosted on **GitHub Pages** from the `main` branch, repository root.
- Address: `https://[github-username].github.io/` (free github.io address, so the repo must be named `[github-username].github.io`). A custom domain may be added later. Don't add a `CNAME` file until I ask.
- Add an empty `.nojekyll` file at the root so GitHub serves files as-is.
- No npm, no bundlers, no external JS libraries. External resources are limited to Google Fonts and YouTube embeds.

## File structure

```
/
├── index.html          דף הבית
├── acting.html         משחק
├── gallery.html        גלריה ושואוריל
├── 404.html
├── .nojekyll
├── assets/
│   ├── css/style.css   one stylesheet for the whole site
│   ├── js/menu.js      mobile menu only
│   └── img/            images (see DESIGN.md for sizes)
│       └── favicon.svg
└── docs/               these planning documents (not linked from the site)
```

Reserve `/en/` for a future English version. Don't create it now, but keep the code ready for it (see "Language and direction").

## Language and direction

- The site is in **Hebrew**: every page uses `<html lang="he" dir="rtl">`.
- Use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`) instead of left/right, so a future English (LTR) version needs no CSS rewrite.
- Write everything about me in **feminine grammatical forms**, in first and third person.
- When `/en/` is added later, link the two versions with `hreflang` tags and add a language switch in the header.

## Content rules (important)

1. **All visible text comes from `docs/CONTENT.md`.** Don't write, rephrase, shorten or "improve" copy yourself.
2. **Never invent** roles, productions, theaters, publications, awards, reviews, people's names, dates or links.
3. If a field in CONTENT.md is still a bracketed placeholder like `[שם ההפקה]`, keep the placeholder as-is in the HTML and wrap it in `<mark class="todo">`, so it's easy to see and find. Don't make up a value.
4. If a page section has no content at all yet (for example, no photos in the gallery), leave it out of the page and add an HTML comment `<!-- TODO: ... -->` in its place.
5. Before each deploy, list every remaining placeholder (`grep -n "class=\"todo\"" *.html`) and tell me.

## Shared parts across pages

The header (logo/name + navigation) and footer (contact) are the same on every page. Because there's no build step, they're copied into each HTML file between these markers:

```html
<!-- HEADER:START --> ... <!-- HEADER:END -->
<!-- FOOTER:START --> ... <!-- FOOTER:END -->
```

**Rule:** when you change the header or footer, change it in **all** HTML files in the same commit, and check that they're identical afterwards.

Navigation order (RTL, right to left): דף הבית · משחק · גלריה ושואוריל. Mark the current page with `aria-current="page"`.

## Quality checklist (every page)

- Valid, semantic HTML: `header`, `nav`, `main`, `footer`, one `h1` per page.
- A "דלגי לתוכן" skip link at the top.
- Text contrast meets WCAG AA. Use the colors in DESIGN.md, which have been checked.
- Every image has a meaningful Hebrew `alt`. Decorative images use `alt=""`.
- Images use `loading="lazy"` (except the first visible image) and have `width`/`height` set.
- YouTube embeds use `https://www.youtube-nocookie.com/embed/...`, `loading="lazy"`, and a Hebrew `title`.
- Responsive from 360px wide upward. Test mobile first.
- Respect `prefers-reduced-motion`: no animation when it's set.
- Each page has a unique `<title>`, a `<meta name="description">` and Open Graph tags (`og:title`, `og:description`, `og:image`, `og:locale` = `he_IL`).
- All external links open in the same tab unless they lead off-site to a video or publication, which use `target="_blank" rel="noopener"`.

## Deploy

1. Create the public repo `[github-username].github.io` (with `gh repo create` if available).
2. Push to `main`.
3. In repo Settings → Pages: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`.
4. Check the live site loads, then report the URL and any remaining placeholders.

## Working with me

- Work in small steps, and show me each page before moving on to the next.
- If something in these documents is unclear or conflicts, ask me instead of guessing.
- Commit messages in English, short and descriptive.
