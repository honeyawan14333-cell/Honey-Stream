# HONEY STREAM — Admin Starter

A responsive React + Vite admin starter with Supabase email/password authentication and TMDB movie/TV search. The original ZIP contained only a welcome `index.html` and a short README; this project replaces that placeholder with a working starter dashboard.

## 1. Run locally

1. Install Node.js 20 or newer.
2. Extract this ZIP and open the `Honey-Stream` folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Fill in the three values described below.
6. Run `npm run dev` and open the local URL shown in the terminal.

```bash
npm install
cp .env.example .env.local
npm run dev
```

### Environment variables

- `VITE_SUPABASE_URL`: Supabase Project URL.
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Supabase publishable key (or legacy anon key). Never use a `service_role` or secret key in the browser.
- `VITE_TMDB_API_KEY`: TMDB API key. This is used by browser-side search; follow TMDB's attribution and usage terms. For production, proxy TMDB requests through a serverless function if you need to keep the key private.

The GitHub Actions secrets you previously added are not automatically available to a browser app. They must be mapped into the build workflow, or use a hosting provider's environment-variable settings. Do not commit `.env.local`.

## 2. Supabase requirements

This starter expects the tables created by your earlier SQL setup: `profiles`, `customers`, `iptv_lines`, `live_channels`, `movies`, `series`, and `site_settings`.

It signs in using Supabase Auth and reads the dashboard data under your Row Level Security policies. The signed-in user must have a row in `public.profiles` with `role = 'admin'`. If you already ran the earlier admin-profile SQL, verify that row exists before testing the dashboard.

**Important security note:** do not expose IPTV usernames/passwords or private stream URLs to public/anonymous users. Review RLS policies before adding real customer data. This starter deliberately does not include public reads of IPTV line credentials.

## 3. GitHub upload

1. Open your `Honey-Stream` repository.
2. Choose **Add file → Upload files**.
3. Upload the contents of this extracted folder (not the ZIP itself). Keep the folder structure, including `src/`.
4. Commit the changes to your default branch.

## 4. Deploy

This is a Vite app. Deploy the repository with Vercel, Netlify, or GitHub Pages (with the appropriate Vite base path). Add the same `VITE_` environment variables in the hosting provider's project settings and trigger a new deployment. GitHub repository secrets alone do not deploy a site.

## Included now

- Responsive navy/cyan admin layout and login screen.
- Supabase email/password sign-in and sign-out.
- Overview counts from the Supabase tables.
- TMDB search for movies and TV series, with import into `movies` / `series`.
- Local browser branding preview for site name and logo.

## Not included yet

This is a first functional foundation, not a finished IPTV panel. Customer/line/channel create-edit-delete forms, Supabase Storage logo uploads, server-side TMDB proxy, episode/season management, audit logs, and production deployment configuration still need to be implemented and tested against your exact Supabase schema.

HONEY STREAM is an independent project and is not affiliated with or endorsed by TMDB. Include the TMDB logo and required attribution on any public-facing product using TMDB data, according to TMDB's current terms.
