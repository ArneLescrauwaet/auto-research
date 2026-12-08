# Code, repository and Git

## Coding

- Follow existing repository conventions first. Use OOP when models, preprocessing, plotting or evaluation benefit from a stable shared interface. Otherwise prefer small, readable functions. Keep reusable logic out of notebooks.
- Validate at real boundaries (data ingestion, config, output/submission schema, metric schema), not redundantly throughout internal helpers. Fail loudly on invalid data, NaN/inf outputs and metric anomalies. Avoid gratuitous abstractions, unrelated refactors and dependency churn.
- Preserve input immutability, required numerical precision, explicit device/stream synchronization and clean global backend state. When applying a retrieved L1 skill, verify that its `applicability_trigger`, model family and precision assumptions still match the current codebase before coding.
- Add focused tests for changed logic, edge cases, precision/shape contracts and invariants. Run the configured Ruff, mypy and test commands where applicable; report checks not run. Do not silence failures or weaken tolerances to pass a gate.
- Capture resolved config, seeds, versioned data/split/evaluator IDs, and environment or lockfile identity. Do not commit credentials, restricted data, large artifacts or captured sensitive stdout.

## Repository outline

Use the existing repo layout. Record its factual shape here if helpful; do not duplicate configurable output and writable paths. Keep reusable logic in the established source package, tests with existing tests, and experiment entry points in the existing pipeline or experiment area. Put campaign outputs only where configured in `SKILL.md`.

## Git and commits

- Use a new local branch for each trial, based on the configured prefix plus a short descriptive slug. Prefer a separate worktree when isolating experiments. Record exact parent and candidate commits, not just branch names.
- Independent `propose_new` candidates branch from the pinned baseline (or designated exploration root) so distinct model families or representations compare cleanly. A `refine_current` or `debug_current` trial branches from the accepted incumbent or failed candidate it modifies, such as `feature/xgboost-model` to `feature/add-lags-to-xgboost`. Record both immediate `parent_revision` (for paired contrastive attribution and L1 skill distillation) and `baseline_revision` (for campaign progress).
- Commit coherent, standalone changes when allowed: `feat: add lagged features`, `fix: align inference timestamps`, `refactor: isolate preprocessing`. Don't reset or overwrite user changes. Don't push or merge without separate authorization.
