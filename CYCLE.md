# Operating Cycle

A simple, iterative, scope-anchored loop. Deterministic: identical state yields identical next action. WIP limit = 1. Runs until the terminal form declared in the project's scope document (`docs/scope.md`).

---

## The Cycle

### 1. Orient — status quo against maximal scope

Inputs: `docs/scope.md` (including its compiled terminal-bound constraints), `IMPLEMENTATION.md`, open issues, latest WaLRuS, and realized RAROC of completed tasks.
Output: current scope position and the gap to the next rung.
Question answered: *where is the project on its ladder, and what is missing to reach the next level?*

Horizon check (`HORIZONS.md`): the compiled terminal-bound constraints are compared against the current reading — one comparison, no recomputation. A crossing found fires re-derivation of the affected commitment's far positions; a crossing absorbed without registering is a gap. Realized RAROC is itself a reading: it expires with substrate drift, and calibration older than the drift it measured is a stale claim, not evidence (Audit item 4 applies).

Commitment sweep (`HORIZONS.md`, Conditional commitments): each Operating commitment's Continuation and Exit conditions are compared against the current reading, with the declared hysteresis applied. A threshold crossed without a registered transition is a gap. A met Exit condition makes the transition eligible for exit capital even when expansion no longer pays; eligibility, not entitlement — the transition step still runs the selection function.

### 2. Decide — the next required atomic step

Select exactly one step satisfying all four:

- **Atomic** — completable in one session, one commit unit, verifiable
- **Gated** — depends on no undiscovered interface (METHODOLOGY.md Phase Gate)
- **Choosable** — requires no unsanctioned external dependency
- **Maximal** — highest RAROC among choosable steps that advance scope position, meet their Activation condition, and survive `cross` (selection function)

**Decomposability** — atomicity constrains step granularity, never goal eligibility. A direction (a multi-step goal) that outranks the current step on RAROC must be decomposed into atomic steps and scored; it may not be dismissed as infeasible. Ranking ranks directions; Decide picks the next atomic step toward the top-ranked direction.

**Filter before rank** (`HORIZONS.md`) — directions carrying commitments that are negative at the terminal bound, or that spend irrecoverable margin for recoverable return, are excluded before any scoring runs. The boundary is a filter, not a term in a sum; no near return outweighs it, and no ratio computes it.

**Marginal, not level** — a step is scored by what the next increment of budget buys, at its commitment's current phase. Banked value of incumbent commitments never enters the comparison; a newcomer's full projected profile against an incumbent's remaining margin is the serial-abandonment error. Projected rates carry their uncertainty inside each figure's derivation — never a temporal discount, and never disqualification.

**Refinement level scales with commitment cost** — recoverable steps are scored on scalar RAROC; steps committing irrecoverable margin are scored per horizon position (profile, not total) at the refinement set the commitment costs, and their profile is never aggregated into a single number.

**RAROC definition** — RAROC = (Revenue − Expenses − Expected Loss + Income from Capital) / Economic Capital. Expected Loss = PD × LGD × EAD. The output is a percentage. The decision rule compares the percentage with a hurdle rate, the cost of capital. The hurdle rate is 10%: a score at or above 10% passes; a score below 10% fails. This cycle's step scoring runs on a per-step term sheet. The scorer completes the sheet for the step before any score prints. The sheet carries the step's target value and the step's own figures for Revenue, Expenses, Expected Loss, Income from Capital, and Economic Capital, each from the step's record. Every figure on the sheet is in dollars. Expenses are owner time for the step plus agentic expenses for the step. Each agentic figure states its provider, its model, its usage, and its price source at the scoring date. Expected Loss comes from the step's own failure loss, named on the sheet. Income from Capital uses the risk-free rate recorded at the scoring date; the rate's source is the Bank of Canada policy rate record. Uncertainty enters the sheet only through each figure's own derivation and through Expected Loss. Distance in time discounts nothing by itself. Where the step's record exposes no capital beyond its expenses, the sheet prints expected net value in dollars as the decision quantity instead of a percentage. References to forecast or realized RAROC in this document mean the term-sheet score.

