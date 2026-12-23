# Options

What follows are the alternates considered against the recommended direction. The system as published uses **Lamplight + Marble** colour and **Fraunces + Inter** type. Say the word and either can be swapped — it is a change to `tokens.json` only, and every page picks it up.

---

## 1. Colour direction

### 1.1 Option A — Lamplight + Marble · **recommended, published**

Warm marble paper in light; in dark, an unlit warm charcoal with five chromatic accents on it. Navy is an object on the page rather than the page itself.

- **Why:** the light theme is the Taj's marble and the dark theme is the street under the night sky, which is the surface the reader is actually standing on. A near-neutral dark base is also the only way five accents can stay distinguishable from each other.
- **Light:** `#faf7f2` paper · `#15213b` ink · `#23406e` brand · `#a62f3a` heart · `#5b3f8c` dusk
- **Dark:** `#191714` charcoal · `#f2ede6` ink · `#74b4f7` brand · `#ff5a4e` heart · `#ffc24d` sunset · `#3fb39a` grove · `#b98af0` dusk
- **Trade-off:** the dark theme is no longer literally the artwork's palette. The logo has to carry that connection on its own, which it does, because it is on every page.

### 1.1a Superseded — Moonlight, the navy dark theme · tagged `palette-v1`

The original dark theme: the artwork's indigo night sky as the page, with every dark accent derived from its light counterpart by desaturating and lightening it.

- `#0c1830` sky · `#e9f1f8` ink · `#9cc0e6` brand · `#ef8089` heart · `#e8a470` sunset · `#86b8ac` grove
- **Why it was replaced:** the derivation method put all four accents inside a 1.42× luminance band, all low-chroma, all on a saturated blue ground. Nothing could be the accent because everything was the same value, and the page read as one blue wash. The replacement spans 2.07× and separates the accents by lightness as well as hue.
- **Also:** red and green sat at near-identical luminance, so the section rail was unreadable for a deuteranope. `grove` is teal-leaning now for that reason.
- It is tagged `palette-v1`, so reverting is one command.

### 1.2 Option B — Marble only

Near-neutral. Warm greys and one navy, no red at all. **Partly adopted after the fact:** its reasoning — that warm near-neutral is the best ground for essay-length reading — is what the Lamplight dark base and the readingbook collection are both built on. It stays rejected as a *whole-system* direction, for the reason below.

- `#faf7f2` paper · `#1d1b18` ink · `#55504a` muted · `#23406e` the single accent
- **Why you'd pick it:** maximum reading comfort for essay-length writing, and it never fights the illustration. Closest to a printed book.
- **Trade-off:** no colour of its own. On a feed thumbnail it is invisible, and category tags lose their coding.

### 1.3 Option C — Sunset

Built from the daytime artwork instead: coral, gold, lawn green, over cream.

- `#fdf6ee` paper · `#2a2320` ink · `#a4502a` sunset · `#b23a37` heart · `#2d5b53` grove
- **Why you'd pick it:** warmer, more obviously "travel", better suited to a photo-led Instagram grid.
- **Trade-off:** it argues with the night logo. Choosing this really means choosing the daytime artwork as the logo too.

---

## 2. Type direction

### 2.1 Option A — Fraunces + Inter · **recommended, published**

- Display: **Fraunces** 600 · Text: **Inter** 400/600 · Code: **JetBrains Mono**
- **Why:** Fraunces has optical sizing, so headlines get the soft, slightly wonky old-style warmth that matches the illustration, while Inter disappears at reading size. Distinctive without being a costume.
- **Trade-off:** Fraunces needs restraint. Used below 18px or at light weights it reads as decorative.

### 2.2 Option B — Lora + Source Sans 3

- Display: **Lora** 600 · Text: **Source Sans 3** 400/600
- **Why you'd pick it:** classic travel-magazine. Lora is calmer than Fraunces and very safe at any size; Source Sans is a touch warmer than Inter.
- **Trade-off:** it is the default look of a thousand travel blogs. Nothing in it says BoundlessDuo.

### 2.3 Option C — Instrument Serif + Figtree

- Display: **Instrument Serif** 400 · Text: **Figtree** 400/600
- **Why you'd pick it:** high-contrast, gallery-like, very current. Big quiet headlines that let photographs carry the page.
- **Trade-off:** cool and editorial where the brand is friendly and enthusiastic. Instrument Serif is also fragile at small sizes and in dark theme.

### 2.4 A note on script faces

A handwriting face (Caveat, Gloria Hallelujah) for captions was considered and dropped. It pulls the page toward scrapbook, it is hard to read at caption size, and the illustration already supplies all the hand-made feeling the brand needs.

---

## 3. Logo direction

All three were generated and compared at 256px, 96px, 48px and 32px.

| | Reads at 256px | Reads at 48px | Verdict |
| --- | --- | --- | --- |
| **Wide crop** — moon, Taj, both figures | Excellent | Soft, but the moon and dome still register | **Primary.** The whole story in one circle |
| **Tight crop** — the two figures, red heart | Good, intimate | Strongest of the three — the heart anchors it | **Small-size alternate** |
| **Drawn mark** — flat dome, moon, heart | Simple by design | Sharp at every size | **Icon / favicon** |

The daytime crop was generated too. It is warmer but the Taj washes into the sunset, so it reads less clearly at small sizes — hence night as the primary, which matches the preference already stated.
