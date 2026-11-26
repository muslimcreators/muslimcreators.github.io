# MuslimCreators

**A professional discovery and collaboration network connecting Muslim creators with businesses worldwide.**

Live site: https://muslimcreators.github.io/

## About this repository

This is the static landing website for MuslimCreators, hosted on GitHub Pages. It's built with plain HTML, CSS and vanilla JavaScript: no frameworks, no build step and no server-side code.

```
.
├── index.html     # Single-page landing site
├── styles.css     # All styles; brand colours are CSS variables in :root
├── main.js        # Mobile menu, active-link tracking, scroll reveal
├── 404.html       # Custom not-found page
├── robots.txt
├── sitemap.xml
├── .nojekyll      # Serve files as-is (skip Jekyll processing)
└── images/        # Official logos (originals + resized web copies), favicons, social image
```

The resized images are scaled copies of the official artwork. The artwork itself hasn't been modified.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deployment

GitHub Pages → **Deploy from a branch** → `main` / `(root)`. Every push to `main` publishes automatically.

## Editing notes

- **Colours:** change the variables at the top of `styles.css`.
- **Social links:** a commented-out block in the footer of `index.html` is ready for verified profile URLs.
- **Copy:** all text lives in `index.html`.

© 2026 MuslimCreators. All rights reserved.
