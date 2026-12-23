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
| `brand`, `brand-surface`, `bar-bg` light | The indigo night sky |
| `ink` light, `brand-strong` light | The darkest sky at the top edge |
| `moon`, `ink` dark | The moon and the moonlit marble |
| `heart` | The red heart on the sweater |
| `sunset`, `sunset-surface` | The coral and gold sky of the daytime version |
| `grove`, `grove-surface` | The gardens and trees |
| `dusk`, `dusk-surface` | The violet band between the daytime and night versions |
| `surface-000` light, `surface-200` light | Warm marble, the Taj itself |
| `surface-000` dark, `surface-100/200` dark | **Not the artwork.** The street under the night sky — see 3.2 |

### 3.2 The two themes

- **Marble (light) is the default.** Long-form reading is better on warm paper, and it lets the dark circular logo sit as the strongest thing on the page.
- **Lamplight (dark) is the street, not the sky.** It used to be the artwork's navy, with every accent derived from its light counterpart by desaturating and lightening it. That put all four accents within a 1.42× band of each other on a saturated blue ground, and the page read as one blue wash with no accent in it.

  It is now reasoned from the subject instead. The reader is not inside the night sky; they are standing on a pavement at nine in the evening looking at a phone, and the light a city gives off after dark is sodium lamp, lit window and transit sign — warm, point-source, high-chroma, against a base that is essentially unlit. So the page is a warm near-neutral charcoal carried from the marble of the light theme, the same brand at a different hour, and the navy is no longer the air but an object on it: `brand`, and the filter bar.

  The five accents now span a 2.07× luminance band and are separated by lightness as well as hue, so they survive being read as greyscale or by someone who cannot distinguish red from green.
- Offer the dark theme as a toggle, respect `prefers-color-scheme`, and store the choice.
- `ink` in dark is a warm off-white, never pure white: pure white on a dark ground haloes and visually thickens Fraunces.
- Every text token clears 4.5:1 against every surface it is allowed on, in both themes. `ink-faint` is 3:1 and is therefore **not** for text.

### 3.3 Rules

1. `heart` is for emphasis, never for large areas. A filled `heart` button, a `heart` underline, a `heart-surface` strip — one of them per screen.
2. `sunset`, `grove` and `dusk` are **category colours only** — tags, a thin rule above a card, a map pin. They never appear as body text or buttons. The one exception is `dusk` as the readingbook collection's lead accent, where it does the job `heart` does on a guide page.
3. `moon` is decorative, and deliberately has **no surface pair**. It never sits behind text in either theme. A category colour that *can* sit behind text is what `dusk` is for.
4. **The bar tokens are the only inverted plane.** `bar-bg` and its three companions exist so the sticky filter bar can be a dark plane in both themes without any stylesheet hard-coding a colour. Nothing else uses them.
5. Separation is a `border` hairline. Shadows are only for things that genuinely lift (a hovered card, a lightbox).

---

## 4. Typography

### 4.1 The pairing

- **Fraunces** for display — a soft, slightly old-style serif with optical sizing. It has the hand-drawn warmth of the artwork without being a novelty face.
- **Inter** for text and UI — it disappears at reading sizes, which is what long-form needs.
- **JetBrains Mono** for code, coordinates and prices in tables.

All three are open-source and free to self-host or load from Google Fonts. The snippet below loads two, not three: `--font-mono` falls back to the system mono stack, which is indistinguishable at the sizes it is used and saves a request.

The `ital` axis is **not optional**. Fraunces italic sets the pull-quote, the first-hand tip on a guide row and every quote in an essay; without the axis the browser slants the roman instead, which in a face this soft reads as a rendering fault.

### 4.2 Rules

1. **Fraunces never sets body copy — in the travel collection.** There it is for the title, section headings and pull-quotes only. Below 18px it stops being charming, so nothing sets it smaller.

   **The readingbook collection is the documented exception**, and the only one: there Fraunces sets running text at 19px with `opsz` 14, which is the size its optical axis is drawn for. The exception is carried by `--font-body`, so it cannot reach a guide page. See section 5.
2. **One `hero` per page.** The post page starts at `title`.
3. **Measure, not width.** Article text is capped at 68 characters (`max-width: 68ch`), whatever the viewport.
4. **Rhythm.** `space-5` between paragraphs, `space-7` above a `section` heading, `space-6` around a figure.
5. **`label` is always uppercased in CSS**, never typed in capitals in the markdown — so the text stays readable in RSS, in search results and when the stylesheet fails.
6. **Type utilities carry a `t-` prefix in CSS** — `.t-hero`, `.t-title`, `.t-section`, `.t-label`. `tokens.json` keeps the bare scale names; the generated stylesheet prefixes them. The unprefixed names belong to layout (`site/main.css` uses `.hero` and `.section` as structural wrappers), and letting the two collide silently sets body copy in Fraunces — which breaks rule 1.
7. **Caps are for tags, chips and table column headers — nothing else.** Those are short functional furniture that has to read as a different register from the prose around it, and on a 220-row table that distinction is doing real work. A tracked-out all-caps eyebrow over a heading is not furniture, it is decoration, and it is the single clearest tell of a page nobody designed. Eyebrows, datelines and kickers are sentence case.

### 4.3 Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;1,9..144,400&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

---

## 5. Collections

A second axis, independent of theme. `data-theme` says what time of day it is; `data-collection` says what kind of writing is on the page.

