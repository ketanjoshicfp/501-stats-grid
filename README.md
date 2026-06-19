# 501 · Stats Grid

A small, reusable **feature-cards / key-metrics band** for a marketing landing
page — the 501 "More than 12,000,000 delighted guests / Find us in 50 countries
/ Over 800,000,000 darts thrown" section.

On the live 501 site these three cards are **flat images** that a designer has to
re-export whenever a figure changes. This rebuilds them as a **live, data-driven
component**: the numbers are real text a CMS can edit, they animate up on
scroll, and the layout is responsive and accessible.

Built with **vanilla HTML, CSS and JS** and native browser APIs. No framework,
no build step, no dependencies. Drop the two files in `src/` into any page or
CMS and it works.

```
501-fun/
├── index.html            ← demo (declarative usage)
├── src/
│   ├── stats-grid.css    ← component styles
│   └── stats-grid.js     ← component behaviour (<stats-grid> custom element)
├── data/
│   └── stats.json        ← example CMS payload (remote-JSON mode)
└── README.md
```

## Quick start

```html
<link rel="stylesheet" href="src/stats-grid.css" />

<stats-grid aria-label="501 by the numbers">
  <ul class="sg__list">
    <li class="sg-card" data-accent="green" data-art="hands">
      <p class="sg-card__eyebrow">More than</p>
      <p class="sg-card__value" data-value="12000000" data-format="number">12,000,000</p>
      <p class="sg-card__caption">delighted guests</p>
    </li>
    <!-- …more cards… -->
  </ul>
</stats-grid>

<script src="src/stats-grid.js" defer></script>
```

Open `index.html` to see it running.

---

## Four ways to integrate (CMS-agnostic by design)

The same component supports four input methods so it fits whatever your CMS
makes easy:

**1. Declarative HTML (recommended).** The CMS templates plain `.sg-card` markup
inside `<stats-grid>`. Server-rendered, SEO-friendly, and works before — and
even without — JavaScript. See `index.html`.

**2. Inline JSON.** `<stats-grid data-stats='[{…}]'></stats-grid>` — handy when
the CMS can emit a JSON blob but not structured HTML.

**3. Remote JSON.** `<stats-grid data-src="data/stats.json"></stats-grid>` — the
component fetches and renders. See `data/stats.json` for the shape.

**4. Imperative API.** `customElements.get('stats-grid').render(el, data)` — for
React/Vue/Svelte glue or headless setups.

### Data shape (modes 2–4)

| field      | type   | notes                                                              |
|------------|--------|-------------------------------------------------------------------|
| `value`    | number | **raw** number, e.g. `800000000` (not `"800M"`)                   |
| `format`   | string | `number` → `800,000,000` · `compact` → `800M` · `none` → as-is    |
| `eyebrow`  | string | small line above the number, e.g. `"Over"`                        |
| `caption`  | string | label under the number, e.g. `"darts thrown"`                     |
| `accent`   | string | `green`, `pink`, `blue`, `amber`, `violet`                        |
| `art`      | string | illustration: `hands`, `globe`, `dart` (decorative)              |
| `suffix` / `prefix` | string | optional, e.g. `"+"`, `"$"`                              |
| `decimals` | number | fraction digits for the formatter                                 |

---

## Theming

Re-skin the whole band by overriding CSS Custom Properties — no rule edits:

```css
.sg {
  --sg-bg: #2c0a3e;          /* page background behind the cards */
  --sg-min-card: 260px;      /* width at which cards wrap to the next row */
  --sg-card-radius: 18px;
}
/* Add a colour: one selector, two variables (card fill + ink). */
.sg-card[data-accent="brand"] { --sg-accent: #ff5a36; --sg-ink: #2a0d00; }
```

Each card's fill, text and illustration colour all derive from `--sg-accent` /
`--sg-ink`, so a new theme is a one-line addition.

---

## Methodology & rationale

**Why a Custom Element + progressive enhancement (not a framework component).**
A landing-page widget has to survive being pasted into WordPress, HubSpot,
Webflow, a static site, or a React app. A native Custom Element is the only
"component" primitive every one of those understands. The numbers and labels are
real HTML, so they render server-side and are correct with JavaScript disabled;
JS is a pure enhancement layer (count-up, scroll reveal, and the decorative
illustration). If the script fails to load, the section degrades to a perfectly
readable static band.

**Why namespaced light-DOM instead of Shadow DOM.** Shadow DOM would isolate
styles but also block the host site's fonts, design tokens and global CSS — the
opposite of what a CMS embed wants. Instead every class is prefixed `sg-` and all
theming flows through CSS variables, so the component inherits the host's look
while staying collision-free.

**Why CSS Grid `auto-fit`/`minmax` for layout.** It gives 1 / 2 / 3 columns
across phone → tablet → desktop with **zero media queries and zero JS** for the
column count. It adapts to its container, not just the viewport — so it behaves
inside any CMS column width.

**Why the number is sized in container units (`cqi`).** A CMS can feed a value of
any length — `50` or `800,000,000`. Sizing the figure relative to its own card
(`container-type: inline-size` + `cqi`) means the number always fills the card
nicely and never overflows, whatever its length. Card proportions are locked with
`aspect-ratio` so the illustration always has room beneath the text.

**Why `Intl.NumberFormat` for the numbers.** Storing the raw value and formatting
at render time keeps grouping/locale correct (`12,000,000` in en, `12.000.000` in
de) and lets the count-up interpolate the real number. `compact` mode (`12M`) is
available for tighter layouts via one attribute.

**Accessibility decisions.**
- Cards are a real `<ul>`/`<li>` list, so assistive tech announces "list, 3
  items".
- During the count-up the value is `aria-hidden`, so screen readers don't hear a
  stream of partial numbers; the final value is exposed once, when it settles.
- `prefers-reduced-motion: reduce` disables the count-up, hover lift, card tilt
  and reveal — values appear instantly at their final figure.
- The illustrations are decorative inline SVG (`aria-hidden`, `focusable="false"`);
  meaning is carried entirely by the visible text.

**Security (CMS-fed content).** In the JSON/imperative modes, all author-supplied
text is written with `textContent`, never `innerHTML`, so a CMS value can never
inject markup or scripts. The only inline SVG is a fixed, in-code set selected by
an allow-list and parsed with `DOMParser` — no author input is ever interpreted
as markup.

**Why inline SVG illustrations.** They inherit `currentColor` (so they recolour
with each card automatically), stay razor-sharp at any size/DPI, add no extra
HTTP request, and need no fallback. They are injected by JS and kept out of the
authored markup, so the HTML a CMS templates stays clean.

**Performance.** No dependencies, `defer`-loaded. A single shared
`IntersectionObserver` handles all cards, and the count-up runs on
`requestAnimationFrame`.

---

## Browser support

Custom Elements, IntersectionObserver, `Intl.NumberFormat`, CSS Grid, container
queries (`cqi`) and `aspect-ratio` — all supported in current evergreen browsers
(Chrome/Edge/Firefox/Safari). Where `IntersectionObserver` is missing, cards
reveal immediately instead of on scroll (graceful fallback); where container
queries are missing, the value falls back to its clamped rem size.

---

*Typeface: the live 501 site uses **proxima-nova**; this demo substitutes
**Montserrat** (Google Fonts) for an equivalent weight. Swap the `--sg-font`
token to use the licensed brand font in production.*
