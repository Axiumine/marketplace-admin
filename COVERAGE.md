# Coverage and mutation policy

Two numbers, both 100, both blocking — plus a scan that re-checks the first one and much else:

| Gate | Command | Where the threshold lives |
|---|---|---|
| Coverage — statements, branches, functions, lines | `yarn test:cov` | `vitest.config.ts`, `qodana.yaml` |
| Mutation score | `yarn test:mutation` | `stryker.config.mjs` (`thresholds.break: 100`) |
| Inspections, SAST, license audit, coverage | `./qodana.sh` | `qodana.yaml` (`failureConditions`) |
| Dependency advisories, HIGH and CRITICAL | trivy, in `.github/workflows/gates.yml` | pinned `aquasec/trivy:0.70.0`, no config file |

CI runs coverage and mutation on a `v*.*.*` release tag only (ADR-064) (`.github/workflows/gates.yml`, after `yarn typecheck`) and
Qodana on a `v*` tag; no hook runs them. Nothing may be lowered — the fix for a red run is a test, or the
deletion of the code that has no reason to exist.

| Layer | File | What it does |
|---|---|---|
| Local test run | `vitest.config.ts` → `test.coverage.thresholds` | `yarn test:cov` exits non-zero if any metric < 100% |
| Coverage file audit | `scripts/coverage-audit.mjs`, `coverage-exempt.txt` | the same `yarn test:cov` exits non-zero if a source file `coverage.include` gates is absent from the report and unnamed |
| Local mutation run | `stryker.config.mjs` → `thresholds.break` | `yarn test:mutation` exits non-zero if the score < 100 |
| Qodana scan gate | `qodana.yaml` → `failureConditions.testCoverageThresholds` (`total`/`fresh` = 100) | the CI `qodana` job (on a `v*` tag), or a manual `./qodana.sh`, fails if coverage < 100% |
| CI `gates` job | `.github/workflows/gates.yml` | fails if `yarn lint:check`, `yarn typecheck`, `yarn test:cov` **or** `yarn test:mutation` fails |
| Git `pre-commit` / `pre-push` | `.githooks/` | type check (`pre-commit` also lints the staged files): no tests, coverage, mutation or Qodana |

The three coverage layers read the same run (vitest, v8 provider, lcov → `coverage/lcov.info`).
Change coverage config in `vitest.config.ts` only. Qodana has no mutation gate — the CI `gates` job is the
only one.

⚠️ **A percentage is only as good as its denominator, and `scripts/coverage-audit.mjs` is what
checks the denominator.** `yarn test:cov` runs it straight after vitest: it takes every
git-tracked file `coverage.include` gates, subtracts the files `coverage/lcov.info` actually
contains, and fails unless what is left matches `coverage-exempt.txt` exactly. Both directions
fail — a file missing from the report and unnamed there is a file the 100% threshold said nothing
about (`RISK_REGISTER` R07), and a name there that is now covered is a stale line holding the hole
open for the next file to carry that path. Exemptions are exact paths, never globs — a glob would
exempt the next file dropped beside the named one, in silence, with the run still green, which is
the failure the gate exists to catch. **Never widen a `coverage.exclude` entry to make a red run
green:** give the file a test, or name it with the reason it can never have one.

Qodana runs once per release (2026-12-23): the `qodana` job of `.github/workflows/gates.yml`, on a `v*` tag, after
`gates`, reading the `coverage/lcov.info` that job uploaded. It takes `QODANA_TOKEN` from Infisical (project
`marketplace`, folder `/<repo name>`) with the job's OIDC token. No hook runs it. For a manual scan, put a
`QODANA_TOKEN` in `.env` or export it, run `yarn test:cov`, then `SKIP_TESTS=1 ./qodana.sh`: the script alone
regenerates coverage and swallows a test failure.

