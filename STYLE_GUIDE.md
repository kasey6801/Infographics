# Infographics Style Guide

The shared design language for this collection: a "field guide" look in Royal violet,
built as fully self-contained single HTML files. Distilled from the landing page, the WARP
"What can your ISP see?" guide, and the Book Club guide. Use it as the default for new pages.

## Hard rules (non-negotiable)

- **One self-contained HTML file.** No CDN links, no external scripts or stylesheets, no web
  fonts, no analytics/trackers/runtime network calls. Inline CSS and minimal inline JS only.
  If a library is unavoidable (for example Chart.js), vendor it inline into a `<script>`.
- **System font stack only. Never Google Fonts.**
- **No em dashes** in prose. Use commas, colons, periods, or middots.
- **Define every acronym.** Spell out the full term on first use with the short form in
  parentheses, then use the short form thereafter: `gigawatts (GW)`, `gross domestic product
  (GDP)`. This applies to units, currencies, organisations, and technical terms alike, and it
  applies in figure captions and `.src` source labels as well as in body prose. Two carve-outs:
  verbatim titles in the reference list keep the source's own wording, and a page that uses many
  short forms should also carry an **Abbreviations** block in the footer so any label can be
  decoded without hunting for its first use. Chemical formulae and model designations
  (`CO<sub>2</sub>`, `CAP-1400`) still get a gloss on first use.
- **MIT License footer** on every page, linking to the repo `LICENSE`.
- **Accessibility:** semantic HTML, `aria-label` on icon buttons, visible `:focus-visible`
  outlines (`--accent`), strong contrast.
- **External links:** `target="_blank" rel="noopener"`. Consider
  `<meta name="referrer" content="no-referrer">`.

## Palette: Royal violet

The palette for every page in the collection. Declare it as CSS variables in `:root`.

```css
:root{
  --sans:system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  --mono:ui-monospace,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace;
  --paper:#E4DEF3;     /* page background        */
  --paper-2:#DCD4ED;   /* secondary surface      */
  --card:#F0EAFC;      /* card surface           */
  --ink:#1B191F;       /* text, bold borders     */
  --ink-soft:#484450;  /* muted text             */
  --line:#BFB5D3;      /* subtle borders/dividers*/
  --accent:#6840A6;    /* primary accent: links, eyebrows, focus outlines */
  --seal-green:#2E6149;/* secondary accent: .md links, "safe" */
  --alert:#B23A2E;     /* warnings and "exposed" only, never decoration */
  --shadow:0 2px 0 rgba(27,25,31,.14); /* hard "printed" offset shadow */
  /* the same in light and dark, so do not override these in dark mode */
  --btn:#6840A6;       --btn-text:#F0EAFC;    /* buttons, step circles */
  --panel:#1B191F;     --panel-text:#E4DEF3;  /* inverted panels, pre blocks */
}
```

The `body` sits on `--paper` with two faint radial gradients: a soft white highlight at the
top-left and a soft dark tint at the bottom-right.

- **Red means warning.** Purple took over links and buttons, so red is free to carry meaning.
- **Put `--alert` text on `--card` or `--paper`, not `--paper-2`.** On `--paper-2` in light mode
  its contrast is 4.15:1, below the 4.5:1 minimum. Every other text color passes on all three
  surfaces in both modes.

## Typography and layout

- **Mono, uppercase, wide tracking** (letter-spacing ~`.12-.18em`) for eyebrows, section
  labels, tags, and code.
- **`h1`** heavy (800-900 weight), responsive with `clamp()`, tight letter-spacing. Body
  `line-height` 1.55-1.6.
- **Centered `.wrap`:** `max-width` ~720-760px for reading pages, ~980px for galleries and
  the landing page; `padding:0 22px`.
- Bold **1.5px `var(--ink)` borders** plus the hard offset shadow create the field-guide feel.

## Components

- **Cards:** `var(--card)` or `--paper-2` background, 1.5px border, radius 6-10px, hard shadow.
  Hover lifts with `translateY(-2px)` and a larger offset shadow.
- **Card grid:** `repeat(auto-fill,minmax(280px,1fr))` with `align-items:stretch`. Make cards
  equal height (`li{display:flex}` + `.card{flex:1}`) and pin the action row to the bottom
  (`margin-top:auto`). Cap descriptions at four lines with `-webkit-line-clamp:4` so cards stay
  uniform. **Never shrink the font to make a card fit; cap the text instead.**
- **Card action links:** a mono `.82rem` row with a top-border divider, for example
  `Open guide →` (`--accent`) and `How this was made (.md) →` (`--seal-green`). Link `.md` writeups
  to the GitHub rendered blob view, not the raw file.
- **Inverted dark panels** (terminal, logbook, emphasis blocks): `background:var(--panel)` with
  `color:var(--panel-text)`. These stay dark in dark mode.
- **CTA buttons and numbered-step circles:** `--btn` background with `--btn-text` text.
- **Code:** inline `code` with a faint tinted background; `pre` blocks dark
  (`--panel` background, `--panel-text` text) in both themes.

## Dark mode (standard on every page)

Override the variables under `[data-theme="dark"]` on `<html>`:

```css
[data-theme="dark"]{
  color-scheme:dark;
  --paper:#16141A; --paper-2:#1D1A22; --card:#201D25;
  --ink:#E7E0F6;   --ink-soft:#AEA6BE; --line:#3B3647;
  --accent:#AD96E0; --seal-green:#69B294; --alert:#E08A7C;
  --shadow:0 2px 0 rgba(0,0,0,.45);
}
```

- Fix hardcoded literals in dark: tone the body white-gradient highlight down to about `.04`,
  flip any hardcoded light backgrounds to dark surfaces and dark-on-light text to light, and
  keep **button** backgrounds on `--btn`, not the lighter dark-mode `--accent`, so their text
  stays high-contrast.
- **Toggle:** a fixed top-right `#theme-toggle` button (mono) showing `🌙 Dark` / `☀️ Light`.
- **No flash:** a head `<script>` sets the theme before paint from `localStorage('theme')`,
  falling back to `matchMedia('(prefers-color-scheme: dark)')`. The click handler flips
  `data-theme` and persists to `localStorage` under the shared key **`theme`**, so the whole
  site stays in sync. Light is the absence of `data-theme`; dark is `data-theme="dark"`. A
  deliberately dark-first page (for example a developer dashboard) may invert this default.
- **Chart.js:** canvas colors are set in JavaScript and CSS cannot reach them. Use neutral
  axis and grid colors that read in both themes, or re-render the charts on toggle.

## When color carries meaning

Keep colors that tell the reader something, even where they fall outside the palette:

- **Red and green** for exposed/safe, mistakes, deprecations, and warnings (WARP guide, Chess Tutor).
- **EV green and ICE orange** in the cost comparison.
- **CAD-NATO report:** Canada is always red (`#D62828`) in the NATO chart, the TL;DR, Caveats, and
  Investment headers are pink, and table columns keep their mint, amber, and teal tints.

If a caption or instruction names a color ("marked in purple"), update it with the color.

## Project conventions

- Each infographic lives in its own folder as `index.html` plus a companion explainer `.md`,
  giving a clean URL such as `/warp-isp-overview/`.
- The landing page (`index.html` at the repo root) groups guides into labelled sections and
  links to each folder with relative links.
- `.gitignore` is kept local only and is not tracked in this repo.
