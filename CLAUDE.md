# BoundlessDuo brand — repo guide

This repo is the **source of truth** for how everything BoundlessDuo looks. Site
repos consume it; nothing here is built or deployed.

## Layout

| Path | What it is |
| --- | --- |
| `STYLEGUIDE.md` | The brand book. Read this first |
| `OPTIONS.md` | Alternate colour/type directions that were rejected, and why |
| `tokens.json` | The tokens, machine-readable. **The single source** |
| `tokens.css` | **Generated** from `tokens.json`. Never hand-edit |
| `site/main.css` | Shared site stylesheet. Written entirely against the tokens |
| `site/head.html`, `site/footer.html` | Jekyll includes |
| `site/APPLYING.md` | How a site repo wires it up |
| `logo/` | Every logo file plus a size-comparison sheet |
| `scripts/` | Sync scripts a site repo runs to pull the current files |

Live, browsable version: https://claude.ai/artifact/FxWiBwM3CCKjUS7qaugf4N

## Rules

1. **`tokens.json` is the only place a value changes.** `tokens.css` is derived
   from it. If you edit one, regenerate the other in the same commit — they must
   never disagree.
2. **No raw hex or pixel values** in `site/main.css` or in any consuming repo's
   CSS. Everything is `var(--brand)`, `var(--space-5)`, `var(--radius-lg)`. The
   one documented exception is the filter bar's two colours, which are
   deliberately dark in both themes and declared once at the top of `main.css`.
3. **Both themes, every time.** Any colour change is checked in Marble (light)
   *and* Moonlight (dark). Text clears 4.5:1 on its stated background in both.
   `--ink-faint` is 3:1 and is not for text.
4. **Never publish real names.** All content is credited to BoundlessDuo —
   "TravelStories by TheBoundlessDuo". No bylines anywhere.
5. **Logos are never recoloured, rotated, outlined or squared.** The mark is
   always a circle.
6. Changing a token is a **breaking change for both sites**. Say so in the
   commit message.

## Regenerating tokens.css

`tokens.css` is emitted from `tokens.json`: a `:root, [data-theme="light"]`
block, a `[data-theme="dark"]` block with only the values that differ, then
spacing, radius and `--font-*`, then one class per type style. Keep line 1 as
`/* BoundlessDuo — generated from tokens.json */`.
