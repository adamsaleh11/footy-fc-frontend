# T34 — Frontend deployment (Vercel)

**Repo:** footy-fc-frontend · **Depends on:** T32, 🔗 BE T33 · **Blocks:** T35

## Description
Ship the frontend and close the production loop.

## Tasks
- [ ] Vercel project from the GitHub repo; `VITE_API_URL` = production API URL;
      SPA rewrite (all routes → `index.html`)
- [ ] Coordinate with BE: set `CORS_ORIGIN` on the API to the Vercel production URL
      (and preview-deploy origin policy — either allow `*.vercel.app` previews on a
      staging API or document that previews use mocks)
- [ ] Production build checks: source maps off (or hidden), bundle analysis — Phaser
      chunk split from the app shell so `/login`→`/team` never downloads the engine
- [ ] `VITE_USE_MOCKS` guaranteed off in production build (build-time assert)
- [ ] Full production smoke: register → build 15-man squad → set lineup → play a full
      match on medium → submit → summary → history charts

## Acceptance criteria
- The complete flow above works on production URLs from a clean browser profile
- Lighthouse perf ≥ 80 on `/login` and `/team`; `/play` reaches 60fps in prod build
- API rejects requests from non-Vercel origins (CORS verified)
