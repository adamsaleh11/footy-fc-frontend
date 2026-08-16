# T35 — Balancing & playtest pass

**Repo:** footy-fc-frontend (joint with BE for progression tuning) · **Depends on:** T34

## Description
The tuning sweep across every constant introduced in T13–T27 (`tuning.ts`) and the BE
rating constants (T28), driven by structured playtests.

## Tasks
- [ ] Run ≥5 playtest sessions (≥3 distinct players, all difficulties); collect via a
      structured feedback form: feel of pass/shot/dribble error, AI fairness,
      difficulty gaps, control comfort (two-hand layout), top frustrations
- [ ] Instrumented data pull: xG logger (T21), pass-completion distributions (T20),
      AI possession/shot counts per difficulty (T25), average match score lines
- [ ] Tune, in order: shot error curves (goals per match target: ~2–5 total on medium)
      → pass error curves → dribble touch spacing vs tackle windows (attack/defense
      balance) → AI difficulty knobs → stamina drain
- [ ] **Joint with BE dev:** tune T28 weights so average delta ≈ +0.1/match for decent
      play on medium; verify soft-cap approach feels earned (~100+ good matches from
      65 → high 80s)
- [ ] Fix the top 10 feel issues from playtests (tracked as checkboxes here)
- [ ] **Deliverable: `docs/TUNING.md`** — every final constant with a one-line
      rationale, plus the playtest findings summary

## Acceptance criteria
- `docs/TUNING.md` committed with final values for every `tuning.ts` + T28 constant
- Medium difficulty: competent tester wins ~60% of matches with 2–5 total goals/match
  (session data attached)
- Post-tuning progression sim (scripted 50 matches, mixed ratings) lands average delta
  in +0.05…+0.15
- All top-10 feel issues closed or explicitly deferred with reasons

## Post-v1 backlog (carried from original plan)
- Offside (state-machine hook left in T26)
- Set-piece aiming UI (free kicks/corners)
- Real-time multiplayer (authoritative server — Colyseus — separate project phase)
- 3D renderer swap (Three.js) — enabled by the T03 `game/` isolation rule
- Expanded skill-move catalog + player traits
