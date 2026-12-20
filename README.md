# Concreation Infra

Interactive scroll-driven cinematic tour of an alpine residence tower, ready for zero-config static deployment on Vercel.

## What's Included

- **Static output directory**: `dist/`
  - `index.html` — self-contained tour experience with embedded `Playfair Display` and `Montserrat` WOFF2 fonts, scroll-synced chapters, WebCodecs flight-clip scrubbing (with automatic WebP still fallback and reduced-motion / Save-Data support), interactive timeline & altitude rail, live searchable tour menu, saved stops shortlist (`localStorage`), shareable chapter links, and `EN` / `FR` / `DE` language switching.
  - `404.html` — styled fallback page for missing routes.
  - `favicon.svg` & `manifest.webmanifest` — icon and web app manifest.
  - `robots.txt` — crawler configuration.
- **Vercel config**: `vercel.json` (static preset, `outputDirectory: "dist"`, `cleanUrls`, security headers, and cache headers).

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the repository in [Vercel](https://vercel.com/new).
3. Keep the defaults — `vercel.json` automatically configures:
   - Framework Preset: **Other** (`null`)
   - Build Command: **None** (`null`)
   - Output Directory: **`dist`**
4. Click **Deploy**.

## Local Preview

Serve `dist/` with any static file server:

```bash
npx serve dist
```
