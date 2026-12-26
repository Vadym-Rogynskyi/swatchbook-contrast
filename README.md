# Swatchbook

Build a color palette and see at once which pairs people can actually read, including people with color blindness.

**Live site:** https://vadym-rogynskyi.github.io/swatchbook-contrast/

![Screenshot of Swatchbook](cover.jpg)

## What it does

- Contrast matrix for every pair with WCAG grades
- Four color-vision simulations
- Auto-fix that nudges a color until it passes
- Sample page, poster and chart in your palette
- Export as CSS variables or JSON

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
