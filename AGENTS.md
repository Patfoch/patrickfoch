# Project Guide

- `site/` is the static web root published by Netlify. It contains the HTML pages, shared styles in `site/css/`, browser scripts in `site/js/`, images in `site/img/`, and content in `site/data/site.json`.
- Keep page-to-page and asset URLs compatible with `site/` being served at `/`. Use plain HTML, CSS, and JavaScript; there is no bundler or compilation step.
- `site/admin.html` edits a browser-local preview and exports JSON; it does not update deployed files. Edit `site/data/site.json` for changes that should reach all visitors.
- `site/_headers` preserves the source project's no-index setting. Keep it unless the project owner asks to allow indexing.
