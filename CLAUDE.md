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
| `site/main.css` | Shared site stylesheet for the travel collection. Written entirely against the tokens |
| `site/reading.css` | Stylesheet for the readingbook collection. Loads after `main.css`; every rule scoped to `[data-collection="readingbook"]` |
| `site/head.html`, `site/footer.html` | Jekyll includes |
| `site/APPLYING.md` | How a site repo wires it up |
| `logo/` | Every logo file plus a size-comparison sheet |
| `scripts/` | Sync scripts a site repo runs to pull the current files |

Live, browsable version: https://claude.ai/artifact/FxWiBwM3CCKjUS7qaugf4N

## Rules

1. **`tokens.json` is the only place a value changes.** `tokens.css` is derived
   from it. If you edit one, regenerate the other in the same commit — they must
   never disagree.
2. **No raw hex or pixel values** in `site/main.css`, `site/reading.css` or in
   any consuming repo's CSS. Everything is `var(--brand)`, `var(--space-5)`,
   `var(--radius-lg)`. There is **no exception**: the filter bar used to be one
   and is now the `--bar-*` tokens. If a value you need has no token, add the
   token rather than inlining the value.
3. **Both themes, every time.** Any colour change is checked in Marble (light)
   *and* Lamplight (dark). Text clears 4.5:1 on its stated background in both.
   `--ink-faint` is 3:1 and is not for text.
3b. **Both collections, every time.** `data-collection` is `travel` (the
   default, and what a page with no attribute gets) or `readingbook`. A change
   to a shared token is checked in both. Collections may change only the lead
   accent, the body face and the reading measure — never a surface, so the two
   never become two brands.
4. **Never publish real names.** All content is credited to BoundlessDuo —
   "TravelStories by TheBoundlessDuo". No bylines anywhere.
5. **Logos are never recoloured, rotated, outlined or squared.** The mark is
   always a circle.
6. Changing a token is a **breaking change for both sites**. Say so in the
   commit message.
7. **Token names are an API.** ArriveReady's CSS and templates reference them
   by name, from a repo you cannot see. Add names freely; never rename or
   remove one without saying so loudly.
8. **Caps are for tags, chips and table column headers only.** Never a
   tracked-out eyebrow over a heading — that is sentence case.

## Regenerating tokens.css

`tokens.css` is emitted from `tokens.json`: a `:root, [data-theme="light"]`
block, a `[data-theme="dark"]` block with only the values that differ, then the
two collection blocks (`:root, [data-collection="travel"]` and
`[data-collection="readingbook"]`), then spacing, radius and `--font-*`, then
one class per type style. Keep line 1 as
`/* BoundlessDuo — generated from tokens.json */`.

`.t-body` is the one type utility that is not a fixed set of values: it
resolves through `--font-body`, `--body-size` and `--body-leading` so it stays
correct in both collections.
