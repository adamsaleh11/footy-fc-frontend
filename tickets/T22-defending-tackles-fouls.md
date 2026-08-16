# T22 — Defending: jockey, tackles, interceptions, fouls

**Repo:** footy-fc-frontend · **Depends on:** T21 · **Blocks:** T24

## Description
The defensive toolbox mirroring the attack's depth: positioning tools (jockey,
contain), challenge tools (standing, slide, shoulder), passive tools (interception,
block), and the foul/restart consequences.

## Mechanics (inputs from T17 defense context)
- [ ] **Jockey** (`Ctrl` hold): face-locked to carrier, strafe movement, reduced speed,
      widened tackle reach + auto-block stance vs shots/passes; sprint-jockey
      (`Ctrl`+`Shift`) faster but wider turn arc
- [ ] **Contain** (`L` hold): controlled player auto-tracks carrier at jockey pace
      (AI-assisted spacing) — you steer positioning bias only; slightly slower than
      manual jockey (skill gap preserved)
- [ ] **Second-defender press** (`Z` hold): nearest AI teammate presses the carrier
      while you cover the lane — teammate press aggression from T24
- [ ] **Standing tackle** (`J`): reach + win chance from `standingTackle` + `defending`;
      timed vs the carrier's touch cycle (T19): tackling right after a heavy touch =
      high win, mid-close-control = likely foul/bounce-off
- [ ] **Shoulder challenge** (`U`, shoulder-to-shoulder at speed): `strength` vs
      `strength`+`balance` contest; winner keeps/takes ball, no foul unless from behind
- [ ] **Slide tackle** (`K`): long reach, commits 900ms recovery; from the side/front =
      clean window; through the player = foul + card logic
- [ ] **Interceptions:** passive radius from `interceptions` + `positioning`; lane
      reactions (anticipation delay inverse to stat) — high-stat CDMs eat lazy passes
- [ ] **Shot/cross blocks:** jockeying defenders auto-stretch into ball path within
      reach window; blocked-ball deflection physics via T15

## Fouls & consequences
- [ ] Foul detection: contact before ball on tackles, from-behind slides, shoulder from
      behind; severity → free kick + advantage check (2s window: attack keeps
      meaningful possession → play on, retro card at next stoppage)
- [ ] Cards: reckless slide = yellow; last-man denial or studs-level (slide through
      back) = red (player off, no replacement, team plays with 10)
- [ ] Box foul → penalty (simple penalty kick: aim + power + GK dive from T23)
- [ ] Free kicks v1: quick-restart pass or lofted ball into box (no aiming UI — that's
      the deferred v1.1 set-piece ticket)

## Acceptance criteria
- Foul → free kick at the correct spot; box foul → penalty; advantage demonstrably
  plays on when the attack retains the ball
- Standing-tackle timing vs touch cycle is real: scripted test wins ≥70% vs sprint-heavy
  touches, ≤25% vs close control (tuning targets)
- Slide from behind always fouls; card severity rules fire correctly in scripted cases
- 88-defending CB jockey visibly contains a 75-dribbler; reversed stats, the winger gets by
