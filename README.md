# Pareeksa

A thin, self-contained wrapper that frames the OCR application under the
Pareeksa name. It is a single static page: a full-viewport `<iframe>` plus a
branded loading splash. No build step, no dependencies.

- `index.html` — the wrapper (inline CSS + a few lines of JS).
- `assets/` — Pareeksa favicon and mark.

The embedded app is loaded with an opt-in `?embed=1` flag so it hides its own
logo and product name, letting this wrapper supply the identity. The address
bar shows this site's domain; the browser tab shows **Pareeksa**.

## Deploy

Served as static files via GitHub Pages from the `main` branch root.
