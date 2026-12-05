# NITE

Plan your trip by nights, not days.

## What is here

- `app/` – the web app as it runs on Netlify today (v3.0.2). A single-file vanilla JS app (`app/index.html`) with an offline service worker (`app/sw.js`), country data (`app/countries.json`), flags and city photos.

## Run it locally

```bash
cd app
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Netlify site `nite-app`: publish directory `app/`.

## Next

Stage 1 of the real app: sign-in, trips saved on a server (Supabase) and synced across devices, a share link for friends, and a real map (MapTiler).
