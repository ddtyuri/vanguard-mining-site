# Vanguard Mining — Static Website

A fully static, responsive marketing site for a mineral processing and equipment engineering business.

## Structure

```
index.html              Homepage (hero, about, services, values, equipment, CTA, footer)
assets/css/style.css    All styles (no framework, no build step)
assets/js/main.js       Mobile menu, sticky header, scroll reveal, counters, back-to-top
.nojekyll               Tells GitHub Pages to serve files as-is
```

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploying to GitHub Pages

1. Push this folder to a public repository (files must be at the repo root).
2. In the repository: **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**, Branch: **main**, Folder: **/ (root)**.
4. Save. The site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

## Notes

- All copy is original text written for this build; no third-party content, images or trademarks are bundled.
- Illustrations are inline SVG, so there are no image assets to upload and nothing to break.
- Fonts load from Google Fonts; the page still renders with system fallbacks offline.
- To rebrand: replace the phone, email, address and logo wordmark in `index.html`, and the `--brand` colour in `style.css`.