Default Activation for recoverable scalar-scored steps is a forecast score at or above the hurdle, with the term sheet's terms named on a channel independent of the claim. On a sheet that prints expected net value, Activation is a positive expected net value. Steps committing irrecoverable margin take no scalar default — their Activation is a checkable profile condition at the refinement set their cost licenses (`HORIZONS.md`, Conditional commitments). The Activation condition is universal for recoverable scalar steps: a step forecasting below it is ineligible, and argmax runs over eligible steps only. When choosable steps exist but none is eligible, none executes — the best sub-hurdle direction is surfaced to the Owner as a legislative signal (`surface` in the selection function); that branch never ends silently. Sub-hurdle = a forecast below its Activation condition; the signal carries the best sub-hurdle choosable step and the direction it belongs to.

Every step that advances scope position is scored and its value made visible — including steps requiring unsanctioned external dependencies. Whenever the top-scoring feasible step is unchoosable solely for lack of sanction, it is surfaced to the Owner as a sanction decision — whether or not a lower-scoring choosable step executes. "Choosable" governs whether the cycle stalls, never whether a step is scored or surfaced.

Output: the step, recorded as a GitHub issue or an `IMPLEMENTATION.md` task, together with its forecast term sheet — the values that success must demonstrate — and, when the step's forecast decelerates any non-target rung, the per-rung deceleration forecast (each affected rung: regressions and forced-new statements; the input `cross` reads; a categorical negative in that forecast — no decomposition direction avoids the deceleration — is admissible only once the directions considered are enumerated with their rejection reasons; an unenumerated negative is an unfounded forecast). Steps that open or extend a commitment carry the conditional commitment record (`HORIZONS.md`, Conditional commitments — six fields, Activation through Authority), stated before execution, so the withdrawal conditions exist from the moment capital is committed. A met activation threshold makes a step eligible; selection still runs (entitlement at threshold is an error signature).
Never queue a second step; the next is chosen only after the current one completes.

### 3. Execute

TDD per METHODOLOGY.md — tests first. Done means the Definition of Success holds (below), not that code was written. Commit discipline applies; public-contract changes update `ARCHITECTURE.md` in the same commit.

### 4. Audit — evaluate against the constitution

Post-Phase Audit procedure (METHODOLOGY.md), generalized, executed per the role separation in `ROLES.md`: the Auditor verifies, the Critic falsifies, the Steward does not grade its own work.

1. `ARCHITECTURE.md` interfaces versus current code
2. Coverage run; uncovered lines classified *Acceptable* or *Gap*
3. Cross-cutting: placeholders, `.gitignore`, record sync (issues ↔ `IMPLEMENTATION.md`), session-protocol compliance, role-instance separation and fragmented-context compliance (`ROLES.md` rules 1–3, 5 and Instantiation — closing record names distinct Steward, Critic, and Auditor instance IDs and honors any `AGENTS.md` model-family constraint, Critic prompts mandate falsification and carry claim and evidence without Steward reasoning across all rounds, hung reviews escalate after `N` no-new-evidence rounds), and sanction-request record completeness (`surface` / Autonomy — all six fields present whenever a signal is surfaced)
4. Declared claims versus evidence: constitutional statements about the world (assumptions, measured numbers, verification dates) checked against `docs/` and issue evidence; stale or falsified claims corrected or marked open
5. Engineering invariants: new and changed code scanned against `ARCHITECTURE.md` Engineering Invariants and Banned Patterns; violations closed or declared as deviations
6. Horizon integrity: error-signature scan per `HORIZONS.md` — override (continuation without a successor forecast), unbounded terminal position, level-versus-margin comparisons in the record, stale decomposition, under-refinement against the split signals, entitlement at threshold, expired latent (Latent commitment whose Activation steerability bound passed with no transition recorded, or whose Activation evidence can arrive only after its bound), metric substitution (verification statement or surfaced goal restatement diverging from the `docs/scope.md` scope-ladder rung, terminal form, or prior pre-declared verification statement with no Owner act recorded), unregistered threshold crossing. Term independence: for each pair of declared drift terms (`HORIZONS.md` Set 5), name any shared untracked driver; a shared driver found is a gap — merge the terms or register and track the driver. Cross-rung integrity: for every non-target rung, no deceleration (Definition of Success 4 metric — regression or forced-new statements), or a declared slingshot recovered inside its bound (`HORIZONS.md`, Slingshot record); local acceleration with unrecovered deceleration elsewhere is a gap

