# T13 — Phaser-in-React shell + scene flow

**Repo:** footy-fc-frontend · **Depends on:** T10 · **Blocks:** T14

## Description
Mount/destroy Phaser cleanly inside React and establish the scene flow plus the
React⇄Phaser bridge every later gameplay ticket relies on.

## Tasks
- [ ] `GameCanvas` component: creates the Phaser.Game on mount, full destroy on unmount
      (verify: no lingering RAF loops, WebGL contexts, or listeners after 20
      mount/unmount cycles)
- [ ] Scene flow: `BootScene` (asset load + loading bar) → `MatchScene` → `ResultScene`
- [ ] `bridge/gameBus.ts`: typed event emitter, the ONLY channel between worlds:
      - React → Phaser: `MATCH_START { userTeam, difficulty }` (team data from store)
      - Phaser → React: `MATCH_TICK { clock, score }`, `MATCH_END { statSheets, score }`,
        `MATCH_QUIT`
- [ ] `/play` page: reads lineup + difficulty from team store, renders `GameCanvas`,
      emits `MATCH_START`; on `MATCH_END` routes to the (placeholder) summary page with
      the payload in the match-result store
- [ ] Fixed-timestep game config: physics at 60Hz decoupled from render; scale mode
      `FIT` with a 16:9 base resolution (1280×720)
- [ ] `game/config/tuning.ts`: single file where ALL gameplay constants live from now
      on (every later ticket adds here; T35 tunes here)

## Acceptance criteria
- Navigating to `/play` boots Phaser with the user's real squad data available in-scene
  (log proof); navigating away fully tears it down (memory profile stable)
- A stub button in MatchScene fires `MATCH_END` and lands on the result route with data
