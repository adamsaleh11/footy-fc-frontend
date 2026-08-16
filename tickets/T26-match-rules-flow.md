# T26 — Match rules & flow

**Repo:** footy-fc-frontend · **Depends on:** T25 · **Blocks:** T27

## Description
A complete match runs start to finish with no dead states: restarts, halves, subs,
and the match state machine tying it together.

## Tasks
- [ ] **Match state machine:** `kickoff → openPlay → (restart states) → halftime →
      openPlay → fulltime` — every transition logged; no state without an exit
- [ ] **Clock:** 2 × 4-minute halves (real time) displayed as 0–45/45–90 scaled;
      stoppage time from restart-time accumulated (capped 30s real)
- [ ] **Restarts:**
      - throw-in: nearest player, aim direction + short/long (charge)
      - corner: lofted/driven cross into box (T20 cross machinery), short option
      - goal kick: GK distribution (T23)
      - kickoff after goals; free kicks + penalties from T22
      - ball-out detection incl. z-axis (a lofted ball over the line in the air counts)
- [ ] **Substitutions:** pause menu (`P`) → subs screen: 4 bench players, max 3 subs,
      only at stoppages (queued if requested mid-play); stamina display drives the
      decision; subbed player's stat sheet freezes (T27)
- [ ] **HT/FT screens:** score, shots, possession %, pass accuracy; continue button
- [ ] **Quit/abandon:** quitting mid-match = no result submitted (explicit confirm);
      match end emits `MATCH_END { statSheets, score }` on the T13 bridge
- [ ] Offside: **deferred to v1.1** — leave the hook point in the state machine
      (flag re-noted in backlog)

## Acceptance criteria
- 10 consecutive full AI-vs-AI matches (spectator mode) complete with zero dead states
  (soak test — the state log shows no state lasting > 20s outside openPlay)
- Every out-of-bounds produces the correct restart at the correct spot
- Subs: 4th sub attempt blocked; queued sub executes at next stoppage; frozen sheet
  verified
- FT reliably emits `MATCH_END` with complete data for all 11–15 participants
