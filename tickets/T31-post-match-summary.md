# T31 — Post-match summary screen

**Repo:** footy-fc-frontend · **Depends on:** T27, 🔗 BE T29 · **Blocks:** T32

## Description
The payoff screen: result, ratings, and progression deltas — displayed only after the
server has computed them.

## Flow
`MATCH_END` → summary page (react, not Phaser) → auto-submit `POST /matches` →
render **server's** response (never locally-computed ratings).

## Tasks
- [ ] Hero: final score, difficulty, MOTM card (avatar, rating badge)
- [ ] Player list: XI + used subs — match rating, overall change with green ▲ /
      red ▼ + new overall, animated count-up for deltas
- [ ] Tabs: Summary | Team stats (shots, possession, pass acc, tackles, fouls) |
      Player stat sheet (sortable table from the submitted payload)
- [ ] Submission states: pending (spinner over blurred summary), success, retry on
      network failure (payload held in store; retry button; warn on navigate-away
      while unsubmitted), rejected-by-server (400) → apologetic error, no progression
      shown, log payload for debugging
- [ ] "Continue" → invalidate team caches → `/team` (updated overalls visible
      immediately on squad screen)

## Acceptance criteria
- Displayed deltas exactly match DB values (integration test: compare screen values vs
  `GET /teams/me` after)
- Kill the network mid-submit → retry succeeds without duplicate submission
  (BE T29's duplicate window verified end-to-end)
- No rating/delta is ever rendered from client-side computation
