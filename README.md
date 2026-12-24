# Callback

Mock interviews for one specific job. Paste in a job advert, talk to an AI interviewer that
asks follow-up questions about that role, then get written, scored feedback on how you did.

[![CI](https://github.com/JordanGrieve/callback/actions/workflows/ci.yml/badge.svg)](https://github.com/JordanGrieve/callback/actions/workflows/ci.yml)

**Live:** <https://jobinterview-prep.com>

![The Callback landing page: "Practise the interview before it counts", with a Start practising free button and three steps](docs/images/landing.jpg)

## About

Practising with a list of generic questions doesn't tell you how you'd come across in the
interview you actually have next week. Callback does three things, each tied to one job
description:

- **Practice interviewing.** A live voice conversation, then written feedback scored across
  seven categories.
- **Technical questions.** Generated at the difficulty you choose, with an AI review of the
  answer you type. Your answers, the feedback and the ratings are saved to your account.
- **Resume review.** Upload a PDF, `.txt` or `.md` file and have it assessed against that
  role. The file goes to Google Gemini for the review and is never stored. Its name and the
  written feedback are.

I started it by following Web Dev Simplified's
[AI-powered job prep tutorial](https://github.com/WebDevSimplified/ai-powered-job-prep), then
kept building. The saved practice history, the 20-minute limit on interviews, the privacy
policy, the automated tests and the CI are my additions.

## Tech stack

| Part | Built with |
| --- | --- |
| App | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS |
| Voice interview | [Hume EVI](https://platform.hume.ai) |
| Written feedback | Google Gemini, through the Vercel AI SDK |
| Sign-in and billing | Clerk |
| Data | Postgres, through Drizzle ORM |
| Protection | Arcjet: shield, bot detection and rate limiting |

## Prerequisites

- **Node 20.19+, or 22.12+** (see `.nvmrc` — `nvm use` picks it up)
- **Docker Desktop**, for the local Postgres container
- Accounts on four external services: **Clerk**, **Hume AI**, **Google AI
  Studio**, **Arcjet**. All four have free tiers.

## Local setup

The order matters. `docker compose` interpolates the `DB_*` group out of `.env`,
so the file has to exist before the container starts.

```bash
git clone https://github.com/JordanGrieve/callback.git
cd callback
npm install
cp .env.example .env      # then fill it in — see below
docker compose up -d --wait
npm run db:migrate
npm run dev
```

> **Copy to `.env`, not `.env.local`.** Docker Compose only ever reads `.env`.
> Following the usual Next.js convention gives you a working app sitting next to
> a Postgres container configured with empty strings.

`.env.example` documents all 15 required variables and where to obtain each one.
They are validated by Zod at module load in `app/data/env/{server,client}.ts`,
and those modules are imported by `proxy.ts`, `app/drizzle/db.ts` and
`drizzle.config.ts` — so a **partially** filled `.env` fails fast at middleware
import rather than at the point of use. That is deliberate. The exception is the four
`NEXT_PUBLIC_*` values, which are checked when a page that uses them loads.

Two values need explaining beyond the comments in `.env.example`; see
[Clerk Billing](#clerk-billing) and [Hume EVI](#hume-evi-configuration) below.

### Database commands

| Command | Use |
| --- | --- |
| `npm run db:migrate` | **Setup and deploy.** Applies committed migrations. |
| `npm run db:generate` | After changing `app/drizzle/schema/*` — emits a new migration. |
| `npm run db:push` | Local prototyping only. Diffs against a live database and **will drop columns and enum values** to converge. Leaves no history. |
| `npm run db:studio` | Drizzle Studio. |
| `npm run db:seed -- user_2abc...` | Local fixtures for your Clerk user (see `app/drizzle/seed.ts`). |

### Verification

```bash
npm run lint        # eslint, zero warnings tolerated
npm run typecheck   # tsc --noEmit
npm test            # vitest
npm run build
```

CI (`.github/workflows/ci.yml`) runs exactly these four on every PR.

## Project layout

| Path | What lives there |
| --- | --- |
| `app/app/` | The authenticated application. The doubled segment is intentional: the route prefix is literally `/app`. |
| `app/features/<domain>/` | Domain slices — `actions.ts` (server actions), `db.ts` (writes + cache invalidation), `dbCache.ts` (tag helpers), `permissions.ts` (entitlement gates), `schema.ts` (Zod). |
| `app/services/<vendor>/` | Third-party integration: `clerk/`, `hume/`, `ai/`. |
| `app/drizzle/` | Schema, migrations, pooled client, seed script. |
| `app/data/env/` | Zod-validated environment, split server/client. |
| `components/` | Shared UI. `components/ui/` is shadcn-generated. |
| `lib/` | Cross-cutting helpers — cache tags, logger, error toasts, formatters. |
| `proxy.ts` | **Next 16's renamed middleware.** Not a stray file. |

### `proxy.ts`

This is where sign-in is enforced. Ownership and plan checks are in the server
actions. It:

- declares the public routes (`/`, `/privacy`, `/sign-in`, `/sign-up`,
  `/api/webhooks/*` and the metadata routes: `/robots.txt`, `/sitemap.xml`,
  `/opengraph-image`) and calls `auth.protect()` on everything else;
- runs Arcjet shield, bot detection and a 50/min sliding window — **except** on
  the metadata routes and on `/api/webhooks/*`, which must bypass it (Svix is
  not an allowed bot category, and a 403 there silently drops every Clerk user
  event forever);
- answers known scanner paths with a 404 if one ever reaches it (the matcher
  already skips them);
- returns 429 with `Retry-After` for rate-limit denials and 403 for other Arcjet
  denials, and logs `decision.reason` either way.

The matcher at the bottom of the file skips `/`, `/privacy`, the metadata
routes, known scanner paths and static files, so the proxy doesn't run for those
at all.

### The interview flow

1. `createInterview` — authenticates, checks the plan, verifies job-info
   ownership, passes a per-user Arcjet sliding window (10 starts a minute —
   burst protection, not a quota; the quota is step 3), inserts a row with
   `humeChatId: null`.
2. `_StartCall.tsx` opens the Hume voice session with the job info passed as
   session variables.
3. Hume returns a chat id; the client writes it back via `updateInterview`.
   **This is where plan quota is actually consumed** — the limit counts
   interviews with a non-null `humeChatId` — so the plan is re-checked here, and
   the field is write-once.
4. On disconnect the final duration is written, then the client navigates to the
   interview page.
5. `generateInterviewFeedback` fetches the transcript from Hume and sends it to
   Gemini. It is idempotent, separately rate-limited, and refuses to persist
   truncated output.

## Clerk Billing

Entitlements are **not** in this repo. `app/services/clerk/lib/hasPermission.ts`
resolves Clerk Billing *features* by slug via `auth().has({ feature })`, and the
plans that carry them are configured in the Clerk dashboard.

| Feature slug | Gates | Enforced in |
| --- | --- | --- |
| `unlimited_interviews` | Unlimited mock interviews | `features/interviews/permissions.ts` |
| `1_interview` | A single interview (free tier) | `features/interviews/permissions.ts` |
| `5_questions` | Five practice questions | `features/questions/permissions.ts` |
| `unlimited_questions` | Unlimited practice questions | `features/questions/permissions.ts` |
| `unlimited_resume_analysis` | Resume analysis | `features/resume/permissions.ts` |

Every slug is now enforced server-side, in the action as well as the page — the
page check is a redirect or a disabled button for the user's benefit; the action check is what stops
a direct POST.

Two things to know:

- **`1_interview` counts interviews with a non-null `humeChatId`**, not rows in
  the table. An interview that was created but never connected does not count.
- **With no Billing plans configured, every `has()` returns false.** That means
  `canCreateInterview()` is always false and interview creation is denied for
  everyone — while the app otherwise looks completely healthy, with no error
  anywhere pointing at the cause. If nobody can start an interview on a fresh
  Clerk instance, check this first.

## Hume EVI configuration

`NEXT_PUBLIC_HUME_CONFIG_ID` points at a config you build by hand in the Hume
dashboard (EVI → Configs). Copy the config id from there, and the API/secret key
pair from the API keys page.

**The config's prompt must declare these four template variables:**

```
userName    title    description    experienceLevel
```

`app/app/job-infos/[jobinfoid]/interviews/new/_StartCall.tsx` is the source of
truth — it sends exactly those four as session variables when opening the
session. **Hume silently drops session variables it does not recognise**, so a
config whose prompt does not reference them produces an interviewer that ignores
the job context entirely, with no error in the app, in the browser console, or
in the Hume logs. If your AI interviewer is asking generic questions, this is
almost certainly why.

**The variables travel in the WebSocket URL, and Hume caps that URL.** The
React SDK serialises whatever you pass to `connect()` as query parameters, and
api.hume.ai refuses the handshake (an `error` event, then a 1006 close, nothing
logged) once the URL passes roughly 6.5 KB. A detailed job advert encodes to
well over that — newlines are `%0A`, bullets and curly quotes nine characters
each — so long descriptions could never start an interview while short ones
worked. `app/features/interviews/connectVariables.ts` bounds what goes in the
URL; when it had to cut, `_StartCall` sends the full set as a
`session_settings` message once the call is connected, which has no such limit.

## Deployment notes

- **Preview deployments are disabled on purpose.** `vercel.json` sets an
  `ignoreCommand` that builds only when `VERCEL_ENV=production`; every other
  environment exits 0, which tells Vercel to skip the build.

  The Preview environment has never had the six secrets the app validates at
  module load (`ARCJET_KEY`, `CLERK_SECRET_KEY`,
  `CLERK_WEBHOOK_SIGNING_SECRET`, `HUME_API_KEY`, `HUME_SECRET_KEY`,
  `GEMINI_API_KEY`), so every preview build has failed in
  `app/data/env/server.ts` — a red check on every PR that says nothing about
  the code. Production has always been healthy.

  Copying the production values across would be the obvious fix and the wrong
  one: preview URLs are publicly reachable, so it would hand every PR preview
  the production `DATABASE_URL` and production Clerk keys — and a Clerk
  production instance is domain-bound, so it would not work on a
  `*.vercel.app` host anyway.

  Nothing is lost. `verify` in CI runs typecheck, lint, the unit tests and a
  full production build on every PR, which is what was actually gating merges.
  To re-enable previews, create a Clerk **development** instance and a
  separate branch database, add their values to the Preview environment, then
  delete `vercel.json`.

- The CSP in `next.config.ts` ships as **report-only**. Load `/app/upgrade` and a
  live interview page, confirm zero violations, then rename the header to
  `Content-Security-Policy`.
- The `migrate` job in `.github/workflows/ci.yml` applies migrations on push to
  `main`, but nothing makes Vercel wait for it, so a new build can go live before
  its migration has run. If new code needs a new
  column, release the migration first and the code that uses it after. The job needs a single
  `DATABASE_URL` repository secret (Settings → Secrets and variables →
  Actions). Without it the job logs a notice and exits cleanly rather than
  failing. Use the connection string your provider gives you verbatim — the
  `sslmode` and `channel_binding` parameters matter.

## License

There's no licence file, so the code isn't licensed for reuse.
