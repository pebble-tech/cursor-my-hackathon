# AGENTS.md

## Cursor Cloud specific instructions

### Services overview

This is a PNPM monorepo (pnpm 9.15.9, Node 20+) with three packages:

| Package | Path | Purpose |
|---------|------|---------|
| `@base/app` | `apps/web` | TanStack Start web app (port 3000) |
| `@base/core` | `packages/core` | Backend logic, DB schema, auth, email |
| `@base/ui` | `packages/ui` | Shared Shadcn UI components |

### Running the app

Standard commands are in the root `package.json`. Key ones:

- `pnpm -w run dev:app` -- start the web app dev server on :3000
- `pnpm -w run lint` -- oxlint
- `pnpm -w run typecheck` -- TypeScript check (`tsc --build --emitDeclarationOnly`)

Note: `pnpm lint` and `pnpm typecheck` (without `-w run`) fail because pnpm looks for the script in the current workspace package. Always use `pnpm -w run <script>` for root-level scripts.

### Database

PostgreSQL 16 is installed locally. Connection: `postgresql://ubuntu:devpassword@localhost:5432/base_db`.

- Start PostgreSQL: `sudo pg_ctlcluster 16 main start`
- Push schema: `cd packages/core && pnpm dot-env drizzle-kit push --force` (the `--force` flag bypasses the interactive confirmation prompt)
- Seed admin: `pnpm -w run db:seed`

### Authentication gotchas

- The app uses Better Auth with magic links (Resend) and optional Google OAuth. Neither works without real API keys.
- Better Auth cookies are HMAC-signed using `better-call`'s `signCookieValue`. The signature is standard base64 (44 chars, ending with `=`), then the full `token.signature` value is URL-encoded.
- To create a dev session without external services, use `@base/core`'s auth internal adapter (`ctx.adapter.create` for sessions) and then sign the token using WebCrypto HMAC-SHA256 with `BETTER_AUTH_SECRET`. See the setup agent's session creation approach for reference.

### Environment variables

All required env vars are validated by Zod in `packages/core/src/config/env.ts`. The `.env` file must be at the repo root. Key required vars: `DATABASE_URL`, `APP_BASE_URL`, `BETTER_AUTH_SECRET` (min 16 chars), `QR_SECRET_KEY` (min 32 chars), `AI_GATEWAY_API_KEY`, `RESEND_API_KEY`. Google OAuth vars are optional.

### Known issues

- The Participants admin page (`/admin/participants`) may throw a `Cannot read properties of null (reading 'useRef')` error on first hard-navigation from the welcome page. A page refresh resolves it. This is a pre-existing React hydration issue, not an environment problem.
- The `engines.node` field specifies `^20` but Node 22 works fine (produces a warning only).
