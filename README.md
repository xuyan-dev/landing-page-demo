# Landing Page Demo

A modern, responsive one-page marketing site built with plain HTML, CSS and
vanilla JavaScript — no frameworks, no build step.

![Preview](preview.svg)

## Live demo

After enabling GitHub Pages for this repository:

https://xuyan-dev.github.io/landing-page-demo/

## What's inside

- Sticky, blurred navigation with a working mobile menu
- Two-column hero that stacks cleanly on phones
- Feature grid, workflow section with a CSS-only illustration, and a pricing card
- Scroll-reveal animations with `prefers-reduced-motion` support
- Fluid type with `clamp()` and a single set of CSS custom properties

## Make it yours

1. Open `styles.css` and edit the values in `:root` — colours and radius update the
   whole page.
2. Replace the copy in `index.html`.
3. The decorative "dashboard" in the hero is pure HTML/CSS, so it resizes with the
   layout without images.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## License

MIT — see [LICENSE](LICENSE).
