# Phantom Thrett — site (preview)

The website for the musical artist Phantom Thrett. It is one self-contained
`index.html` (plain HTML, CSS and JS, no build step or framework). Fonts load
from Google Fonts. Pages are hash routes (`#archive`, `#channel`, `#moments`,
`#about`, `#shop`, `#letters`), so the host needs no rewrites.

This is a private preview for the artist: every route is served with
`X-Robots-Tag: noindex` (see `vercel.json`).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Hosted on Vercel (project `phantom-thrett`), connected to this GitHub repo.
Every push to `main` deploys to production.

To deploy by hand with the Vercel CLI:

```bash
vercel --prod
```

`vercel.json` sets no build command and serves the repo root as-is.
