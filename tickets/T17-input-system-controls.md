# T17 — Input system: advanced two-hand keyboard + gamepad

**Repo:** footy-fc-frontend · **Depends on:** T16 · **Blocks:** T18, T19

## Description
The full control map and the input framework behind it. Design goal: **both hands are
always busy** — left hand steers and modifies, right hand executes. Every mechanic in
T19–T23 hangs off this layer, so the abstraction matters: actions are *semantic events*
(`PASS_GROUND { power, direction }`), never raw keys, and every action supports
tap vs hold, charge (power), and modifier combinations.

## Keyboard map (canonical — document in-game on `F1` overlay)

### Left hand — movement & modifiers
| Key | Role |
|---|---|
| `W A S D` | Movement (8-way, diagonals combine) |
| `Left Shift` (hold) | Sprint |
| `Left Ctrl` (hold) | **Context stance:** shield ball (in possession) / jockey (defending) |
| `Q` (hold, modifier) | **Driven modifier** — with pass = driven pass; with shoot = low driven shot |
| `E` (hold, modifier) | **Finesse/precision modifier** — with shoot = finesse; with pass = precision-weighted pass |
| `Space` (hold, modifier) | **Skill-move modifier** — with WASD gestures = skill moves (T19) |
| `Z` | Call second defender contain (defense, hold) |

### Right hand — actions
| Key | Attack | Defense |
|---|---|---|
| `J` | Short/ground pass (hold = power) · header when ball aerial | Standing tackle / press |
| `K` | Shoot (hold = power; second tap = **timed finish**, T21) | Slide tackle |
| `L` | Through ball (`E`+`L` = lofted through) | Contain (hold: auto-jockey toward carrier) |
| `I` | Lob pass / cross (hold = power; double-tap = driven cross) | GK charge/rush (when defending in box) |
| `U` | Chip shot (`Q`+`U` = driven chip) | Shoulder challenge (when shoulder-to-shoulder) |
| `O` | Fake shot/pass cancel (tap during any charge) | — |
| `;` | Player switch (nearest with directional bias, T18) | same |
| `Arrow keys` | **Off-ball aim:** nudge intended pass receiver selection (semi-assist, T20) | Secondary-press directional hint |

### Global
`P` pause menu · `T` quick-tactics radial (1–4 presets while held) · `F1` controls
overlay · `F9` FPS · `F10` physics debug

## Tasks
- [ ] `game/input/` module: device-agnostic **action mapping layer** — keyboard and
      gamepad both emit the same semantic actions; map stored as data (rebindable
      later, out of scope for v1 UI)
- [ ] Charge mechanic: press starts charge, release fires with `power ∈ [0,1]`
      (HUD power bar from T14); over-charge (>1s) overshoots — full bar is not optimal
- [ ] Modifier resolution: `Q`/`E`/`Space` held states combine with action keys;
      define precedence table (e.g. `Q`+`E` = `E` wins) — no undefined combos
- [ ] Tap vs double-tap vs hold detection with tuned windows (in `tuning.ts`)
- [ ] Context resolution: same key maps to attack/defense action by team-possession
      state, with a 250ms hysteresis so possession flicker doesn't swap the map mid-press
- [ ] Fake/cancel: `O` during any pass/shot charge cancels into a feint animation
      (ball kept; used by T19/T21)
- [ ] Gamepad (Phaser Gamepad API): standard layout — LS move, RS receiver-nudge/switch,
      A/X/B/Y = pass/shoot/through/lob, RT sprint, LT context-stance, LB driven,
      RB finesse, RS-click skill modifier — same semantic layer
- [ ] Input buffering: actions pressed ≤150ms before becoming legal (e.g. shot while
      ball arrives) are buffered and fire when legal — this is what makes first-time
      finishes possible
- [ ] `F1` overlay rendering the full map, auto-generated from the mapping data

## Acceptance criteria
- Every mechanic listed in T19–T23 is reachable per this map; map documented and the
  `F1` overlay matches reality (generated, not hand-written)
- One-handed play is demonstrably insufficient: no pass/shoot variant exists without
  either a charge, a modifier, or an off-ball aim component
- Buffered first-time shot works: press `K` while a pass travels → shot triggers on
  first touch
- Keyboard and gamepad produce identical semantic event streams in the input debug log
