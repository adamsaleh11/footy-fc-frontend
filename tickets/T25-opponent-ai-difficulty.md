# T25 — Opponent team AI + difficulty tiers

**Repo:** footy-fc-frontend · **Depends on:** T23, T24 · **Blocks:** T26

## Description
The full 11-player opponent: reuses T24 shape/role behaviors, adds ball-carrier
decision-making and a difficulty system that scales intelligence — never stats.

## Tasks
- [ ] **Opponent squad generation:** 15-man AI team generated per match around the
      user's average overall (difficulty offsets: easy −5, medium 0, hard +3), built
      through the same T07-mirror derivation constants so AI players obey the same
      stat physics
- [ ] **Ball-carrier brain** (utility scoring, evaluated every ~200ms):
      - candidate actions: safe pass / forward pass / through ball / cross / dribble
        at defender / skill move (stat-gated) / shoot / clear (defensive third)
      - each scored by expected value: openness of lanes (reuse T20 error model as
        the AI's own risk estimate), shot quality (distance/angle — reuse T21 xG
        logger's function), pressure, game state (losing late → riskier)
- [ ] **Off-ball opponent:** T24 behaviors mirrored; opponent GK = T23
- [ ] **Difficulty tiers** (all in `tuning.ts`):
      | Knob | Easy | Medium | Hard |
      |---|---|---|---|
      | Decision re-eval interval | 400ms | 250ms | 150ms |
      | Pass-risk appetite | low | med | high |
      | Press trigger distance | short | med | long |
      | Skill-move usage | never | rare | contextual |
      | Marking tightness | loose | med | tight |
      | Deliberate error injection (misplaced simple passes) | 12% | 5% | 1% |
- [ ] **No stat cheats:** AI players use identical locomotion/pass/shot error models
      as user players — verify by code path, not by promise
- [ ] Kickoff/restart behaviors (works with T26)

## Acceptance criteria
- Medium beats a scripted passive player (no inputs) by ≥3 goals but loses to a
  competent test player across 5 matches
- Hard AI demonstrably attempts through balls, switches of play, and contextual skill
  moves (event log evidence)
- Grep-level check: no difficulty branch touches attribute values or error-model
  multipliers other than the documented knob table