| | `travel` | `readingbook` |
| --- | --- | --- |
| What it is | City guides — ArriveReady | Long-form essays — *Some Assembly Required* |
| How it is read | Standing up, on a phone, looking for one fact | Sitting down, start to finish |
| Lead accent | `heart` | `dusk` |
| Body face | Inter, 17px / 1.7 | Fraunces, 19px / 1.75 |
| Measure | 68ch | 64ch |
| Stylesheet | `site/main.css` | `site/main.css` **then** `site/reading.css` |

### 5.1 Rules

1. **Travel is the default, and absence means travel.** A page with no `data-collection` attribute gets exactly what every page got before collections existed. Nothing in a consuming repo has to change to keep working.
2. **A collection may change the lead accent, the body face and the measure. Nothing else.** Never a surface, never a radius, never the spacing scale. The moment a collection restyles a surface there are two brands, not one.
3. **One accent per collection**, the same way there is one accent per page. `--accent` and `--accent-surface` point at the collection's pair; write page CSS against those, not against `heart` or `dusk` directly.
4. **`reading.css` is fully scoped** to `[data-collection="readingbook"]`. It is safe to serve on every page of a site, and a site that has no essays simply does not link it.

### 5.2 What makes readingbook feel like a book

Not a container. There is no page-shaped panel, card or border — paper runs to the edge of the screen and the setting does the work:

- Paragraphs are marked by a **first-line indent**, not by a gap. Air between paragraphs is a screen convention and it is what makes long prose read as a stack of blocks rather than continuous thought. The first paragraph after a heading, rule or quote is not a continuation, so it is not indented.
- Text is **justified with hyphenation above 48rem**, ragged right below it. A justified narrow column is rivers.
- The opening paragraph takes a **two-line initial** in `dusk`. It is the collection's one piece of colour and the only place `dusk` appears as large type.
- A break between passages is **three spaced asterisks**, centred, not a horizontal rule. A rule says "new section"; an essay's scene break means "same thought, later". Spelled with real asterisks rather than U+2042, which is missing from a lot of faces and renders as a box when it is.
- **Headings inside an essay are quiet.** The body is already in the display face, so a large display heading would be more of the same; what separates a heading here is the space around it.

---

## 6. Imagery

1. **Photography follows the no-faces rule.** Hands holding the thing, feet at the edge of the view, the table from above, the street ahead. If a stranger's face is unavoidable and recognisable, crop or do not publish.
2. **Treatment:** `radius-lg` corners, no filter, no border. A `caption` line underneath in `ink-muted` — where it is, and one useful fact.
3. **Aspect ratios:** 3:2 landscape in articles, 4:5 portrait for social, 1.91:1 for Open Graph cards.
4. **Illustration stays rare.** The Taj artwork is the brand's one illustration. Adding more dilutes it.
5. **Open Graph:** `assets/Logos/og-night-1200x630.png` is the default card. Post-specific cards use the post's own photograph with the wordmark bottom-left.

---

## 7. Voice

- **Friendly, concise, enthusiastic.** Written as two people talking, not a brand talking.
- **Short sentences do the work.** Enthusiasm comes from the specifics — the name of the dish, the time of the light, the price — not from adjectives or exclamation marks.
- **English first.** Hindi is kept as a later option: the same content with separate captions, never a mixed feed.
- **No real names, anywhere.** Everything is published as **BoundlessDuo**. No bylines, no "written by" credits, no names in footers, metadata, commit-visible content or image captions. "We" is the default voice.
- **The standing credit line is "TravelStories by TheBoundlessDuo."** Use it in the footer, the OG card and the bio.
- **Never claim a place they haven't been.** In Barcelona, Casa Batlló and La Pedrera are still pending — say so where they come up.

---

## 8. Applying it

### 8.1 On a GitHub Pages site

`tokens.css` is generated from `tokens.json`. Both sites sit on the same origin — the user site at the root, *Some Assembly Required* as a project site beneath it — so **one copy of the stylesheet serves both**, linked from the project site by absolute path.

1. Put `tokens.css` and `main.css` in the user site at `assets/css/`.
2. Set `data-theme` on `<html>` before paint, from `localStorage` first and the OS preference second. Offer a toggle.
3. Write page CSS against the variables only — `var(--brand)`, `var(--space-5)`, `var(--radius-lg)`. No raw hex anywhere in a stylesheet.
4. From the project site, link `/assets/css/tokens.css` and `/assets/css/main.css`. It needs no CSS of its own.

### 8.2 Favicon set

```html
<link rel="icon" href="/assets/favicon-32.png" sizes="32x32">
<link rel="icon" href="/assets/boundlessduo-mark.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/assets/apple-touch-icon-180.png">
```

### 8.3 Social profiles

| Surface | File |
| --- | --- |
| Instagram, TikTok, GitHub avatar | `boundlessduo-avatar-night.png` |
| Anything rendering under 96px | `boundlessduo-avatar-night-tight.png` |
| Link-in-bio / OG card | `og-night-1200x630.png` |

---

## 9. Settled

1. **Scope.** One identity across every property, *Some Assembly Required* included.
2. **Credit line.** "TravelStories by TheBoundlessDuo."
3. **Bylines.** Brand only. No real names in anything public.

Still open: **custom domain** (`boundlessduo.com`) — it would change what the lockup sits beside, but nothing else here depends on it.

See **Options** for the alternate colour and type directions that were considered.
