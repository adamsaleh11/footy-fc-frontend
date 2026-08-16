# T18 — Player switching

**Repo:** footy-fc-frontend · **Depends on:** T17 · **Blocks:** T19 (shares carrier logic)

## Description
Fast, intention-respecting player switching — the difference between a game that feels
responsive and one that fights you.

## Tasks
- [ ] Auto-switch on defense: when the ball changes possession, control moves to the
      best interceptor (distance + facing + ball trajectory), never mid-animation of
      a committed tackle/slide
- [ ] Manual switch (`;` / RS): candidate scoring = distance to ball × directional bias
      (arrow-key/RS direction held at press biases selection cone 60°) — FIFA-style
      "switch intent"
- [ ] Cooldown 200ms between switches (no rapid cycling chaos); switch history avoids
      ping-ponging between the same two players
- [ ] **GK exclusion rule:** GK is never auto-selected and manual switch only selects
      GK when the ball is inside own penalty box or via a deliberate long-hold switch
- [ ] Switch indicator polish: chevron + name flashes on switch; brief 120ms input
      grace where movement input doesn't jerk the new player (direction carry-over)
- [ ] Off-ball switch while attacking (arrow keys during a cross/corner): pre-select
      the receiver you'll control when the ball arrives

## Acceptance criteria
- Switching never picks the GK unintentionally (automated test over 500 random states)
- Directional switch picks the player in the indicated cone ≥95% of scripted scenarios
- No control dead-time > 1 frame on switch; no double-input jitter
