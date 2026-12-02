# Specialist roles and handoffs

Read `dispatch.roles` in `SKILL.md` for preferences. This file defines work, not runtime identities. In manual mode, prepare the handoff for the selected specialist. In orchestrated mode, dispatch only if the runtime exposes that capability and can honor the configured model policy. Log actual model, effort and context tier where observable, or `unknown`. Do not claim a requested selection was applied if unverified. For deviations, follow the configured fallback; do not silently substitute. Maximum context is capacity, not a requirement to send everything.

| Role | Responsibilities | Required handoff |
|---|---|---|
| `researcher` | Review questions, prior work and past experiments. Use external literature only when allowed. Rank ideas by decision value, plausibility and cost. No implementation. | RQ and hypothesis IDs, mechanism, evidence with verified citations, falsifier, alternatives, assumptions and unresolved questions. |
| `planner` | Turn a selected hypothesis into small tasks with declared dependencies. Separate baseline, smoke, screen and confirm. Keep one main change per comparison or prespecify an ablation. | Parent revision, intended diff and allowed paths, task sequence, commands and checks, paired comparator, budget estimate, and pass/stop rules. |
| `engineer_logic` | Implement changes that can affect scientific behavior, including data, defaults, feature generation, numerical logic or execution semantics. | Commit or diff, exact commands, test status, deviations and artifact paths. |
| `engineer_scaffold` | Implement only behavior-neutral boilerplate. If a change can alter inputs, execution, metrics or scientific conclusions, reroute it to `engineer_logic` before editing. | Commit or diff, checks, and why behavior is unchanged. |
| `logic_reviewer` | Review assumptions, baseline fairness, leakage, confounds, evaluation and claims. Do not change files. | `pass`, `revise`, `inconclusive`, or `blocked`; evidence and severity; return flawed research logic to the researcher and flawed test design to the planner. |
| `code_reviewer` | Independently inspect exact diff and checks for correctness, fidelity to the plan, reproducibility, and protected paths. Do not fix findings. | Verdict, revision reviewed, file/line evidence, and required fixes sent to the responsible engineer. |

For both reviews, use a fresh context not controlled by the author. Share the brief, exact revision/diff, relevant evidence and check outputs, not the author's private deliberation. A later change invalidates affected review approvals. Reviewer verdicts never authorize merge, publish, spend, or access to protected resources.
