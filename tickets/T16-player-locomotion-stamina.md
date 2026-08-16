# T16 — Player locomotion + stamina model

**Repo:** footy-fc-frontend · **Depends on:** T15 · **Blocks:** T17

## Description
Momentum-based movement where attributes are legible: acceleration, top speed, turn
rate, and stamina drain, all stat-driven.

## Tasks
- [ ] Locomotion params per player derived from attributes (formulas in `tuning.ts`):
      - top speed ← `pace` (+ small height bonus at full stride)
      - accel ← `acceleration` (− height penalty)
      - turn rate ← `agility` + `balance` (− height, − current speed: fast = wide turns)
- [ ] Momentum: velocity blends toward input direction via turn rate — **no instant
      180s**; direction reversals require decelerating through low speed
- [ ] Gait states: idle → jog → run → sprint (sprint gated by input from T17);
      animation speed tied to velocity
- [ ] **Stamina:** 0–100 per player; drains on sprint (rate ← `stamina` attribute),
      slow-recovers below jog; effects when low: −accel, −top speed, −turn rate
      (late-match legs), feeds T35 sub decisions
- [ ] Body orientation separate from velocity (strafe/shield stance for T19/T22):
      facing lerps to ball/target when in possession or jockeying
- [ ] All 22 players run this model (AI feeds it target vectors; user feeds it input)

## Acceptance criteria
- A 95-pace winger vs 60-pace CB: obviously different in a straight sprint AND in a
  tight turn (test scene with both side by side)
- Sprinting 45s drains visible stamina; drained player measurably slower (assert in
  a headless sim test)
- No player can flip direction at speed without a deceleration arc
