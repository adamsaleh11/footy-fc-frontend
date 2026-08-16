# T32 — Progression history UI

**Repo:** footy-fc-frontend · **Depends on:** T31, 🔗 BE T30 · **Blocks:** T34

## Description
Where players see growth: per-player history page and team stats page, from T30 read
endpoints.

## Tasks
- [ ] `/players/:id` page:
      - overall-over-time line chart (from `statHistory`), soft-cap line at 90 shown
      - last-5 form strip (rating chips, color-scaled)
      - career totals: apps, goals, assists, avg rating, clean sheets (GK/DEF)
      - per-match table (paginated via T30 cursors)
- [ ] Team stats section on `/team`:
      - record + goal difference
      - top scorers / top assisters (top 5)
      - average squad overall trend (10-match series)
- [ ] Charts: lightweight (recharts or hand-rolled SVG — no heavy chart lib in the
      game bundle; code-split from `/play` route)
- [ ] Empty states: 0-match players/teams get a friendly "play your first match" state,
      not empty axes

## Acceptance criteria
- Charts render from real match data after 3 played matches (manual QA script)
- Pagination fetches on scroll/next without refetching page 1
- `/play` bundle size unchanged (chart code split verified in build output)
