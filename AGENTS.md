# Tyaga (`@tyaga-gym`) — Agent Operating Rules

Canonical operating instructions for AI coding agents working across the `@tyaga-gym` polyrepo workspace.

## 1. Deep Research Archive (`docs/`) — Mandatory

When creating a Deep Research prompt, receiving an external research report, or modifying training physiology, biomechanics, autoregulation, nutrition, telemetry, or analytics:

1. Check [`docs/INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md) before designing or changing domain formulas or thresholds.
2. Save every Deep Research prompt to `docs/research/prompts/YYYY-MM-DD-<slug>.md`.
3. Save every external Deep Research report verbatim to `docs/research/reports/YYYY-MM-DD-<slug>.md` (preserve formulas, tables, thresholds, and caveats intact).
4. Register the entry in [`docs/INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md) (`Название — дата — ссылка`) and keep its status current (`Черновик` → `В внедрении` → `Внедрено`).

Completion criterion: prompt, verbatim report, and `docs/INDEX.md` entry exist and link cleanly before closing the task.

## 2. Synchronizing `.github` on Cardinal Changes — Mandatory

Whenever a change cardinally alters the ecosystem — adding/renaming/removing a repository, changing system architecture or data flows, changing formal verification invariants or theorem counts, updating major stack versions, changing CI/CD reusable workflows, or changing security/license/contributor policies:

1. Update the affected files in [`.github/`](https://github.com/tyaga-gym/.github):
   - `profile/README.md` (org landing page, ecosystem map, architecture summary, verification counts)
   - `README.md` (control-plane inventory and workflow matrix)
   - `CONTRIBUTING.md`, `PULL_REQUEST_TEMPLATE.md`, `SUPPORT.md`, `SECURITY.md` (boundaries, checklists, navigation)
   - `.github/workflows/*.yml` and `assets/*.svg` when CI contracts or topology diagrams change
2. Update `tyaga-dev/repos.lock.json` and `tyaga-dev/README.md` if the repository list changes.
3. Validate `.github` locally before committing:
   - Parse all YAML files (`ruby -ryaml ...`)
   - Validate all `assets/*.svg` XML/viewBox and references in `README.md` & `profile/README.md`
   - Run `actionlint .github/workflows/*.yml` when `actionlint` is installed
4. Commit and push `.github` (and `tyaga-dev` if changed) to `main` so the public organization profile and reusable CI stay authoritative.

Completion criterion: `.github` reflects the new architecture verbatim, local validation passes with exit code 0, and commits are pushed to `origin/main`.

## 3. Polyrepo Map and Strict Boundaries

Local sibling dependencies use `file:../tyaga-core` and `file:../tyaga-api`; keep directory names intact and never replace `file:../` with temporary paths or ad-hoc registries.

| Repo | Owns | Keep Out / Hard Invariants |
| --- | --- | --- |
| [`tyaga-core/`](https://github.com/tyaga-gym/tyaga-core) | Deterministic $O(N)$ TypeScript domain engines (`UnifiedAthleteState`, `SessionTelemetry`, `BodyweightStrengthCoupling`, `ConflictArbiter`, `BiomechanicalVerifier` `INV-01..15`, DUP v2/v3, Deload, e1RM), shared contracts, catalog, D1/SQLite migrations (`drizzle/`). | Zero React/DOM/browser globals or Worker APIs in pure domain modules; pass `scripts/check-deps.mjs` and `scripts/check-migrations.mjs`; zero runtime DDL. |
| [`tyaga-api/`](https://github.com/tyaga-gym/tyaga-api) | Cloudflare Workers API, D1 repositories, Durable Objects, Web Push, platform-agnostic `handleApi`, `server/validation.ts`, optional shadow `VerifierClient`. | Validate and explicitly preserve every new persisted field on `Workout`, `SetEntry`, or `Routine` in `server/validation.ts` (strict whitelist); strip transient timing from routine templates. |
| [`tyaga-app/`](https://github.com/tyaga-gym/tyaga-app) | React 19 + Vite 6 PWA, Capacitor 8 Android client (`sql.js` + IDB offline), Tyaga Atelier design system (`DESIGN.md`), Playwright E2E + visual suite. | Preserve canonical CSS `@layer` order and `DESIGN.md` tokens; support light/dark schemes and 320px viewports with zero horizontal overflow; never call `tyaga-verified-core` directly. |
| [`tyaga-verified-core/`](https://github.com/tyaga-gym/tyaga-verified-core) | Lean 4 formal proofs (`lean/TyagaVerifier/`), dependency-free Rust CLI worker (`wire-v1`/`v2`), fail-closed Go HTTP shim, 3-way diff oracles. | Keep Lean 4 free of `sorry`/`admit` and restricted to standard axioms; keep verified fixed-point primitives (`classifyStatus`, `waveLoadIntegerCg`, `EquipmentStepPolicy`) bit-compatible with `PeriodizationSpec.lean`; sidecar stays observational (`VERIFIER_MODE=off|shadow`), TypeScript verifier remains runtime authority. |
| [`tyaga-dev/`](https://github.com/tyaga-gym/tyaga-dev) | `docker-compose.yml`, `Makefile`, `repos.lock.json`, bootstrap/verify/publish/smoke scripts. | Orchestration only; zero product code. |
| [`.github/`](https://github.com/tyaga-gym/.github) | Org profile (`profile/README.md`), reusable GitHub Actions workflows, community health templates, dual-theme SVG visuals. | Keep synchronized on every cardinal change (Section 2). |
| [`agents/`](https://github.com/tyaga-gym/agents) | Canonical `AGENTS.md` (symlinked at workspace root `AGENTS.md`). | Single source of truth for agent instructions; avoid duplicating `package.json` lookups. |
| [`docs/`](https://github.com/tyaga-gym/docs) | `INDEX.md`, Deep Research prompts & verbatim reports, domain specs, calibration experiments. | Preserve formulas, tables, thresholds, and caveats verbatim. |

## 4. Product & Engineering Principles

- **Epistemic humility**: diary analytics describe observed patterns and testable hypotheses, never medical, hormonal, or clinical diagnoses; gate uncertain cross-domain claims via `ConflictArbiter` confidence levels.
- **Calm UX**: automatic idle/rest telemetry runs silently with reversible undo; cross-domain coaching surfaces plain-Russian analytics and suggestions (zero internal jargon) without silently mutating user weights or calorie targets.
- **License & provenance**: own code and documentation use **MIT + NO CLAUDE License (`MITNC-1.0`)**; preserve third-party attributions (`THIRD_PARTY_NOTICES.md`, `tyaga-core/data/` wger CC licenses).

## 5. Verification Gates Before Completion

Run fresh verification commands after final edits in every modified repository and inspect exit codes and failure counts before claiming completion:

- `tyaga-core`: `npm run build && npm run lint && npm run typecheck:tests && npm test`
- `tyaga-api`: `npm run typecheck && npm run typecheck:tests && npm run lint && npm run check:deps && npm test`
- `tyaga-app`: `npm run typecheck && npm run typecheck:tests && npm run lint && npm run check:deps && npm run build && npm test` (+ affected Playwright E2E and `npm run test:e2e:visual` for UI/layout/workflow edits)
- `tyaga-verified-core`: Rust `fmt`/`clippy -D warnings`/`test`, Go `vet`/`test -race`, Lean `lake build`, differential oracle scripts
- `.github`: YAML parse + SVG/README link validation + `actionlint .github/workflows/*.yml`
