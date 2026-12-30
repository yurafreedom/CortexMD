# CortexMD

An educational tool that shows how psychiatric medications act on receptors and brain regions, with a 3D brain view, an evidence layer and a chat assistant. It is a research instrument, not medical advice and not clinical decision support.

Built by one person with coding agents. I write the specifications and acceptance criteria and review the result; the agents write the code and the tests.

## Stack

- Next.js 16 (App Router), React 19, TypeScript in strict mode
- Supabase: Auth and PostgreSQL with row level security
- Anthropic SDK for the chat
- three.js for the brain view
- next-intl: English, Russian, Ukrainian
- Vitest and Playwright

## Access rules

Row level security is enabled on all 13 tables in `supabase/migrations`.

| Data | Signed-in user | Anonymous |
| --- | --- | --- |
| Profile, schemes, history, presets, lab, genetic and symptom data | Own rows only | No access |
| OAuth tokens in `integrations` | Can read and delete own rows; only the server writes | No access |
| `ai_audit_log` | Can read own rows; only the server writes | No access |
| `admin_tasks`, `admin_task_categories` | No access | No access |

Server code that needs to bypass these rules uses the service role client in `src/lib/supabase-server.ts`.

## Run it locally

Requires Node 22 and a Supabase project.

```sh
npm ci
npm run dev
```

Apply the files in `supabase/migrations` in order, then set these variables in `.env.local`:

```sh
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
SUPABASE_SERVICE_ROLE_KEY=
ANTHROPIC_API_KEY=
ADMIN_PASSWORD=
ADMIN_SESSION_SECRET=
# Optional, for the Whoop integration
WHOOP_CLIENT_ID=
WHOOP_CLIENT_SECRET=
```

## Checks

```sh
npm run check      # types, tests, locale files, 3D model budget
npm run test:e2e   # production build and Chromium flows
```

CI runs the type check, tests with coverage, locale validation, the 3D model budget, a reproducible bundle check and the Chromium flows. The tests describe current behaviour; they do not prove that the pharmacology is correct.

Clone with full history: one architecture test compares the code with earlier commits and fails on a shallow clone.

## Where to look

- `src/app/api`: API routes, including ChEMBL, PubMed and openFDA
- `src/domains/pharmacology`: the new domain module, isolated from the framework by architecture tests
- `docs/architecture`, `docs/testing`: design notes and the test strategy
