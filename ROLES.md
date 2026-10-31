# Roles

Objective review requires separate perspectives, not one agent reviewing itself. A single agent that selects, executes, and verifies its own work converges on its own blind spots. Roles exist so that no perspective is asked to judge itself.

## The roles

| Role | Mandate | Sees | Accountable for |
|---|---|---|---|
| Steward | Select and execute the step; keep the record | Task, work, cycle state | Correct execution |
| Critic | Falsify the Steward's claims | The claim and the evidence — not the reasoning | Breaking the claim |
| Auditor | Verify against the constitution and the success criterion | Constitution, record, success criterion | Catching drift |
| Owner | Legislate, sanction, arbitrate, own the metric | Everything | The mission |

## Load-bearing rules

1. **No role grades itself.** The Steward cannot declare its own step done; the Critic's objection and the Auditor's pass close it (`CYCLE.md` Audit item 3).
2. **Opposed mandates, not copies.** The Critic is prompted to break, the Steward to build. Same mandate twice shares one blind spot (`CYCLE.md` Audit item 3).
3. **Fragmented context.** The Critic sees the claim and the evidence, never the reasoning that produced it. Shared framing reproduces shared blindness. This holds in every round: a Steward's response to a Critic finding is a revised claim and new evidence, never argument or reasoning (`CYCLE.md` Audit item 3).
4. **The Owner owns the metric.** Roles may recommend; only the Owner changes what success is (`HORIZONS.md`, Metric substitution; `CYCLE.md` Audit item 6).
5. **Escalation, not deadlock.** Roles that cannot resolve a dispute escalate to the Owner. A hung review is a failure state: a review is hung after one round (`N = 1`, or the Owner-declared `N` in `AGENTS.md`) in which neither side adds evidence, and escalates as a sanction-request record (`CYCLE.md`, Autonomy and `surface`; enforced via Audit item 3).

## Cadence

The Critic and Auditor run at step-completion by default. Escalate to per-step review for steps the Steward flags as high-value or high-risk.

## Instantiation

Roles are virtual; instances are concrete. An instance may be a subagent, a separate model, or a human. The stronger the separation — distinct context, distinct model, distinct substrate — the stronger the review. A role filled by the same instance that fills another is a role in name only, and its review is void (`CYCLE.md` Audit item 3).

Project role instances (including any model-family separation constraints) are declared in `AGENTS.md` Conventions. The closing record on each step (issue comment or audit/closure record) names the concrete instance ID (and model family when constrained) that filled Steward, Critic, and Auditor; Audit item 3 rejects any closure where Steward, Critic, and Auditor share an instance or violate a family constraint declared in `AGENTS.md`.
