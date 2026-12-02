# Reporting and state

## Durable run ledger

Use `outputs.ledger_path` and append one JSON object per event. Use a single writer when running concurrent trials. Each event includes timestamp, campaign/version, trial ID, stage, status and evidence pointers. Track `queued`, `running`, `completed`, `failed`, `blocked`, `interrupted`, and final review/decision events. Only valid completed runs enter metric comparisons. Never overwrite historical outcomes.

Record the hypothesis ID, parent/candidate revisions, resolved config and exact commands; data, evaluator, split and environment IDs; seeds and fidelity; job ID and exit status; raw metrics and artifacts; runtime and resource use; requested and actual dispatch settings; review verdicts; and remaining budget, using `unknown` when not observable. Preserve the approved contract snapshot. On resume reconcile outstanding job IDs and artifact state before any retry. Set aside invalid runs without deleting them.

## Markdown report per attempted experiment

Write `<trial-id>.md` under the configured report directory. Create missing directories only within approved writable paths. Update the trial report with any follow-up confirmation and preserve evidence links.

1. **Question and hypothesis:** why the mechanism might work, falsifier, and verified citations where relevant.
2. **Method:** candidate and comparator; actual revisions, paired units, seed policy, evaluation fidelity, commands and deviations.
3. **Results:** baseline and candidate side by side, with delta, units and direction; include guardrails, variability across paired units where meaningful, and whether results are screened or confirmed. Link raw artifacts. If it failed or was blocked, report the failure without invented metrics.
4. **Interpretation:** distinguish observed behavior from plausible explanations. Address confounds, regressions, missing evidence and what would discriminate between explanations.
5. **Decision:** `keep`, `discard`, or `potential` plus evidence and next step. Use `potential` when inconclusive or pending confirmation. Operational statuses such as blocked or failed are not scientific evidence against a hypothesis.

## Models and artifacts

When tracking is `mlflow`, use the configured approved tracking target. Log each attempt with parameters, metrics, tags and artifact links; log model artifacts for completed runs that produce supported models when enabled and permitted. Record an explicit reason where no model was produced or serialization/storage is prohibited. Put plots and prediction outputs, if produced, under configured paths namespaced by campaign and trial. Apply data and retention restrictions; do not upload sensitive predictions or restricted models.

If MLflow is required but missing or unreachable, stop before execution. Do not silently install, create an external tracker, or switch to local tracking. A user-approved contract change can enable dependency setup or explicitly select `local`, which still requires the ledger and reproducible artifacts.
