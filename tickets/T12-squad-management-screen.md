# T12 — Squad management screen

**Repo:** footy-fc-frontend · **Depends on:** T11, 🔗 BE T09 · **Blocks:** T13 (data feed)

## Description
The `/team` home screen: formation pitch view, lineup editing, player cards. This is
also where "Play match" launches `/play`.

## Tasks
- [ ] Pitch view: formation slots rendered on a top-down pitch; drag & drop players
      between XI slots and the 4-man bench (also click-to-swap for accessibility)
- [ ] Formation switcher (the 5 formations from BE T08) — re-slots XI sensibly
- [ ] Player detail card on click: avatar, position, overall, attribute radar,
      weak foot, form arrow (▲/▼ from last-3 `overallDelta` sum), last-5 ratings
- [ ] Save lineup → `PATCH /teams/me/lineup`; optimistic update with rollback on error
- [ ] Guard rails mirroring server rules: exactly one GK in XI, all slots filled
- [ ] "Play match" button (difficulty select: easy/medium/hard) → `/play` with lineup
      passed via the team store

## Acceptance criteria
- Lineup changes persist via API and survive refresh
- Dragging the GK out without a replacement GK is blocked with inline feedback
- Team record (W-D-L) displayed from `GET /teams/me`
