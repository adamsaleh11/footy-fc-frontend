# T03 — Frontend scaffold (Vite + React + TS + Phaser)

**Repo:** footy-fc-frontend · **Depends on:** — · **Blocks:** T06, T10

## Description
Project skeleton: Vite React-TS app with Phaser 3, routing shell, state store, styling.

## Tasks
- [ ] `npm create vite@latest` (React + TS); install `phaser`, `zustand`, `axios`,
      `react-router-dom`, `tailwindcss`
- [ ] Dev deps: ESLint + Prettier (match backend config style), `vitest` +
      `@testing-library/react`
- [ ] Folder structure:
      ```
      src/
        game/        # ALL Phaser code — never imports React
          scenes/  entities/  systems/  input/  ai/  config/
        components/  # shared React components
        pages/       # route-level components
        store/       # zustand stores (auth, team, match-result)
        api/         # axios instance + endpoint wrappers (T10)
        types/       # shared API contract types (synced from backend)
        bridge/      # React ⇄ Phaser event emitter (T13)
      ```
- [ ] Routes: `/login`, `/register`, `/team` (default authed landing), `/play`,
      `/players/:id` — placeholder pages
- [ ] `VITE_API_URL` env var + `.env.example`
- [ ] Path alias `@/* → src/*` in vite + tsconfig

## Acceptance criteria
- Dev server runs; all routes render placeholders
- `npm run build` passes with Phaser bundled (no SSR/window issues)
- Lint + one smoke test green

## Architecture rule (enforced from day one)
`src/game/` is framework-pure: Phaser code never imports React/zustand/axios directly —
it talks to the app only through `bridge/`. This keeps the engine testable and makes the
v1.1 renderer swap possible.
