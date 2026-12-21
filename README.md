# Table Tennis H2H

Head-to-head records for eight Chinese men's table-tennis players (Ma Long, Fan Zhendong, Xu Xin, Wang Hao, Ma Lin, Wang Liqin, Zhang Jike, Wang Chuqin). Type a player's name, pick an opponent, and see their wins, win rate, win rate at the three major events (Olympics, World Championships, World Cup) and every recorded match.

## Features

- **Fuzzy player search** by Chinese name, with suggestions as you type.
- **Head-to-head card**: wins on each side, overall win rate, win rate at major events, and every recorded match, newest first.
- **Bilingual UI (中文 / English).** Names and match records are shown in pinyin with `pinyin-pro`. The first visit picks the language by country (Cloudflare's `/cdn-cgi/trace`, then `ipapi.co`, then the browser language). After that the user's choice is saved.
- **Mobile layout**: on a portrait screen both players' photos stay on one row.

## Architecture

```
frontend/   React 19 + Vite. Reads from Supabase when VITE_SUPABASE_* is set,
            otherwise calls the local FastAPI backend.
backend/    FastAPI (main.py): /api/players, /api/search-player/{name},
            /api/get-h2h/{a}/{b}. Data lives in main.py; scripts/ export it
            to JSON / SQL for Supabase.
supabase/   schema.sql (tables + read-only RLS for anonymous users)
            and SQL patches for data updates.
docs/       Deployment guides (Cloudflare Pages + Supabase), in Chinese.
```

Two ways to run it:

| Mode | Data | Backend |
|---|---|---|
| Local | `backend/main.py` | FastAPI on `127.0.0.1:8000` |
| Deployed | Supabase Postgres (anonymous read-only via RLS) | None: static site on Cloudflare Pages |

## Run locally

```bash
# backend
cd backend
pip install fastapi uvicorn
uvicorn main:app --reload --port 8000

# frontend (another terminal)
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually <http://localhost:5173>).

## Deploy (Supabase + Cloudflare Pages)

1. In the Supabase SQL Editor run `supabase/schema.sql`, then `supabase/h2h_reset_full.sql` to load the data.
2. In Cloudflare Pages connect this repo. Build command: `cd frontend && npm ci && npm run build`. Output directory: `frontend/dist`.
3. Add the environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (see `frontend/.env.example`), then redeploy.

Step-by-step guide: [`docs/DEPLOY_CLOUDFLARE_SUPABASE.md`](docs/DEPLOY_CLOUDFLARE_SUPABASE.md).

**One source of truth.** All match data lives in `H2H_RECORDS` in `backend/main.py`. To update Supabase, regenerate the SQL with `python3 backend/scripts/export_h2h_to_sql.py` and run it, instead of editing rows by hand (see `supabase/更新步骤.md`).

## Data

Match records were compiled by hand from public results: international events, Chinese national events and the Chinese Super League. Some pairs only include international matches, and the app says so. Corrections are welcome as issues.

Player photos come from public sources and are used only in this non-commercial demo.

## Built with

React · Vite · FastAPI · Supabase (PostgreSQL, RLS) · Cloudflare Pages · pinyin-pro
