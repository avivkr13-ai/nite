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

## Accounts and sync (v3.0.3)

- Sign-in: email link (Supabase Auth). The Account tab opens it.
- Trips are saved to Supabase (`trips` table) a second after each change, and update live for everyone planning the same trip.
- Invite: "Invite a friend to plan this trip" shares `/?join=<token>`. The friend signs in and the trip is added to their account.
- Offline: everything still works on the phone; changes sync when back online and edited again.
- The Supabase client is bundled in `app/vendor/` (no CDN).
- Database rules: see `supabase/schema.sql`.
