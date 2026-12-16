# Bingo Image Lucky Draw

Single-file lucky draw web app. All board data (image pool, draw history, sound
preference) is auto-saved in the visitor's browser via IndexedDB
(localStorage fallback) — nothing is sent to a server.

## Deploy to Vercel

```bash
npx vercel --prod
```

Zero build step required; `index.html` is served as a static file.
