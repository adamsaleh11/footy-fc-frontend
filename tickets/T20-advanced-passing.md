# T20 — Advanced passing system

**Repo:** footy-fc-frontend · **Depends on:** T19 · **Blocks:** T21

## Description
The full FC-grade pass toolbox: five pass families, power-charged, semi-assisted
targeting with manual nudge, and an error model driven by stats, pressure, body shape,
and foot.

## Pass types (inputs from T17)
| Input | Pass | Behavior |
|---|---|---|
| `J` | Ground pass | Power from hold; to feet |
| `Q`+`J` | Driven ground pass | Flat, fast, harder first touch for receiver |
| `L` | Through ball | Weighted into runner's path (lead computed from runner vector) |
| `E`+`L` | Lofted through | Over the back line, z-arc from T15 |
| `I` | Lob/cross | High arc; in final third = cross toward box targets |
| `I` double-tap | Driven cross | Flat fast cross, near-post biased |
| `E`+`J` | Precision pass | Slower wind-up, tighter error cone (vision-scaled) |
| held direction + release | Curve | Lateral input during charge adds curl (`curve` stat caps it) |
| `J` after pass, no target press | One-two | Passer makes a return run (pass-and-go) |

## Targeting (semi-assist)
- [ ] Intended receiver = cone search along input direction, scored by openness
      (defender proximity to passing lane), distance, and run direction
- [ ] **Arrow-key nudge** (right hand) cycles/biases candidate receiver pre-release —
      HUD shows a subtle marker under the current intended receiver
- [ ] Through balls target *space*: project runner position at ball-arrival time
      (iterative solve, capped lead by `vision`)

## Error model (single function in `tuning.ts`, reused by AI in T24/T25)
`error = base(passType) × f(power) × pressure × bodyShape × footPenalty × fatigue`
- pressure: nearest-opponent distance + closing speed
- bodyShape: angle between facing and pass direction (>90° = heavy penalty —
  no perfect no-look reverse passes from bad shapes)
- footPenalty: pass on weak-foot side scaled by `weakFootRating` (1–5)
- stat scaling: `shortPassing`/`longPassing` per family, `vision` for throughs/lofted
- error applies as angular deviation + power deviation (under/overhit)

## Tasks
- [ ] Implement all pass families over T15 ball flight (ground roll, driven flat,
      z-arcs, curl)
- [ ] Receiver reaction: intended receiver breaks toward the ball (AI hook for T24)
- [ ] First-time passes: input buffering from T17 — pass released on first touch with
      an extra error multiplier (harder, stat-gated)
- [ ] Pass-and-go run trigger

## Acceptance criteria
- Scripted 200-pass sim: 85-passing player under no pressure completes ≥90% of 20-unit
  ground passes; 55-passing under heavy pressure ≤55% (targets in `tuning.ts`)
- Through ball leads a sprinting winger into stride without breaking their run (visual + sim)
- Weak-foot lofted cross visibly worse (shorter, more deviation) for a 2★ weak foot
- Receiver nudge lets you force the "wrong" but intended target reliably
