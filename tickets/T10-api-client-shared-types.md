# T10 — API client layer + shared types

**Repo:** footy-fc-frontend · **Depends on:** T03 · **Blocks:** T11, T13

## Description
One typed gateway to the backend. No component or scene ever calls axios directly.

## Tasks
- [ ] `api/client.ts`: axios instance (`VITE_API_URL`), interceptors from T06
- [ ] `types/api.ts`: the shared contract file synced from `footy-fc-api`
      (same file the BE maintains — document the sync mechanism in README;
      manual copy per contract change is acceptable for v1, but it must be one file)
- [ ] Endpoint wrappers, fully typed:
      `auth.register/login/me`, `teams.create/getMine/updateLineup/stats`,
      `players.update/history`, `matches.submit/list/get`
- [ ] Central error normalization: every wrapper throws `ApiError { code, status,
      fieldErrors? }` — UI code switches on `code`, never on raw axios errors
- [ ] Mock layer: `api/mocks.ts` with realistic fixtures for every wrapper, toggled by
      `VITE_USE_MOCKS=1` — this is what lets FE tickets start before their BE 🔗 lands

## Acceptance criteria
- `tsc` fails if a wrapper's usage drifts from the contract types
- Flipping `VITE_USE_MOCKS` runs the whole app (auth → team → play) offline
- 401/404/validation errors all surface as typed `ApiError`s
