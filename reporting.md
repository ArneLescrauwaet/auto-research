# Reporting and state

## Durable run ledger

Use `outputs.ledger_path` and append one JSON object per event. Use a single writer when running concurrent trials. Each event includes timestamp, campaign/version, trial ID, stage, status and evidence pointers. Track `queued`, `running`, `completed`, `failed`, `blocked`, `interrupted`, `invalid`, and final review/decision events. Only valid completed runs enter metric comparisons. Never overwrite historical outcomes.

Record the hypothesis ID, `action_operator` (`baseline`, `propose_new`, `refine_current`, or `debug_current`), parent/candidate/baseline revisions, resolved config and exact commands; data, evaluator, split and environment IDs; seeds and fidelity; `unfolded_trial_ids`, `offered_skill_ids`, `selected_skill_ids`, `written_skill_ids` and `retired_skill_ids`; job ID and exit status; raw metrics and artifacts; runtime and resource use; requested and actual dispatch settings; review verdicts; and remaining budget, using `unknown` when not observable. Preserve the approved contract snapshot. On resume reconcile outstanding job IDs, L0 digests, live L1 skill streaks and artifact state before any retry. Set aside invalid runs without deleting them.

## Folded trial digests (L0)

Use `outputs.digests_path` to maintain an append-only per-trial digest catalog. Never compress older attempts into a rolling compaction summary, which destroys individual attempt addressability over long horizons. Record one JSON object per attempted trial (`baseline`, `completed`, `failed`, `blocked`, `invalid`) containing `trial_id`, `parent_trial_id`, `action_operator`, `status`, `primary_metric`, `delta_vs_parent`, `delta_vs_baseline`, `is_new_best`, `selected_skill_ids`, `report_path`, and `digest`.

Write `digest` as 2–4 plain-text sentences (no markdown fences or reusable rule prescriptions) stating: action taken, outcome, root error or bottleneck, and what changed versus the parent. The digest catalog tells specialists **what** happened across every prior trial; unfolding `<trial-id>.md` and linked raw logs/diffs supplies **why** (exact source code, reasoning, and untruncated compiler/evaluator output) when needed within `memory.max_unfolded_trials`.

## Task-local skill library (L1)

Use `outputs.skills_path` as an append-only JSONL log of skill lifecycle events (`created`, `picker_round`, `retired`) so historical state is auditable without mutation. Derive the live picker catalog at iteration $t$ from skills created in the current campaign (plus any approved seed catalog) whose `unselected_streak < memory.skill_stale_trials`.

Distill 0 or more skills after a trial only when contrastive analysis against the parent or prior attempts reveals a non-obvious empirical lesson:
- `skill_id`, `source_trial_id`, `created_at`, `orientation` (`offensive` for score-raising model, feature, kernel or plateau-pivot techniques; `defensive` for crash, timeout, leakage, numeric-precision or regression guards).
- `title` ($\le 20$ tokens, starting with an explicit offensive verb such as `add/fuse/switch/tune` or defensive verb/qualifier such as `preserve/guard/avoid/validate`).
- `description` (one concise sentence summarizing the mechanism and regime).
- `applicability_trigger` (concise condition specifying architecture/operator, data/input regime and symptoms when the picker should select it).
- `details` (1–3 bullets per field, no raw code blocks): `root_cause`, `pivot_contrast` (exact change separating success from failure or improving the metric), `generalizable_rule` (actionable rule preserving exact contracts such as required precision or split boundaries), and `anti_pattern` (specific failure pattern to avoid).

Enforce three curation invariants:
1. **Prune via usage-based deletion:** on each trial where the live catalog is offered to the picker, reset `unselected_streak = 0` for `selected_skill_ids` and increment `unselected_streak` by 1 for all other offered live skills. Append a `retired` event removing a skill from the live picker catalog once `unselected_streak >= memory.skill_stale_trials`.
2. **Do not auto-merge skills (`auto_merge_skills: false`):** semantic consolidation strips task-critical precision contracts, boundary masks and exact syntax/error signatures. Keep distinct lessons separate and let deletion prune superseded ones naturally.
3. **Do not promote skills to standing rules (`promote_skills_to_rules: false`):** empirical heuristics outlast their applicability when the solution pivots architectures or regimes. Keep lessons gated by `applicability_trigger` in L1 rather than injecting them into every prompt.

## Markdown report per attempted experiment

Write `<trial-id>.md` under the configured report directory as the primary unfold target for later trials. Create missing directories only within approved writable paths. Update the trial report with any follow-up confirmation and preserve evidence links.

1. **Question and hypothesis:** `action_operator`, why the mechanism might work, falsifier, and verified citations or unfolded prior trial IDs where relevant.
2. **Method:** candidate, paired parent and campaign baseline; actual revisions, `unfolded_trial_ids`, `selected_skill_ids`, paired units, seed policy, evaluation fidelity, commands and deviations.
3. **Results:** baseline, parent and candidate side by side, with delta, units, direction and `is_new_best`; include guardrails, integrity-gate status, variability across paired units where meaningful, and whether results are screened or confirmed. Include exact failure/compiler/evaluator error text when failed or invalid, and link raw artifacts and untruncated logs. Never invent metrics.
4. **Interpretation:** contrastive analysis separating observed behavior from plausible explanations. Address confounds, regressions, whether applied L1 skills held or failed, missing evidence and what would discriminate between explanations.
5. **Decision:** `keep`, `discard`, `invalid`, or `potential` plus the 2–4 sentence L0 digest, any newly distilled or retired `skill_ids`, evidence links and next step. Use `potential` when inconclusive or pending confirmation. Operational statuses such as blocked or failed are not scientific evidence against a hypothesis.

## Models and artifacts

When tracking is `mlflow`, use the configured approved tracking target. Log each attempt with parameters, metrics, tags and artifact links; log model artifacts for completed runs that produce supported models when enabled and permitted. Record an explicit reason where no model was produced or serialization/storage is prohibited. Put plots and prediction outputs, if produced, under configured paths namespaced by campaign and trial. Apply data and retention restrictions; do not upload sensitive predictions or restricted models.

If MLflow is required but missing or unreachable, stop before execution. Do not silently install, create an external tracker, or switch to local tracking. A user-approved contract change can enable dependency setup or explicitly select `local`, which still requires the ledger and reproducible artifacts.
