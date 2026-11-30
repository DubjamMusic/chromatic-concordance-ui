# Handoff: fix "everything" in DubjamMusic/chromatic-concordance-ui

Copy this document into another AI to continue the work.

## Repo facts
- Full-stack TypeScript app. Layout: `client/` (React + Vite, pages in `client/src/pages`, `client/src/lib` has only `trpc.ts` and `utils.ts`), `server/` (tRPC; `routers.ts`, `questRouter.ts`, `questDb.ts`, `db.ts`, `storage.ts`), `shared/`, `shared-core/` (separate package, built with tsup), `drizzle/` (DB migrations).
- Scripts (package.json): `npm run check` (tsc --noEmit), `npm test` (vitest run), `npm run build` (builds shared-core, then vite + esbuild), `npm run dev`, `npm run format`. Both npm and pnpm lockfiles exist.
- Dependencies were not installed when this was written; run `npm install` first. Baseline check/test/build status is unknown.
- Docs: README.md, PRODUCT_DIRECTION.md, IMPLEMENTATION_SUMMARY.md, ideas.md, docs/PROMPT_ENGINEERING_RESEARCH.md (research prompt with a `[TOPIC]` placeholder; not code).

## Known problems
1. UNRESOLVED: a benchmark script imports `makePuzzle, solve, legalActions, applyMove, initialState, remainingCount, exposedOfColor` from `./src/lib/spool/solver.ts`. That file does not exist in this repo (no "spool" anywhere; the client lib is at `client/src/lib`). Either the solver lives on another branch or repo, or it must be written. Ask the owner which.
   - Contract, if it must be written: `makePuzzle(seed, difficulty)` with difficulty "snug" | "workshop" | "tangle"; puzzle has `bobbins[{color,cap}]` and `rackSlots`. `solve(p, maxDepth=32, nodeBudget=15000)` returns `{ok, depth, nodes}`. `initialState(p)` returns `{rem: bigint}`. Also `legalActions(s,p)`, `applyMove(s,a,p)`, `remainingCount(rem)`, `exposedOfColor(rem,color,p)`.
   - The benchmark runs 12 seeds (seed = s*19) per difficulty and 20 random playouts per puzzle (40 steps max, LCG RNG), printing solved count, stuck count, average nodes and ms. Goal: most puzzles solvable, random play sometimes stuck (tuning check).
   - The original script was HTML-escaped (`=&gt;`, `&amp;&amp;`, `&lt;`); unescape before running with `node --experimental-strip-types`.
2. UNKNOWN: current `npm run check`, `npm test` and `npm run build` results. Establish the baseline first.
3. `docs/PROMPT_ENGINEERING_RESEARCH.md` still contains the `[TOPIC]` placeholder.

## Tasks
1. `npm install`, then run check, test and build. Record failures.
2. Fix type, test and build failures with minimal changes. Do not delete or edit unrelated tests.
3. Resolve problem 1 (find or ask about the solver). Do not invent it silently.
4. Report what changed and what remains.

## Constraints
Small, surgical changes. Never commit secrets. Do not add new tooling.
