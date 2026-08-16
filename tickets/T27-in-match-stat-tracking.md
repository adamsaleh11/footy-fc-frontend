# T27 — In-match stat tracking

**Repo:** footy-fc-frontend · **Depends on:** T26 · **Blocks:** T31

## Description
The event log that becomes the BE T29 payload. Accuracy here IS progression accuracy —
this must match what actually happened on the pitch.

## Tasks
- [ ] `game/systems/statTracker.ts`: subscribes to gameplay events (emitted by
      T19–T23 systems — add emission points where missing), never inspects state
      directly
- [ ] Per-player counters (exactly the BE T28 input shape from shared types):
      goals, assists (last teammate pass within 10s window, no opponent touch that
      resets), shots + on-target, passes attempted/completed (deflections = incomplete),
      key passes (pass → shot within 5s), dribbles completed (skill move or carry past
      an engaged defender), tackles won/lost, interceptions, blocks, fouls,
      duels won/lost (shoulder challenges, shielding contests, 50/50s),
      saves, goals conceded (GK + all defenders on pitch), clean sheet, distanceKm,
      minutesPlayed (subs handled via T26 freeze)
- [ ] Edge-case rules documented in code: own goals (no goal credit, conceded counts),
      deflected shots (last attacker touch = shooter), penalty scorer credit
- [ ] Dev tooling: `F11` live stat-sheet overlay; JSON export of the event log for
      manual verification
- [ ] On `MATCH_END`: assemble the exact `POST /matches` payload (validated against
      shared zod schema client-side before send — catch drift in dev, not in prod 400s)

## Acceptance criteria
- Manual verification match: hand-count 15+ events of 6 different types from a recorded
  test half — sheet matches 100%
- Assist window rules verified by scripted sequences (opponent touch kills assist)
- Payload passes the shared schema and BE T29 plausibility bounds for a normal match
