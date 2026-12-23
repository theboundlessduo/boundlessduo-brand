# Consuming the brand in a site repo

Paste the block below into the site repo's `CLAUDE.md` (create one at the repo
root if there isn't one). It is what makes Claude Code in that repo build
on-brand without being told each time.

---

```md
## Brand

This site uses the **BoundlessDuo design system**.

- Source of truth: https://github.com/theboundlessduo/boundlessduo-brand
- Browsable version: https://claude.ai/artifact/FxWiBwM3CCKjUS7qaugf4N
- Local copies live at `assets/css/tokens.css`, `assets/css/main.css` and
  `assets/css/reading.css`. They are **synced, not authored here** — run
  `bash scripts/sync-brand.sh` (or `scripts/sync-brand.ps1`) to refresh them.
  Never hand-edit any of them; a change belongs in the brand repo.

Rules that apply to every change in this repo:

1. **No raw hex or pixel values.** Use `var(--brand)`, `var(--ink)`,
   `var(--space-5)`, `var(--radius-lg)`. If a value you need has no token, say
   so rather than inventing one. Where you mean "this page's accent", write
   `var(--accent)`, not `var(--heart)`.
2. **Both themes.** `data-theme` is `light` (Marble) or `dark` (Lamplight) and
   is set before paint in `_includes/head.html`. Check any visual change in both.
2b. **Collections.** `data-collection` is `travel` or `readingbook`, and
   **absent means travel** — this site sets no attribute unless it is the
   essays site, which sets `readingbook` on `<html>` and links
   `reading.css` after `main.css`.
3. **Never publish real names.** All content is credited to BoundlessDuo —
   "TravelStories by TheBoundlessDuo". No bylines, no names in footers,
   metadata or captions.
4. **No faces in imagery**, and no media binaries in this repo — host elsewhere
   and reference by URL.
5. Long-form text: use `var(--measure)`, `var(--body-size)` and
   `var(--body-leading)` rather than fixed values — they are 68ch / 17px / 1.7
   in travel and 64ch / 19px / 1.75 in readingbook. Fraunces is display-only
   and never below 18px, **except** as readingbook's body face, which is the
   one documented exception.
6. **Caps are for tags, chips and table column headers only.** Never a
   tracked-out eyebrow over a heading — that is sentence case.
```
