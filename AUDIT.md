# AUDIT — operant

- **Purpose:** Operant — Autonomous Operational Intelligence Engine, Bi-Temporal Reality Consensus Kernel, and Governed Execution Mesh
- **Language:** TypeScript
- **Last upstream push:** 2026-12-14
- **Size:** 0.5 MB
- **Stars / fork / archived:** 0 / false / false
- **Branch state:** chore/improve-today (1 commit(s))

## Checks run

| Check | Result |
|---|---|
| Verification matrix | `pnpm install        ` rc=0<br>`pnpm build          ` rc=0<br>`pnpm test           ` rc=0 |
| Latest CI | failure |
| Tracked files | 253 (tests: 25) |

## Findings

- No LICENSE file (owner license choice required).
- CI fixed with dummy DATABASE_URL for offline drizzle check; no LICENSE.

## State

- Works: per the verification matrix above (or static/no-build if no manifest).
- Broken/half-built: see findings; several repos are old/small experiments with no CI, no tests, or no license.
- Dead: none identified as archived; `short-handle-discovery-test` is a duplicate, not dead code.
- Scope: automated audit + build matrix, not a line-by-line code review. See `reports/00-inventory.md` for the cross-repo summary and `MERGE.md` for branch changes.

## Highest-value next step
- See the per-repo note in `reports/00-inventory.md`; for changed repos, read `MERGE.md` on the branch.
