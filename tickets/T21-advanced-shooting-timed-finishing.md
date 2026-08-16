# T21 — Advanced shooting + timed finishing

**Repo:** footy-fc-frontend · **Depends on:** T20 · **Blocks:** T22, T23

## Description
The full finishing toolbox with a skill-expression layer: power + placement + shot
type + **timed finishing** (second tap in a green window), against a stat/foot/balance
error model. Same shot input must produce measurably tighter grouping for a better
finisher.

## Shot types (inputs from T17)
| Input | Shot | Behavior |
|---|---|---|
| `K` | Standard | Power from hold; placement from held direction at release |
| `Q`+`K` | Low driven | Flat, fast, small error cone, less power ceiling |
| `E`+`K` | Finesse | Curl (T15 spin) toward far corner, `curve`+`finishing` scaled, lower power |
| `K` full charge | Power shot | Rises (z from power), huge power, wide error cone, longer wind-up (interruptible by tackles) |
| `U` | Chip | Over the GK; error scaled by GK off-line distance reading |
| `Q`+`U` | Driven chip | Lower, faster chip |
| aerial ball + `K` | Volley/half-volley | High difficulty multiplier, `balance`-scaled |
| aerial ball + `J` | Header | Placement header; power header with charge; `heading`+`jumping` |
| `O` during charge | Fake shot | Cancels into cut (T19 feint) |

## Timed finishing
- [ ] Second `K` tap during the strike wind-up: timing vs the contact frame —
      - perfect (±60ms window, shrinks with `finishing`): −40% error, +5% power
      - early/late (outer window): +30% error
      - no second tap: neutral (baseline error)
- [ ] HUD: thin timing bar under power bar, only after first shot input (learnable,
      not intrusive); green flash on perfect

## Error model
`error = base(shotType) × f(power) × angleToGoal × balance × footPenalty × pressure × fatigue × timingMod`
- placement error = angular deviation applied to aim point inside goal frame
- `longShots` scales error growth with distance beyond ~20 units
- ball rises with power (blasted shots climb — full-power close-range can fly over)

## Tasks
- [ ] Implement all shot types over T15 flight (incl. z + curl interplay for finesse)
- [ ] First-time shots via T17 buffering (bonus difficulty multiplier, `balance`-scaled)
- [ ] Shot interruption: wind-up canceled by a tackle connecting first (fair damage
      window; feeds T22)
- [ ] xG-style debug logger: every shot logs distance/angle/type/pressure/timing →
      console table (T35 balancing feeds on this)

## Acceptance criteria
- Grouping harness: 100 identical scripted shots — 85-finishing groups measurably
  tighter than 60-finishing (assert variance ratio in test)
- Perfect-timed finesse from the box edge curls inside the far post reliably for a
  high-`curve` player; same input with 2★ weak foot on the weak side misses visibly more
- Power shot from 6 yards at full charge sails over ≥30% of the time (risk is real)
- Every shot type produces a distinct, recognizable trajectory in the comparison GIF
