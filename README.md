# bpatel1121.github.io

Personal site. Static, no build step, no dependencies.

```
index.html    all content
styles.css    design system, layout, print rules
main.js       theme switch, scroll behavior, three widgets
preview.png   1200x630 social card
brij.jpg      portrait in the opening, 640x800
```

Live at [bpatel1121.github.io](https://bpatel1121.github.io).

## Local preview

```bash
python3 -m http.server 8000
```

## Notes

**Themes.** Three: default, `light`, `cyberpunk`. Each is a block of CSS variable
overrides keyed off a `data-theme` attribute on `<html>`, so one attribute re-skins
every surface at once. Contrast is audited per theme; every text token clears 4.5:1
against its own background.

**Widgets.** Three interactive figures, all plain SVG built in `main.js`.

- *Kelly sizing.* Typical and average bankroll paths are closed form; the faint runs
  behind them are simulated on a fixed seed using the same uniform draws at every
  setting, so moving a slider changes the strategy and not the luck.
- *Conditioning.* A lambda sweep on the damped Gram matrix, n=1000 k=30, each solver
  measured against a float64 QR reference. The data is a labeled array at the top of
  that block; regenerate it from the notebook to update, since the geometry is
  computed from those numbers and will not move on its own.
- *Covariance N/T.* Out-of-sample volatility of the minimum-variance portfolio at ten
  window lengths, N=100 stocks, copied from `results/qsweep.csv` in the
  learned-covariance-shrinkage repo. Rerun that repo and paste the rows back in to update.

**Figures.** Numbered by a CSS counter in page order, so adding or moving a `<figure
class="fig">` renumbers the rest. No figure number is typed by hand.

**Type.** STIX Two Text for prose and headings, Fira Sans for labels, tables and chart
text, both from Google Fonts. Inline code uses the reader's system monospace.

**Cache busting.** Assets load as `styles.css?v=3` and `main.js?v=3`. GitHub Pages
caches CSS and JS for ten minutes, which can leave a stale stylesheet against fresh
HTML. Bump both numbers when either file changes.

**Motion.** The page settles once on load and gives a little at the scroll edges; both
switch off under `prefers-reduced-motion`. Nothing fades in on scroll. With JavaScript
disabled the page is fully visible and each chart falls back to a sentence with its
numbers, via the `<noscript>` block in `index.html`.

**Social card.** `og:image` and `twitter:image` point at `preview.png` by absolute
URL, which scrapers require, so the domain is hard-coded. Update those tags plus
`og:url` and the canonical link if the site ever moves.
