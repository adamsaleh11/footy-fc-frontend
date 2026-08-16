# T19 — Advanced dribbling + skill moves

**Repo:** footy-fc-frontend · **Depends on:** T17, T18 · **Blocks:** T20

## Description
FC-grade ball carrying: the ball is a separate object the carrier *touches*, not a
sprite glued to feet. Touch spacing, close control, shielding, agile dribbling, and a
tiered skill-move set — all scaled by `dribbling`/`agility`/`ballControl`.

## Mechanics
- [ ] **Touch-based carry:** replace T15's possession glue. The carrier knocks the ball
      forward each stride; touch length scales with speed and (inversely) `dribbling`:
      - walk/jog: ball near-feet, tight turns possible
      - sprint: ball pushed 1.5–4 units ahead (95-dribbling ≈ 1.5, 60 ≈ 4) —
        sprint dribbling is *risky* for low-rated players, defenders can nick the gap
- [ ] **Close control mode** (no sprint + `Ctrl` released): slow, small touches,
      max turn rate, ball glued within 0.8 units — the tight-space mode
- [ ] **Agile/strafe dribble** (`Ctrl` hold in possession while moving): face a locked
      target (goal or nearest threat), strafe with the ball — lateral shuffles to open
      shooting/passing angles; speed capped, `agility`-scaled
- [ ] **Shielding** (`Ctrl` hold, standing/slow): body between ball and nearest
      defender; contest resolved by `strength` + `balance` vs defender's (T22 hooks in)
- [ ] **First-touch directional control:** direction held at the moment of receiving
      pushes the trap into that direction (knock-on into space); quality from
      `ballControl` + ball speed (extends T15's `receiveBall`)
- [ ] **Speed-burst exit:** releasing sprint then re-pressing within 300ms after a
      touch gives a small acceleration burst (`acceleration`-scaled) — the "knock and
      go" beat move

## Skill moves (`Space` + WASD gestures)
Tier gate = `dribbling` attribute (shown on player card):
| Tier | Requires | Moves |
|---|---|---|
| 1 | any | Body feint (`Space`+tap A/D), drag back (`Space`+tap S) |
| 2 | 65+ | Stepover (`Space`+A→D or D→A roll), ball roll (`Space`+hold A/D) |
| 3 | 75+ | Roulette (`Space`+quarter-circle WASD), heel-to-heel (`Space`+W,S quick) |
| 4 | 85+ | Elastico (`Space`+D,A quick / A,D quick), rainbow (`Space`+S,W quick) |

- [ ] Gesture recognizer over WASD sequences within a 250ms window
- [ ] Each move: animation lockout, exit-velocity vector, failure chance below a
      soft stat threshold (failed move = heavy touch, ball pops loose)
- [ ] Fake shot / fake pass (`O` during charge) integrated as feints with exit cut

## Acceptance criteria
- Side-by-side test scene: 90-dribbling CAM vs 55-dribbling CB — touch spacing, turn
  tightness, and skill-tier availability obviously different
- A defender CAN dispossess a sprinting low-dribbler by attacking the long touch;
  CANNOT easily reach the ball in close-control mode
- All 8 skill moves executable reliably from the gesture recognizer (input-script test,
  ≥95% recognition), tier-gating enforced
- Failed tier-4 attempt by a 60-dribbler visibly loses the ball
