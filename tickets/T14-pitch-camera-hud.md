# T14 — Pitch, camera, HUD

**Repo:** footy-fc-frontend · **Depends on:** T13 · **Blocks:** T15

## Description
Render the world: pitch, camera behavior, and the in-match HUD.

## Tasks
- [ ] Top-down pitch: turf, touchlines, halfway line + circle, penalty boxes,
      6-yard boxes, penalty spots, corner arcs, goals. Pitch size ~105×68 world units,
      one world unit = 10px baseline
- [ ] Camera: follows the ball with **velocity lookahead** (leads in ball-travel
      direction) + lerp smoothing; hard-clamped to pitch bounds + margin; subtle zoom
      out when the ball travels fast (long balls readable)
- [ ] HUD (Phaser UI layer, fixed to camera): scoreline, match clock, half indicator,
      active-player marker (chevron over controlled player + name tag), stamina bar for
      controlled player, mini power bar anchor (used by T20/T21)
- [ ] 22 placeholder player sprites (two kit tints + GK tints) moving on dummy paths,
      ball sprite with shadow (shadow offset = ball height, groundwork for T15)
- [ ] Perf budget instrumentation: on-screen FPS toggle (`F9`)

## Acceptance criteria
- Steady 60fps with 22 moving sprites + HUD on a mid-range laptop
- Camera never shows out-of-world space; fast ball movement stays in frame
- All pitch markings proportionally correct vs a real pitch diagram
