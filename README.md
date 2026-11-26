<p align="center">
  <img src="docs/brand/banner.png" alt="La Redazione: propose, debate, verify, publish." width="100%">
</p>

<p align="center">
  <a href="https://github.com/rblvince/la-redazione/actions/workflows/ci.yml"><img src="https://github.com/rblvince/la-redazione/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Next.js-16-3446c4" alt="Next.js 16">
  <img src="https://img.shields.io/badge/Supabase-RLS-3446c4" alt="Supabase with row-level security">
  <img src="https://img.shields.io/badge/tests-278%20passing-1e7a4f" alt="278 tests passing">
  <img src="https://img.shields.io/badge/license-MIT-3a4166" alt="MIT license">
</p>

> **Logline.** A small editorial room where a team proposes a topic, debates it, checks its
> sources and legal risks, votes, and decides whether to publish, with the rules enforced by the
> database itself, not only by the interface. The interface is in Italian.

## On screen

| Sign in | Mobile |
| --- | --- |
| ![Sign-in screen with the eight-digit email code](docs/screenshots/login.png) | ![Mobile layout](docs/screenshots/mobile.png) |

Members take a topic from proposal to publication: discussion, votes, source tracking,
verification and legal checklists, review assignments, and an archive. Three roles:
**maintainer**, **decider** and **member**. Access is invite-only, with an eight-digit email OTP.

## Cast

| Role | Technology |
|---|---|
| Framework | Next.js 16 App Router, React 19, TypeScript |
| Data and auth | Supabase Auth, Postgres and Storage, row-level security, PL/pgSQL workflow functions |
| Tests | Vitest (unit), PGlite (database, no live Supabase needed), Playwright (end to end) |
| Delivery | GitHub Actions CI, Dependabot, Vercel |

## Behind the scenes

- **The database is the referee.** PostgreSQL functions enforce the workflow, and RLS limits
  every read and write to active members: a bug in the interface cannot skip a step.
- **Privileged work stays on the server.** Pages are server-rendered and mutations are server
  actions; the service-role key never reaches the browser.
- **Invitations that cannot leak.** Single-use, bound to one email, expire after seven days, and
  only a hash of the token is stored.
- **Database tests without a cloud.** The RLS and workflow tests run on PGlite, a Postgres in
  the test process, so CI checks the security rules on every push.
- **Safe links only.** Topic, source and post links must be HTTPS; security headers are set in
  one place.

Data model, roles, access flow and database protections: [architecture notes](docs/architecture.md).

## Shoot it yourself

Requirements: Node.js 24, pnpm 12.5.1 and the Supabase CLI. Create a Supabase project of your
own and copy `env.example` to `.env.local` with its URL and keys. Never commit `.env.local`.

```sh
pnpm install
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
node --env-file=.env.local supabase/seed/bootstrap.ts --email you@example.com --nome "Your Name"
pnpm dev
```

Set the Supabase project to send eight-digit email OTPs, with `{{ .Token }}` in the email
template ([architecture notes](docs/architecture.md)). The bootstrap command creates the first
maintainer: with invite-only access nobody can sign in before then. Run it once; it reads
`NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` from `.env.local`.

The repository has no `supabase/config.toml`, so `supabase start` is not configured: apply the
migrations to your linked project with `supabase db push`. `DEV_ORIGIN` (optional) is an extra
hostname allowed to reach the development server, without scheme or port. The included handbook
is demonstrative text.

## Dailies

```sh
pnpm exec next typegen
pnpm exec tsc --noEmit
pnpm lint
pnpm test   # 278 unit and PGlite database tests in 37 files
pnpm e2e    # Playwright; needs a configured Supabase instance and test credentials
```

### Project layout

- `src/app/`: routes, pages and server actions
- `src/components/`: interface components
- `src/lib/domain/`: pure domain rules and validation
- `src/lib/queries/`: Supabase read queries
- `src/lib/supabase/`: browser, server and admin clients
- `src/content/manuale/`: editorial handbook content
- `supabase/migrations/`: schema, RLS and workflow functions
- `supabase/seed/`: first maintainer bootstrap
- `tests/unit/`, `tests/db/`: unit and PGlite database tests
- `e2e/`: Playwright end-to-end flow

## Credits

Written and directed by **Vincent** ([@rblvince](https://github.com/rblvince)), built with
Claude Code as an AI pair programmer. Released under the [MIT License](LICENSE).
Security reports: [SECURITY.md](SECURITY.md).

<p align="center"><img src="docs/brand/logo.png" alt="rblvince clapperboard mark" width="32"></p>
