# MERGE.md — operant

**Branch:** `chore/improve-today` (based on `main`)
**Scope:** Fix the red CI run caused by the Drizzle schema check requiring `DATABASE_URL`.

## Problem

The latest `main` CI run (2026-12-14, run 49257563259) failed in the final step:

```
Run pnpm exec drizzle-kit check
DATABASE_URL is required to run drizzle commands
```

`drizzle.config.ts` intentionally refuses to run without `DATABASE_URL`, but the workflow never supplied one. The earlier steps (install, `pnpm check`, `pnpm test`, `pnpm build`) were green; the job was red only because of this missing environment variable.

## Change

`.github/workflows/ci.yml`: give the Drizzle step a dummy MySQL URL. `drizzle-kit check` is offline for this config — it validates the migration journal and schema, it does not connect to the database. The comment in the workflow records why the URL is dummy.

No application code, schema, or migration files changed.

## Verification (all green on this branch)

```
pnpm install --frozen-lockfile   # ok
pnpm check                       # tsc --noEmit passes
pnpm test                        # vitest passes
pnpm build                       # vite build + esbuild server bundle passes
DATABASE_URL=... pnpm exec drizzle-kit check
                                 # Everything's fine 🐶🔥
```

## Risk

Low. The workflow change only adds an environment variable to one offline step. The dummy URL is not used by the app or by any test.

## Follow-up

- The OAuth integration test logs `MANUS_OAUTH_API_URL is not configured` but still passes. If that test is meant to exercise a real OAuth endpoint, it should be opt-in (e.g. skipped without the secret) rather than silently degraded.
- Add a LICENSE file; the project currently has none. This needs the owner's chosen license, so it is deliberately not guessed.