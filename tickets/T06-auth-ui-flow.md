# T06 — Auth UI flow

**Repo:** footy-fc-frontend · **Depends on:** T03, 🔗 BE T05 · **Blocks:** T11

## Description
Login/Register pages wired to the auth API, token persistence, protected routing.
Can start against mocked responses; closes when green against the live dev API.

## Tasks
- [ ] `store/auth.ts` (zustand): `{ token, user, status }`, actions
      `login/register/logout/hydrate`
- [ ] Token stored in memory + `localStorage`; hydrate on app boot, then validate via
      `GET /auth/me` (invalid → silent logout)
- [ ] Axios interceptors: attach `Authorization: Bearer`; any 401 response → logout +
      redirect `/login`
- [ ] Login + Register forms: client-side validation mirroring T05's zod rules,
      field-level server errors rendered inline, submit-disabled/pending states
- [ ] `<ProtectedRoute>` wrapper: unauthenticated → `/login` (preserve intended
      destination, return after login)
- [ ] Post-login routing: `GET /teams/me` → 404 `NO_TEAM` → team builder; else `/team`

## Acceptance criteria
- Full register → login → land on `/team` flow works against local API
- Refresh while logged in keeps the session; expired token → clean redirect to `/login`
- Wrong password shows the server's message inline, no crash/console errors
