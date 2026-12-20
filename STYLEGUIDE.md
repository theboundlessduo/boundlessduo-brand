# BoundlessDuo

The brand book for **everything BoundlessDuo publishes** — every site, every page, every social profile. That includes the travel guides and *Some Assembly Required*; there is one identity, not two.

Everything here is derived from one source: the Ghibli-style artwork of the two of them at the Taj Mahal. The night version is the logo. The daytime version of the same scene is where the warm secondary colours come from. That is the whole system — one picture, two moods.

---

## 1. Principles

1. **The artwork carries the personality, the page stays quiet.**
   The illustration is detailed and warm. If the layout competes with it, both lose. Generous white space, hairline rules, one accent colour.
2. **Faces are never published.**
   The artwork works precisely because it is shot from behind. Every photograph follows the same rule — hands, feet, menus, maps, food, views, backs of heads. No exceptions, on any platform.
3. **Written to be read, not scanned.**
   The existing long-form work (*Some Assembly Required*) is an essay, not a feed. Body type is set at 17px / 1.7 on a measure of 60–72 characters because people actually read it.
4. **Say what is first-hand.**
   Where they have been, write it first-hand. Where they haven't yet, say so in the copy. Never smooth over the difference.
5. **One accent at a time.**
   `heart` red is the accent. A page that uses `heart`, `sunset` and `grove` at once has no accent at all.

---

## 2. The mark

### 2.1 Primary logo — the night artwork

The night illustration, cropped square and masked to a circle.

- **Use at 96px and above.** Profile pictures, site header, the about page, business cards.
- **Always circular.** `radius-circle`. It is never shown as a square or a rounded rectangle.
- **Never cropped tighter than the supplied file.** The moon, the dome and both figures are the composition. Losing any of them loses the story.
- **Never recoloured, rotated, outlined or given a drop shadow.** On a light page it needs no border; on `surface-000` dark it needs none either.
- File: `assets/Logos/boundlessduo-avatar-night.png` (1024px).

### 2.2 Small-size alternate — the tight crop

The same artwork cropped to the two figures, where the red heart on the sweater does the work.

- **Use from 32px to 96px**, where the full composition turns to mush — comment avatars, favicon fallback, a dense sidebar.
- File: `assets/Logos/boundlessduo-avatar-night-tight.png`.

### 2.3 Drawn mark — the icon

A flat vector reduction: dome, two minarets, moon, one heart, stars.

- **Use at 16px to 48px** and anywhere the illustration cannot survive — favicon, app icon, a monochrome stamp, an embroidered or printed one-colour application.
- It is a *reduction of*, not a replacement for, the artwork. Never use it where the full logo fits.
- File: `assets/Logos/boundlessduo-mark.svg`, with `favicon-32.png` and `apple-touch-icon-180.png` generated from it.

### 2.4 Daytime variant

`assets/Logos/boundlessduo-avatar-day.png` — the sunset version of the same crop.

- Reserved for a seasonal or campaign moment, or a light-themed printed piece. **It is not a second logo.** The night version is the brand; do not alternate between them on the same surface.

### 2.5 Wordmark and lockup

- The name is written **BoundlessDuo** — one word, two capitals. Never "Boundless Duo", "boundlessduo" (outside URLs and handles) or "BD".
- Set in `display` (Fraunces) at weight 600, letter-spacing `-0.015em`, colour `ink` or `brand-strong`.
- **Horizontal lockup:** circular mark, a `space-3` gap, then the wordmark optically centred on the mark. The wordmark's cap height is roughly half the mark's diameter.
- **Clear space:** a quarter of the mark's diameter on all four sides. Nothing enters it.
- **Minimum sizes:** mark 16px; wordmark 14px; horizontal lockup 24px mark height.

> **Note on handles.** The brand is `BoundlessDuo`; the social handles are `TheBoundless2` (Instagram, TikTok) and `theboundlessduo` (GitHub, email). That mismatch is deliberate and settled. Where both appear, the brand name leads and the handle is set in `caption`.

---

## 3. Colour

### 3.1 How it was derived

| Token | Where it comes from in the artwork |
| --- | --- |
| `surface-000` dark, `brand`, `brand-surface` | The indigo night sky |
| `ink` light, `brand-strong` light | The darkest sky at the top edge |
| `moon`, `ink` dark | The moon and the moonlit marble |
| `heart` | The red heart on the sweater |
| `sunset`, `sunset-surface` | The coral and gold sky of the daytime version |
| `grove`, `grove-surface` | The gardens and trees |
| `surface-000` light, `surface-200` light | Warm marble, the Taj itself |

### 3.2 The two themes

- **Marble (light) is the default.** Long-form reading is better on warm paper, and it lets the dark circular logo sit as the strongest thing on the page.
- **Moonlight (dark) is the artwork's own palette.** Offer it as a toggle, respect `prefers-color-scheme`, and store the choice.
- Every text token clears 4.5:1 against every surface it is allowed on, in both themes. `ink-faint` is 3:1 and is therefore **not** for text.

### 3.3 Rules

