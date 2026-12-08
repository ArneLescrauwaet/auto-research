# Research brief

Keep project facts, questions and evidence here. Define runtime knobs, metric rules, commands, routing and paths only in `SKILL.md`. If changing this brief changes scope, version and reapprove the contract before execution.

## Research questions

| ID | Question | Decision it informs | Evidence that would answer it |
|---|---|---|---|
| RQ-01 | [Question] | [Decision] | [Observable result and comparison, consistent with the configured evaluation] |

## Context

- Problem and downstream use: [what the research is for]
- Solution-space regime: [`discrete` (distinct model families/representations; favor early `propose_new` breadth before refinement) | `continuous` (compounding optimizations; favor deep sequential `refine_current` chains) | `mixed`]
- Unit of analysis and scope: [population, time scale, conditions]
- Precision, runtime and validity invariants: [required numerical precision, resource bounds, prohibited shortcuts]
- Known assumptions and limitations: [constraints on interpretation]
- Terminology: [terms with project-specific meanings]

## Discover and verify literature
Do a short but concise literature search on the topic to get an idea of what has been tried, how it worked, what the problems are and what is left to explore.

Make one broad discovery query spanning distinct mechanisms. Use a second only for a material evidence gap and within tool limits. Deduplicate paper IDs and shortlist up to five candidates. Reference prior internal trials by their L0 `trial_id` and unfolded `<trial-id>.md` path rather than pasting rolling prose summaries.

### Prior work

| Reference or trial ID | What was actually shown | Relevance and limitations |
|---|---|---|
| [DOI, URL, internal source, or `trial_id`] | [Verified finding] | [What does or does not carry over] |

## Candidate hypotheses

- **H-01 / RQ-01 (`propose_new` | `refine_current` | `debug_current`):** Compared with [baseline or parent `trial_id`], [change] should affect [outcome] because [mechanism]. Active L1 skills: [`skill_id`s (`offensive`/`defensive`) or `none`]. We would reconsider it if [falsifier]. Evidence: [references, unfolded `trial_id`s, or explicitly labeled assumption].
- Prefer ideas that reduce uncertainty about the research question, not only ones that might marginally improve a score. When consecutive L0 digests show `refine_current` plateauing, formulate a `propose_new` pivot or pair an `offensive` optimization skill with active `defensive` guardrails rather than repeating minor tweaks. Record negative results in L0 digests and contrastive L1 skills to avoid retrying falsified directions without a new reason.
