# T23 — Goalkeeper AI

**Repo:** footy-fc-frontend · **Depends on:** T21 · **Blocks:** T25

## Description
Both keepers (user AI + opponent) with stat-legible shot-stopping, cross handling, and
distribution.

## Tasks
- [ ] **Positioning:** hold the ball-goal bisector, depth from ball distance (edge of
      6-yard for far play, aggressive sub-near-post coverage for tight angles);
      `gkPositioning` = positioning error magnitude
- [ ] **Shot response pipeline:** reaction delay (← `gkReflexes`, + shot distance) →
      dive decision (reachable? ← `gkDiving` + height-derived reach vs ball arrival
      point/time) → outcome: catch (slow/close, `gkHandling`), parry (direction-aware:
      strong hands push wide, weak spill into danger), beaten
- [ ] Special saves: spread for 1-on-1s (T25 AI shoots vs this), stay-big vs chips
      (`gkPositioning` reads the chip early or not — T21's chip counterplay)
- [ ] **Crosses:** claim vs punch decision from arrival height, crowd density,
      `gkHandling`; misjudge chance for low ratings
- [ ] **1-on-1 rush:** user-triggered (`I` in box, T17) and AI-triggered (through-ball
      chases); rushing narrows the angle but opens the chip
- [ ] **Distribution:** after catch/goal kick — throw to open fullback, short pass, or
      long punt (`gkKicking` error); simple decision: nearest safe open teammate
- [ ] Penalty behavior: dive direction guess weighted by shot placement history in the
      match (very light model)

## Acceptance criteria
- Identical 100-shot script vs a 60-GK and an 85-GK: save-rate gap ≥ 15pp, and the
  85-GK's parries go wide, not central (assert spill positions)
- Taller GK reaches top-corner balls a short GK cannot (reach test)
- GK never gets pulled outfield by switching (T18 rule holds); distribution never
  passes directly to an opponent in the box