1. `heart` is for emphasis, never for large areas. A filled `heart` button, a `heart` underline, a `heart-surface` strip — one of them per screen.
2. `sunset` and `grove` are **category colours only** — tags, a thin rule above a card, a map pin. They never appear as body text or buttons.
3. `moon` is decorative. It never sits behind text in light theme.
4. Separation is a `border` hairline. Shadows are only for things that genuinely lift (a hovered card, a lightbox).

---

## 4. Typography

### 4.1 The pairing

- **Fraunces** for display — a soft, slightly old-style serif with optical sizing. It has the hand-drawn warmth of the artwork without being a novelty face.
- **Inter** for text and UI — it disappears at reading sizes, which is what long-form needs.
- **JetBrains Mono** for code, coordinates and prices in tables.

All three are open-source and free to self-host or load from Google Fonts.

### 4.2 Rules

1. **Fraunces never sets body copy.** It is for the title, section headings and pull-quotes. Below 18px it stops being charming.
2. **One `hero` per page.** The post page starts at `title`.
3. **Measure, not width.** Article text is capped at 68 characters (`max-width: 68ch`), whatever the viewport.
4. **Rhythm.** `space-5` between paragraphs, `space-7` above a `section` heading, `space-6` around a figure.
5. **`label` is always uppercased in CSS**, never typed in capitals in the markdown — so the text stays readable in RSS, in search results and when the stylesheet fails.
6. **Type utilities carry a `t-` prefix in CSS** — `.t-hero`, `.t-title`, `.t-section`, `.t-label`. `tokens.json` keeps the bare scale names; the generated stylesheet prefixes them. The unprefixed names belong to layout (`site/main.css` uses `.hero` and `.section` as structural wrappers), and letting the two collide silently sets body copy in Fraunces — which breaks rule 1.

### 4.3 Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600&family=Inter:wght@400;600&family=JetBrains+Mono&display=swap" rel="stylesheet">
```

---

## 5. Imagery

1. **Photography follows the no-faces rule.** Hands holding the thing, feet at the edge of the view, the table from above, the street ahead. If a stranger's face is unavoidable and recognisable, crop or do not publish.
2. **Treatment:** `radius-lg` corners, no filter, no border. A `caption` line underneath in `ink-muted` — where it is, and one useful fact.
3. **Aspect ratios:** 3:2 landscape in articles, 4:5 portrait for social, 1.91:1 for Open Graph cards.
4. **Illustration stays rare.** The Taj artwork is the brand's one illustration. Adding more dilutes it.
5. **Open Graph:** `assets/Logos/og-night-1200x630.png` is the default card. Post-specific cards use the post's own photograph with the wordmark bottom-left.

---

## 6. Voice

- **Friendly, concise, enthusiastic.** Written as two people talking, not a brand talking.
- **Short sentences do the work.** Enthusiasm comes from the specifics — the name of the dish, the time of the light, the price — not from adjectives or exclamation marks.
- **English first.** Hindi is kept as a later option: the same content with separate captions, never a mixed feed.
- **No real names, anywhere.** Everything is published as **BoundlessDuo**. No bylines, no "written by" credits, no names in footers, metadata, commit-visible content or image captions. "We" is the default voice.
- **The standing credit line is "TravelStories by TheBoundlessDuo."** Use it in the footer, the OG card and the bio.
- **Never claim a place they haven't been.** In Barcelona, Casa Batlló and La Pedrera are still pending — say so where they come up.

---

## 7. Applying it

### 7.1 On a GitHub Pages site

`tokens.css` is generated from `tokens.json`. Both sites sit on the same origin — the user site at the root, *Some Assembly Required* as a project site beneath it — so **one copy of the stylesheet serves both**, linked from the project site by absolute path.

1. Put `tokens.css` and `main.css` in the user site at `assets/css/`.
2. Set `data-theme` on `<html>` before paint, from `localStorage` first and the OS preference second. Offer a toggle.
3. Write page CSS against the variables only — `var(--brand)`, `var(--space-5)`, `var(--radius-lg)`. No raw hex anywhere in a stylesheet.
4. From the project site, link `/assets/css/tokens.css` and `/assets/css/main.css`. It needs no CSS of its own.

### 7.2 Favicon set

```html
<link rel="icon" href="/assets/favicon-32.png" sizes="32x32">
<link rel="icon" href="/assets/boundlessduo-mark.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/assets/apple-touch-icon-180.png">
```

### 7.3 Social profiles

| Surface | File |
| --- | --- |
| Instagram, TikTok, GitHub avatar | `boundlessduo-avatar-night.png` |
| Anything rendering under 96px | `boundlessduo-avatar-night-tight.png` |
| Link-in-bio / OG card | `og-night-1200x630.png` |

---

## 8. Settled

1. **Scope.** One identity across every property, *Some Assembly Required* included.
2. **Credit line.** "TravelStories by TheBoundlessDuo."
3. **Bylines.** Brand only. No real names in anything public.

Still open: **custom domain** (`boundlessduo.com`) — it would change what the lockup sits beside, but nothing else here depends on it.

See **Options** for the alternate colour and type directions that were considered.
