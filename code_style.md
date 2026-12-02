# Code, repository and Git

## Coding

- Follow existing repository conventions first. Use OOP when models, preprocessing, plotting or evaluation benefit from a stable shared interface. Otherwise prefer small, readable functions. Keep reusable logic out of notebooks.
- Validate at real boundaries (data ingestion, config, metric schema), not redundantly throughout internal helpers. Fail loudly on invalid data and metric outputs. Avoid gratuitous abstractions, unrelated refactors and dependency churn.
- Add focused tests for changed logic, edge cases and invariants. Run the configured Ruff, mypy and test commands where applicable; report checks not run. Do not silence failures to pass a gate.
- Capture resolved config, seeds, versioned data/split/evaluator IDs, and environment or lockfile identity. Do not commit credentials, restricted data, large artifacts or captured sensitive stdout.

## Repository outline

Use the existing repo layout. Record its factual shape here if helpful; do not duplicate configurable output and writable paths. Keep reusable logic in the established source package, tests with existing tests, and experiment entry points in the existing pipeline or experiment area. Put campaign outputs only where configured in `SKILL.md`.

## Git and commits

- Use a new local branch for each trial, based on the configured prefix plus a short descriptive slug. Prefer a separate worktree when isolating experiments. Record exact parent and candidate commits, not just branch names.
- Independent candidates share the pinned parent. A genuine follow-up may branch from an accepted parent, such as `feature/xgboost-model` to `feature/add-lags-to-xgboost`. Record that dependency and compare with its immediate parent for attribution; retain comparison to the campaign baseline for overall progress.
- Commit coherent, standalone changes when allowed: `feat: add lagged features`, `fix: align inference timestamps`, `refactor: isolate preprocessing`. Don't reset or overwrite user changes. Don't push or merge without separate authorization.
