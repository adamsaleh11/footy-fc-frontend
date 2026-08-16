# T11 — Team builder wizard

**Repo:** footy-fc-frontend · **Depends on:** T06, T10, 🔗 BE T09 · **Blocks:** T12

## Description
The 15-slot squad creation flow a new user lands in. One continuous wizard; submits the
whole squad atomically via `POST /teams`.

## Tasks
- [ ] Step 0: team name + formation pick
- [ ] Steps 1–15, one per player:
      - name, height slider (160–200cm), strong-foot toggle, position picker,
        kit number (client-side duplicate check), avatar customizer (skin tone,
        hair style/color) with live preview
      - **derived attribute preview**: client-side mirror of T07's derivation
        (import the same constants table — keep it in `types/derivation.ts` synced
        with BE so preview === server result) shown as a radar/bar chart that
        updates live as height/position change
- [ ] Squad validation before submit: 15 players, ≥1 GK, unique kit numbers —
      with a squad overview strip showing filled positions and warnings
- [ ] Progress persisted to `localStorage` (a 15-player flow must survive a refresh)
- [ ] Submit → `POST /teams` → on success route to `/team`; server field errors mapped
      back to the offending player step

## Acceptance criteria
- A user can build and save a full 15-man squad in one sitting; refresh mid-flow
  resumes at the same step with data intact
- Attribute preview matches the server-computed values after creation (spot-check test)
- Submitting 14 players or a GK-less squad is blocked client-side with a clear message