A manual scan needs a `QODANA_TOKEN` — this repo's own project on [qodana.cloud](https://qodana.cloud), in
`.env` or exported; the CI job reads it from Infisical. A backend service's token is not interchangeable:
reports would be filed under that project and corrupt its baseline.

## Why both

Coverage answers "did this line run". Mutation answers "would a test have failed had this line been
wrong". Every package on this platform has sat at 100% coverage with mutants alive; `marketplace-common`
scored 45.95% the first time it was measured. A `toBeInTheDocument()` with no text matcher, a
`toHaveBeenCalled()` with no argument matcher, and a snapshot written from already-wrong output all
pass for the original and for the mutant.

## Fixing a survivor

Read `reports/mutation/mutation.html`. In order of what it usually is:

1. **A weak assertion.** Assert the rendered text, not the presence of a node. Assert the variables of
   the request, not that a request happened.
2. **A branch that cannot be reached.** Delete it rather than testing it. Two of them were removed
   while this suite was written: a second `?? []` on a list the empty check had already unwrapped, and
   a `{session?.email ?? ''}` whose fallback rendered a bordered empty strip in a state that is real —
   `useLogout` clears the session before it navigates.
3. **A load-time mutant** in a module-scope constant: the module was imported once, before any test
   could observe it. Re-import it with a dynamic `await import()` inside `beforeEach`.
4. **A genuinely equivalent mutant** — and only then — gets
   `// Stryker disable next-line <Mutator>: <why>` in `src/`, with the reachability argument written
   above it.

**Never add `ignoreStatic`.** It masks the whole third category, and the survivor it appears to fix is
the one worth fixing.

## Exclusions, and why each is not a hole

The same four paths are excluded from coverage and from mutation:

| Path | Reason |
|---|---|
| `src/gql/**` | graphql-codegen output. Mutating it tests the generator, and the document strings are compared by identity — a flipped character produces a document no test can send. |
| `src/main.tsx` | `createRoot(...).render(...)`. Runs only against a real document; the one thing it could get wrong is mounting the wrong tree, which every other test covers. |
| `src/instrument.ts` | One `Sentry.init` behind a DSN check. Every mutant is either ignored by the SDK or observable only by asserting the SDK exists. |
| `src/vite-env.d.ts` | Ambient types. No runtime. |

`qodana.yaml` excludes `src/gql` from inspection for the same reason.

## Running the scan by hand

```bash
./qodana.sh                              # full: yarn test:cov, then the scan
SKIP_TESTS=1 ./qodana.sh                 # reuse the existing coverage/lcov.info
./qodana.sh --results-dir .qodana/results   # SARIF readable from the repo root
```

A manual `./qodana.sh` needs the `qodana` CLI in `PATH`, a reachable docker daemon, the `jetbrains/qodana-js`
image the `image:` key in `qodana.yaml` names, and the token.

## Two determinism traps this suite already hit

**Timezone.** Every date on screen goes through `Intl`, which reads the ambient zone. `vitest.config.ts`
sets `env: { TZ: 'UTC' }`, and that is enough for a plain `vitest run` — but Stryker's vitest runner
uses a worker pool where assigning `process.env.TZ` does not move ICU's zone, so the dry run failed with
`expected '10 January 2026 at 10:30:00' to be '…09:30:00'` on a developer machine one hour ahead of
UTC. The scripts therefore export `TZ=UTC` at process level as well; keep both.

**`useId`.** React counts per test *file*, so inserting a test above a snapshot renumbers `id` and
`aria-labelledby` in a snapshot nobody touched. `vitest.setup.ts` installs a serializer that renumbers
both ends from zero per snapshot: the pairing an `aria-labelledby` depends on still diffs, the counter
does not.

**Stryker sandbox.** `ignorePatterns` in `stryker.config.mjs` drops `.claude` and `.agents`, whose
`skills/*` entries are symlinks to directories — `copyFile` answers `EISDIR` and the run aborts before
a single mutant exists.
