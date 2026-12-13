# SITEMAP.md: Pages and page specs

Three pages plus a 404 (home, acting, gallery). There is no writing page: on the home page the "כתיבה" card links straight to the poetry book. There's no separate contact page: contact details appear in the footer of every page and in a contact section on the home page.

The copy for every section is in `docs/CONTENT.md`, under the same section ID (for example `home.hero`).

---

## 1. דף הבית: `index.html`

**Goal:** within 10 seconds, a visitor understands that I'm both an actress and a writer, sees one example of each, and knows how to reach me. **Acting and writing get equal weight.**

| Section ID | What it contains |
|---|---|
| `home.hero` | My name (the page's `h1`), one opening line that joins acting and writing into one identity, and a short sub-line. Background in the paper texture. No large photo until portraits exist. |
| `home.doors` | Two cards side by side, **equal in size**: "משחק" and "כתיבה". Each has a title, 1–2 sentences and a link to its page. On mobile they stack, acting first. |
| `home.reel` | The YouTube showreel embedded, with a one-line caption and a link to the gallery page. |
| `home.writing-taste` | One short excerpt from a writing piece (a few lines, in a "handwritten note" frame), with its title and a link to the writing page. |
| `home.contact` | A short invitation to get in touch, the email button, agency details, social links. |

**Next action for the visitor:** watch the reel, read the excerpt, or click the email button.

---

## 2. (removed)

The "אודות" page was dropped by decision. There is no `about.html`.

---

## 3. משחק: `acting.html`

**Goal:** show the roles I've played and who I've worked with, quickly scannable.

| Section ID | What it contains |
|---|---|
| `acting.intro` | `h1` and 1–2 sentences about my acting work. |
| `acting.reel` | Link or small embed of the showreel (the same YouTube video). |
| `acting.roles` | A list of role cards, newest first. Each card: **role name**, **production**, **theater / channel / platform**, **director**, **year**, and one short paragraph about the role. Optional: a link to a clip. Fields that are missing are left out of the card, not shown empty. |
| `acting.training` | Optional: training and workshops, as a short list. |
| `acting.cta` | Invitation to contact for casting, plus agency details. |

Optional later: filter buttons by medium (תיאטרון / קולנוע / טלוויזיה). Don't build these unless CONTENT.md has enough roles (6+).

---

## 4. (removed)

The "כתיבה" page was dropped by decision. There is no `writing.html`.

---

## 5. גלריה ושואוריל: `gallery.html`

**Goal:** the visual side: the reel first, photos when they exist.

| Section ID | What it contains |
|---|---|
| `gallery.intro` | `h1` and one line. |
| `gallery.reel` | The YouTube showreel, large, with its caption. |
| `gallery.videos` | Optional: more clips, if listed in CONTENT.md. |
| `gallery.photos` | **Not yet available.** Leave a TODO comment. When photos arrive: a grid of photos styled like polaroids / pinned prints, each with a caption (production, photographer credit). Clicking opens the image larger. |

---

## 6. `404.html`

Short, warm and in the site's voice. One line of text from CONTENT.md and a link back home.

---

## Footer (every page): `footer`

- Email as a `mailto:` link
- Agency: agency name, agent's name, phone/email
- Social links: Instagram, IMDb and others listed in CONTENT.md (text links or simple line icons)
- © year and my name
