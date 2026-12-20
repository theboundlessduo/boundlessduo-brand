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
- Local copies live at `assets/css/tokens.css` and `assets/css/main.css`.
  They are **synced, not authored here** — run `bash scripts/sync-brand.sh`
  (or `scripts/sync-brand.ps1`) to refresh them. Never hand-edit either file;
  a change belongs in the brand repo.

Rules that apply to every change in this repo:

1. **No raw hex or pixel values.** Use `var(--brand)`, `var(--ink)`,
   `var(--space-5)`, `var(--radius-lg)`. If a value you need has no token, say
   so rather than inventing one.
2. **Both themes.** `data-theme` is `light` (Marble) or `dark` (Moonlight) and
   is set before paint in `_includes/head.html`. Check any visual change in both.
3. **Never publish real names.** All content is credited to BoundlessDuo —
   "TravelStories by TheBoundlessDuo". No bylines, no names in footers,
   metadata or captions.
4. **No faces in imagery**, and no media binaries in this repo — host elsewhere
   and reference by URL.
5. Long-form text: `max-width: 68ch`, 17px / 1.7. Fraunces for display only,
   never below 18px. Inter for body.
```