Output: classified gap list. Zero gaps is the only passing state.

### 5. Repair

Gaps ranked by RAROC, executed in order. Each gap is an atomic step of a repair sub-cycle — the same Definition of Success applies: return to step 4 after repairs until the audit passes clean.

**Revision escalation** (`HORIZONS.md`): repair inside the current decomposition is Adaptation. When repairs repeatedly succeed locally while the same audit findings or gap class recurs — no aggregate recovery — the decomposition itself has expired. Escalate to Revision: rebuild the phase and term structure (`IMPLEMENTATION.md`, `docs/scope.md`, declared non-drifting terms) instead of repairing within it. The recurrence record is one trigger; a decomposition that no longer yields any feasible step before the terminal form (feasible = ∅, selection function) is the second.

### 6. Repeat

Loop invariant at cycle exit: constitution clean, scope position non-decreasing.
Session end within a cycle: checkboxes updated, comment on the open issue, WaLRuS if the session had meaningful scope.

---

## Definition of Success

An atomic task succeeds iff all five hold. Success is a decidable conjunction, not a judgment:

1. **Pre-declared verification** — before execution, the task states one concrete, observable verification statement. Success is that statement being true. A task without a verification statement is not started.
2. **Proof, not claim** — proof is a working solution in production, actively demonstrating the expected RAROC. Tests, CI, and remote confirmations are correctness checks, not proof of value. Self-report is not evidence. A conclusion conceded by a counterpart (Owner, role, or external party) is not evidence; Owner sanction licenses an exception or metric (`ROLES.md` rule 4; Autonomy below), never the truth of an empirical claim. Until a production surface exists, verification statements grant provisional success only — convertible to proof when the solution demonstrates its forecast value live. For a protocol or scaffold change, the production surface is a downstream instance pinned at or after the change's commit (`.epistegrity-version`, with the changed clause active rather than deviated), and proof is a recorded cycle or audit in that instance demonstrating the forecast effect (for example, a targeted gap class caught or eliminated; checked at Orient realized-RAROC review and Audit item 4).
3. **No constitutional regression** — `ARCHITECTURE.md` matches code; records in sync (issues ↔ `IMPLEMENTATION.md`); commit discipline observed; coverage has not regressed, and any new gap is closed or classified.
4. **Scope delta ≥ 0** — after completion, scope position is non-decreasing on the target rung AND the step has decelerated no other scope-ladder rung, and the task's contribution toward the next rung is nameable. For this condition a rung is a row of the scope ladder (`docs/scope.md`); each pre-declared verification statement carries a rung tag in task-state (`IMPLEMENTATION.md` checkboxes + open issues — the independent channel; no ladder ⇒ this condition is vacuous, as for scope position). A step **decelerates** a rung iff it (a) makes false a previously-true verification statement on that rung, or (b) forces new verification statements onto that rung — a new statement is forced iff its observable or assertion differs from the previously declared statement, or the record attributes it to the step's commit as material cause; the Auditor rules on contested attribution at Audit item 6, and the question there is always whether the record attributes that statement to the step as material cause. A fixture or infrastructure rewrite that re-verifies the same pre-declared observables attributes none of them to the step as material cause — its statements differ in neither way — so it is refinement, not forced-new. Refinement or decomposition of already-declared statements, and audit-discovered gaps (recorded, not caused), are not deceleration — counting declarations would reward leaving work undeclared. Repair tasks satisfy this at delta = 0 by restoring the loop invariant. A temporary deceleration is admissible only under a valid slingshot record (`HORIZONS.md`, Conditional commitments — Slingshot record; five fields, instantiated on the step's issue): present and valid is the test at completion — decidable within the session — and recovery inside the bound is verified at Audit item 6, where an unmet bound is a gap feeding Repair.
5. **Legible** — completion leaves a trace: commit references its issue, checkbox flipped in the same commit, comment on the open issue.

**Corollary (atomicity test):** if any condition is undecidable within one session, the task is not atomic — split it until success becomes decidable. Atomicity and decidability of success define each other.

**Feedback:** realized RAROC of completed tasks is recorded at success and consumed by Orient to calibrate future forecasts. The selection loop is closed — estimates that do not materialize correct themselves.

---

## Autonomy

The cycle is self-sufficient by default: no step may require owner action or externally provisioned resources. When a step appears blocked on an external dependency, the dependency is inverted — the production surface is generated or reused by the project itself — before the step may be declared blocked.

The owner stands outside the cycle as its legislative layer and may sanction exceptions by prompt. A sanctioned prompt is an auditable constitutional act and the only legitimate path by which an external dependency enters the cycle. Every sanction is recorded on the relevant issue. Absent sanction, the cycle never stalls on external provisioning.

External prerequisites are real: they block the deployments they gate, and gap analysis states them plainly. Sanction is permission, not provision — the owner legislates the exception; the provisioning work belongs to the cycle (autonomous stand-up). "Blocked on owner" is not a state the cycle may occupy; absent sanction, the state is inversion, not waiting.

Disposition is legislative. Deciding that a commitment has reached Acceptance — longevity (preserve the substrate, extend current positions) versus seeding (fund a successor, release the substrate) — and deriving a successor at Reinception are Owner acts of the sanction class: surfaced by the cycle with its evidence, decided outside it, recorded on the relevant issue. The cycle never disposes of the entity it runs in.

**Sanction-request record.** Every surfaced signal to the Owner — a sanction decision, a sub-hurdle signal, a disposition at Acceptance or Reinception, or a hung review escalated under `ROLES.md` rule 5 — carries six fields: (1) **Claim** (the exception, sub-hurdle direction, disposition, or dispute ruling requested); (2) **Forecast** (the term sheet's terms named on a channel independent of the claim, or the licensed horizon profile for irrecoverable-margin steps); (3) **Conceded facts** (each a pointer to its home under `METHODOLOGY.md` Record Economics); (4) **Metric** (the target `docs/scope.md` scope-ladder rung, terminal form, or pre-declared verification statement restated verbatim, or an explicit metric-change request per `ROLES.md` rule 4); (5) **Verification statement** (the concrete observable that will test the requested step or ruling); and (6) **Commitment record** (the six-field `HORIZONS.md` conditional commitment record with `Invalidation` populated when the surfaced option opens or extends a commitment, or `N/A — no commitment opened or extended` otherwise). A surfaced signal missing any field is a gap (Audit item 3).

---

## Selection function (compressed)

```
filter    = directions whose commitments are negative at the terminal bound, or that spend
            irrecoverable margin for recoverable return, are excluded before scoring
            (HORIZONS.md) — the boundary is never a term in a sum
feasible  = { s : advances scope position ∧ passes phase gate ∧ atomic ∧ survives filter }
choosable = { s ∈ feasible : requires no unsanctioned external dependency }
scored    = feasible — every feasible step is scored and made visible, sanctioned or not
score     = marginal return of the next budget increment at the commitment's current
            phase; banked value never enters; projections carry their uncertainty inside the figure's derivation,
            never a temporal one
refine    = recoverable steps scored scalar; steps committing irrecoverable margin scored
            per-position (profile, not total) at the set their cost licenses
decompose = atomicity constrains step granularity, never goal eligibility; a direction
            that outranks the current step is decomposed into atomic steps and scored,
            never dismissed whole; ranking ranks directions, Decide picks the next atomic
            step toward the top-ranked direction
cross     = a step fails cross iff its forecast decelerates any non-target rung
            (Definition of Success 4 metric: regression or forced-new statements)
            without a valid slingshot record covering the affected rung
            (HORIZONS.md, Slingshot record) — an eligibility gate only: cross-failing
            steps remain feasible and scored, never silently excluded; not the
            terminal-bound filter (`HORIZONS.md`, Filter before rank)
eligible  = { s ∈ choosable : s meets its Activation condition — a forecast at or above
            the hurdle for recoverable scalar steps (a positive expected net value where
            the sheet prints dollars); the licensed profile condition for steps committing
            irrecoverable margin (HORIZONS.md, Conditional commitments)
            ∧ survives cross }
next_step = argmax RAROC(s) over s ∈ eligible, if eligible ≠ ∅
            else no step executes; choosable = ∅ with feasible ≠ ∅ ⇒ the top-scoring
            feasible step awaits sanction; eligible = ∅ with choosable ≠ ∅ splits,
            exhaustive: cross-only — some choosable step meets Activation and fails
            only cross; takes precedence, Steward work can unblock — ⇒ the Steward
            writes the missing slingshot record or decomposes the step, cycle work,
            no Owner signal, and if neither yields an eligible step that step is
            recorded ineligible and the else-branch re-evaluates without it;
            Activation-below — every choosable step falls below its Activation
            condition — ⇒ sub-hurdle signal (surface);
            feasible = ∅ ⇒ neither signal has a referent — Orient
            resolves which state obtains (surface)
commit    = evaluated after next_step, on the step that opens or extends a commitment:
            s survives filter ∧ activation evidence valid ∧ s = next_step
            (HORIZONS.md, Conditional commitments) — a met threshold establishes
            eligibility, never entitlement; Operating commitments are swept each
            Orient for Continuation/Exit with declared hysteresis
surface   = legislative signals to the Owner, each formatted as a six-field
            sanction-request record (Autonomy — Claim, Forecast, Conceded facts,
            Metric, Verification statement, Commitment record): the top-scoring
            feasible step is unchoosable ⇒ sanction decision, whether or not a
            choosable step executes; choosable ≠ ∅ and every choosable step falls
            below its Activation condition ⇒ sub-hurdle signal — the best sub-hurdle
            direction is surfaced, never a silent stall; Acceptance/Reinception
            disposition (Autonomy) and hung review (`ROLES.md` rule 5) use the same
            record. feasible = ∅ routes to Orient, not to a signal: the terminal
            form is reached (convergence, Termination) or the decomposition yields no
            steps (expired — escalate to Revision, joining the recurrence record as a
            second trigger)
revise    = (repairs locally successful ∧ gap class recurs) ∨ feasible = ∅ before the
            terminal form ⇒ decomposition expired; rebuild term/phase structure instead
            of repairing within it
proof     = working in production ∧ expected RAROC actively demonstrated
```

---

## Termination

Asymptotic. The cycle runs until the terminal form declared in `docs/scope.md`. There is no completion, only convergence.

Scale condition (`HORIZONS.md`): cycle termination is project-scale — a successor state exists, so the record of where Ends fell against where they were called calibrates the next cycle. The operator-scale bound is never modeled inside the cycle; modeling it there would give the terminal position a successor, unbound it, and remove the filter. It lives compiled in `docs/scope.md` and is owned by the Owner.
