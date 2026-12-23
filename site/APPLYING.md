# Applying the style guide to the GitHub Pages sites

## 1. How the repos fit together

Both sites sit on the **same origin**, which is what makes one shared stylesheet possible.

| Repo | Kind | Serves at |
| --- | --- | --- |
| `theboundlessduo/theboundlessduo.github.io` | **User site** | `https://theboundlessduo.github.io/` |
| `theboundlessduo/some-assembly-required` | **Project site** | `https://theboundlessduo.github.io/some-assembly-required/` |

Because a project site is a sub-path of the user site, **a project site can link the user site's CSS with an absolute path** — `/assets/css/tokens.css` — and get the same file. One copy, both sites, no duplication. If a custom domain is added later, both move together and the path still resolves.

## 2. Where the files go

In **`theboundlessduo.github.io`** (the travel site — this is the canonical copy):

```
assets/
  css/
    tokens.css      <- from the brand repo's tokens.css. Generated; never hand-edit
    main.css        <- from the brand repo's site/main.css
    reading.css     <- from the brand repo's site/reading.css (readingbook only)
  img/
    favicon-32.png
    apple-touch-icon-180.png
    boundlessduo-mark.svg
    og-night-1200x630.png
    boundlessduo-avatar-night.png
_includes/
  head.html         <- replace with the brand repo's site/head.html
  footer.html       <- replace with the brand repo's site/footer.html
```

In **`some-assembly-required`**, add a `_includes/head.html` that links the same stylesheets by absolute path, **in this order**, and puts the collection on `<html>`:

```html
<link rel="stylesheet" href="/assets/css/tokens.css">
<link rel="stylesheet" href="/assets/css/main.css">
<link rel="stylesheet" href="/assets/css/reading.css">
```

```html
<html lang="en" data-collection="readingbook">
```

It still needs no CSS of its own. `reading.css` is entirely scoped to
`[data-collection="readingbook"]`, so the order above matters — it has to come
after `main.css` — but it cannot affect anything else.

**The travel site sets no `data-collection` attribute at all.** Absent means
`travel`, which is exactly what every page got before collections existed, so
ArriveReady needs no markup change for any of this.

### 2.1 Essay markup

An essay page wraps the rendered markdown in `.essay-body`:

```html
<article class="essay">
  <h1 class="essay-title">The flat-pack wardrobe</h1>
  <p class="essay-dateline">Some Assembly Required · nine minutes</p>
  <p class="essay-standfirst">One sentence saying why this is worth nine minutes.</p>
  <div class="essay-body">{{ content }}</div>
</article>
```

The wrapper is not decoration. The title, dateline and standfirst are
paragraphs too, so a rule aimed at `.essay p` indents the standfirst and hangs
the opening initial off the dateline instead of off the prose. Give the
content its own wrapper and the ambiguity disappears.

The index of essays uses `.shelf`, with `.shelf-title`, `.shelf-meta`,
`.shelf-pull` and a `.read-on` link. `.shelf-pull` is the essay's **actual
opening line**, not a summary written for the index — an index earns a click
by showing a sentence of the writing, not by promising one.

## 3. Wiring it up

1. Copy the files as laid out above.
2. `head.html` already sets `data-theme` on `<html>` **before paint**, from `localStorage` first and the OS preference second. That is why there is no flash of the wrong theme.
3. Add a toggle anywhere in the masthead:

```html
<button class="theme-toggle" type="button" onclick="
  var r = document.documentElement;
  var next = r.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
  r.setAttribute('data-theme', next);
  try { localStorage.setItem('bd-theme', next); } catch (e) {}
"><span class="on-light">Dark</span><span class="on-dark">Light</span></button>
```

Give it **both** labels and let `main.css` show the one that matches
`data-theme`. Writing the label from script instead forces the markup to ship
one of the two as a guess, and anyone on the theme it guessed wrong sees the
word change under them once the script runs. `data-theme` is already on
`<html>` before paint, so the CSS gets it right on the first frame.

4. Commit and push. Pages rebuilds in about a minute.

## 4. The rule that keeps it consistent

**No raw hex, no raw pixel value, in `main.css`, `reading.css` or any page CSS.** Everything comes from a token: `var(--brand)`, `var(--space-5)`, `var(--radius-lg)`. There are **no exceptions left** — the filter bar used to be one and is now the `--bar-bg`, `--bar-ink`, `--bar-ink-muted` and `--bar-line` tokens.

Write page CSS against `var(--accent)` rather than `var(--heart)` wherever you mean "this page's accent". That is what makes a rule work in both collections.

When a token changes in the design system, download the regenerated `tokens.css`, drop it in, and every page follows. Nothing else has to be touched.

## 5. Adding a city — unchanged

The data-driven setup still works exactly as before: copy `_data/cities/barcelona.yml`, copy `_cities/barcelona.md` and change `city:`. The styling is in `main.css` and applies to every city automatically.
