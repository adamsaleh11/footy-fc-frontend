# T24 — Teammate AI (attack + defense shape)

**Repo:** footy-fc-frontend · **Depends on:** T22 · **Blocks:** T25

## Description
The 10 AI teammates around the controlled player: formation-anchored, role-aware,
and always offering options. This is the single biggest "does the game feel like
football" ticket.

## Tasks
- [ ] **Positioning backbone:** formation anchor points (from T12 lineup) warped by
      ball position (block shifts side-to-side and up-down the pitch) + role offsets
- [ ] **Role behaviors:**
      - fullbacks: overlap when their winger has the ball wide; tuck in defensively
      - wingers: hold width in build-up, cut inside in the final third
      - ST: stretch the back line; near/far-post runs on crosses
      - CDM: screen the back four, never joins the box
      - CM/CAM: rotate to offer between-lines options
- [ ] **Off-ball attack:** support triangle — always ≥2 options for the carrier:
      one short safe angle, one forward run; runs triggered by carrier context
      (winger 1-v-1 → overlap; carrier facing goal in Z14 → ST darts)
- [ ] **Run intelligence:** runners check offside line v1-lite (hold the line even
      though offside isn't called — keeps v1.1 offside from changing AI), curve runs
      to stay onside-shaped
- [ ] **Defensive shape:** two-banks compactness, nearest-man press (one presser at a
      time unless `Z` second-press from T22), others hold lanes; recover-runs
      goal-side when beaten
- [ ] **Receiving:** intended receivers (T20) attack the ball; others hold shape
- [ ] Stat coupling: positioning quality/reaction latency scaled by player attributes
      (a 60-overall squad is collectively dumber, feeding progression motivation)

## Acceptance criteria
- Possession sim: a sane passing option exists ≥90% of user possession time
  (instrument: log open-lane availability per second over a 4-min half)
- Fullback overlaps trigger visibly when the winger is engaged 1-v-1 wide
- Defensive block stays compact: no AI teammate chases the ball out of shape unless
  designated presser (heat-map over a test half)
- Team plays recognizable 4-3-3 vs 3-5-2 when formation changes (screenshot diff)
