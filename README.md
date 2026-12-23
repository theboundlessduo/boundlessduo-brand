# BoundlessDuo — Brand

The canonical, always-current version of this style guide is the **BoundlessDuo design system**:

**https://claude.ai/artifact/FxWiBwM3CCKjUS7qaugf4N**

That is where the system is **browsed and edited**. This folder is the same system **as a git repo** — what site repos actually consume.

Keep them in step: when tokens change in the design system, download the regenerated `tokens.css`, drop it in here, and commit. If the two ever disagree, the design system wins.

## What is in here

| File | What it is |
| --- | --- |
| `STYLEGUIDE.md` | The brand book — mark, colour, type, imagery, voice, how to apply it |
| `OPTIONS.md` | The alternate colour, type and logo directions that were considered |
| `tokens.json` | The tokens, machine-readable. The design system reads and writes this shape |
| `tokens.css` | Generated from `tokens.json`. Drop this into a site and use the variables |
| `site/main.css` | Shared site stylesheet for the travel collection |
| `site/reading.css` | Stylesheet for the readingbook collection. Loads after `main.css` |
| `site/APPLYING.md` | How a site repo wires it all up |
| `logo/` | Every logo file, plus a comparison sheet of the crops at four sizes |

## Using it on a site

1. Copy `tokens.css` into the repo and link it after the Google Fonts link.
2. Put `data-theme="light"` on `<html>`; swap to `"dark"` for the night theme.
   Leave `data-collection` off unless the site is the essays site, which sets
   `data-collection="readingbook"` and also links `site/reading.css`.
3. Write all page CSS against the variables — `var(--brand)`, `var(--space-5)`, `var(--radius-lg)`. No raw hex in a stylesheet, ever.
4. Copy what you need from `logo/` into the site's assets folder.

## Using it in a new chat

Say: *"Use the BoundlessDuo design system"* and paste the link above. The system is readable by agents — the README, the tokens and the component guidelines all come through, so a new page comes out on-brand without re-explaining any of it.

## Using it in a site repo

See `CONSUMING.md` — it holds the block to paste into that repo's `CLAUDE.md`, and `scripts/` holds the sync scripts that pull the current files in.

## Regenerating tokens.css

Whenever `tokens.json` changes, `tokens.css` has to be regenerated from it. The design system does this itself when a change is saved there — download the new `tokens.css` from the system rather than hand-editing this copy.
