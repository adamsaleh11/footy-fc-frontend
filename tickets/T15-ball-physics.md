# T15 — Ball physics (spin, height, first touch)

**Repo:** footy-fc-frontend · **Depends on:** T14 · **Blocks:** T16

## Description
The ball model everything else feels through. Matter.js body for ground plane +
a custom z-axis (height) simulation, spin/curl, and the first-touch error hook.

## Tasks
- [ ] Matter body: circle, tuned `frictionAir` (turf roll-out feel), restitution for
      wall-less pitch (no bounces off air), mass so tackles/deflections feel weighty
- [ ] **Z-axis sim** (custom, outside Matter): `z`, `vz`, gravity, bounce with
      dampening + spin-affected bounce direction; ball shadow renders at ground
      position, sprite offset+scaled by `z` (readable lob height)
- [ ] **Spin/curl:** lateral Magnus-style force ⊥ to velocity, decaying over flight;
      set by strike type (T20 curve pass, T21 finesse); sidespin also skews bounce
- [ ] Ball states: `loose`, `possessed(playerId)`, `inFlight(kind)` — possession glue
      keeps the ball at the carrier's feet offset by facing (T19 replaces this with the
      real dribble-touch model)
- [ ] **First-touch hook:** when a moving ball enters a receiver's control radius,
      compute touch error from receiver `ballControl`, ball speed, and height
      (higher/faster = harder): error displaces the ball 0–2.5 units from perfect
      trap. Exposed as `receiveBall(player, ball)` for T19 to extend
- [ ] Debug overlay (`F10`): velocity vector, spin vector, z value, state

## Acceptance criteria
- Ground pass, driven pass, lofted ball, and curled ball visibly behave differently
  (record a comparison GIF in the PR)
- 85-ballControl player kills a driven pass dead; 55 lets it bounce meters away
  (tuning targets in `tuning.ts`)
- Lofted ball's shadow/sprite separation reads clearly at all camera positions
