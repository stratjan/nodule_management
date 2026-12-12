---
status: accepted
accepted: 2026-12-06
extends: "ADR-0010 (outcome vocabulary, orchestration), ADR-0012 (§1 terminal classifications, §5/§8 three-valued scope, §6 NO_PATHWAY_MATCHED and completeness)"
clarifies: "ADR-0011 (two bounded clarifications, §14)"
---

# ADR-0013 — Explicit Answers, Governed Classification Declarations, and Per-Source Completeness

**Accepted** on 2026-12-06 by the Clinical/Product Owner, together with the approval of OQ-2. The accepted text is Review Candidate v3 (SHA-256 `bc85a3d9…e734e`), with only formal acceptance edits and the editorial correction E-1 from the closing review.

**Governance record (issue #40):** [audit](https://github.com/stratjan/nodule_management/issues/40#issuecomment-6737636740); [HITL Q1–Q14](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7014232654); [architecture review](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7276822981); Clinical/Product decisions [OQ-1](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359055629), [hardening point 1](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359103626), [point 2](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359137375), [point 3](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359176972), [point 4](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359198282); [acceptance review of Draft v2](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7437844020); [closing review of v3](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7438047642).

This ADR records an architecture decision only. It does not authorize `/to-spec`, implementation, Rule Revisions or a Rule-Set Release. None of the mechanisms below exists in the engine or in the Active Rule-Set Release until a separately authorized work package implements it.

## Context

Issue #40 retrofits the ADR-0012 §6 guided terminal-state invariant onto every existing guided pathway. The audit ([6737636740](https://github.com/stratjan/nodule_management/issues/40#issuecomment-6737636740)) found 6,022 user-reachable states where Evaluate was enabled and the engine was incomplete, 20 states throwing `AmbiguousRuleMatchError`, and 54 unclassified `NO_PATHWAY_MATCHED` states. Clinical/Product decided Q1–Q14 ([7014232654](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7014232654)). The formal architecture review ([7276822981](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7276822981)) found that the approved semantics cannot be expressed in the current architecture without:

- a representation of a deliberate "no value" answer that does not widen existing value domains;
- three-valued Source Applicability (ADR-0012 §5/§8 rejected it "for now" because it would change historical outcomes);
- source-level terminal states beyond ADR-0010's four;
- a governed distinction between a recognized source conflict and a Rule-Set authoring defect;
- a classification of `NO_PATHWAY_MATCHED` (left open by ADR-0012 §6) and a product-level eligibility stage;
- a deterministic, trace-recorded overall completeness status.

This ADR records one cross-cutting decision for all of them, so that their interactions and their historical-compatibility argument live in one place.

## Decision

### 1. Terms

- **Explicit Answer:** a clinician's deliberate answer to a question **without supplying a value**, drawn from a closed vocabulary (§2). It is an answer, not an absence (ADR-0012 §2 "Explicit uncertainty").
- **Unanswered:** no value and no Explicit Answer for an input.
- **Not assessable:** a condition or measurement operand whose input carries no value but carries an Explicit Answer that an Approved acceptance declaration permits for that pathway, source and input (§3, §5.2), and whose preconditions (I-2.10, I-3.6) hold.
- **Governed Classification Declaration:** the new governed Rule Revision kind (§5). Its closed members classify explicit answers, recognized conflicts, product-context exclusion and no-pathway coverage.
- **Governed Process Guidance:** Clinical/Product-governed next-step orientation carried by a declaration (§6). It is never a Recommendation and never a Clinical Disposition.
- **Evaluated source:** a Recommendation Source for which the engine produced a Source Evaluation Outcome in this evaluation.
- **Evaluation Completeness:** the deterministic overall status recorded in the trace (§11).

### 2. Explicit Answers (shared input fact)

The Clinical Input State gains one additive, optional fact, `explicitAnswers`: a list of `{input, answer}`.

- **`input`** reuses the descriptor shapes already defined for unresolved required input (ADR-0012 §6): a scalar `field`, or a `convention-bound-measurement` (`container`, `conventionId`).
- **`answer`** comes from a closed vocabulary. The initial members are `cannot-determine`, `cannot-confirm`, `cannot-assess`, `not-available`, and `convention-not-satisfied` (the last is valid only for a convention-bound-measurement descriptor). New members need their own review.

**Invariants**

- **I-2.1** An Explicit Answer never shares an input with a value. The value slot of that input stays absent. Existing value domains (`boolean`, `number`, closed string vocabularies) are **not** widened by sentinels.
- **I-2.2** Normalization never converts an Explicit Answer into `false`, `0`, a default, a branch, or `undefined`. Unanswered, an Explicit Answer, and a definite value are three distinct facts, and all three can be reconstructed from `normalizedClinicalInputState`.
- **I-2.3** A value **and** an Explicit Answer for the same input is a data-quality conflict, not an authoring defect. It is handled **only** by the input-quality validation stage (I-2.8, §13): evaluation stops before any later stage, and **no** per-source `INSUFFICIENT_INPUT` or other source outcome is produced for it. It is never thrown, and neither side is preferred silently. The existing per-source handling of two convention-bound measurements under the same convention (`problem: "ambiguous"`, issue #18) is a different case and is unchanged.
- **I-2.4** Explicit Answers are **consumed by clinical classification** only in Atomic Clinical Rule condition and operand classification, and **only** where an Approved `explicit-answer-acceptance` declaration (§5.2) covers exactly that `(clinicalPathwayId, recommendationSourceId, input, answer)` and the preconditions of I-2.10 and I-3.6 hold. Everywhere else the input counts as unanswered for clinical classification: Clinical Pathway Gates, the product eligibility stage, Clinical Disposition Rules, Source Applicability Rules, no-pathway coverage, undeclared combinations, and every historical Release. The input-quality validation of I-2.7/I-2.8 is **not** clinical classification and applies to every evaluation, under every Release.
- **I-2.5** No free text, no patient identifier, no narrative (ADR-0002).
- **I-2.6** Permission is pathway- and source-scoped, never field-scoped. Several pathways share fields: the risk category (GR-6/GR-8) and the governing-lesion safeguard (GR-7/GR-8/CDR-1).
- **I-2.7 — Canonical input identity and uniqueness.** Each `explicitAnswers[].input` descriptor is identified by its canonical, typed semantic identity: scalar field name, or measurement container plus measurement convention ID. The list may contain **at most one record per canonical descriptor**. Even two identical Explicit Answer records for the same descriptor constitute an invalid duplicate; different answers for that descriptor are likewise invalid. Serialization order and the UI label are never part of identity.
- **I-2.8 — Contradictory inputs must not be resolved by precedence.** A definite scalar value or a convention-bound measurement cannot coexist with an Explicit Answer for that same input. For a convention-bound-measurement descriptor, "the same input" is a convention-bound entry with the same `conventionId` in the same container. The raw, unconfirmed `nodule_size_mm` and the convention descriptor are **different** inputs: a raw diameter plus a convention answer is the intended Q3 state, not a conflict. A conflict or duplicate produces a structured, recoverable **input-quality** failure (including `duplicate-explicit-answer` or `conflicting-answer` and the input descriptor), never a silently selected winner, a Rule-Set authoring error, a valid `NOT_ASSESSABLE` result, or a Recommendation. The clinical evaluation is not complete and does not produce a current, usable result until corrected. The error is insensitive to record permutation; correction must allow normal re-evaluation.
- **I-2.9 — Input-quality failure is separate from clinical uncertainty.** The clinical engine/workflow must detect invalid duplicate/conflicting facts before interpreting them for any clinical outcome. The later specification determines the exact typed validation representation (for example a structured `INSUFFICIENT_INPUT`-compatible input-quality condition) and the recoverable UI interaction, without adding clinical source outcomes or retaining stale recommendation displays.
- **I-2.10 — A measurement-convention answer qualifies an existing measurement.** `cannot-confirm` and `convention-not-satisfied` on a convention-bound-measurement descriptor state something about a measurement that **exists** (Q3 states 3/4, Q5 states 3/4). They are accepted only if the qualified raw measurement is present in the Clinical Input State:
  - whole nodule (`nodule_diameter_measurements` / `fleischner-2017-average-diameter`): `nodule_size_mm` is present;
  - solid component (`solid_component_diameter_measurements` / `fleischner-2017-solid-component-long-axis`): the unconfirmed raw solid-component diameter is carried in the Clinical Input State as **trace-only context** (exact shape: specification). It is never consumed, substituted, or derived from (Q5).

  Without the qualified raw measurement, the answer is not accepted and the operand counts as unanswered. This is checked by the engine, not only by which options the UI renders. In particular, a volume-only Fleischner case cannot become `CRITERION_NOT_ASSESSABLE` through a whole-nodule convention answer (hardening point 1, §12).

**Approved permissions** (from HITL, to be implemented as declarations):

| HITL | Pathway / source | Input | Permitted answers |
|---|---|---|---|
| Q1/Q11 §3 | all / S3, Fleischner | `age`, `known_malignancy_history`, `immunocompromised` | **none** |
| Q3 | GR-1, GR-2, GR-3 / Fleischner | whole-nodule `fleischner-2017-average-diameter` | `cannot-confirm`, `convention-not-satisfied` (subject to I-2.10) |
| Q5 | GR-3 / Fleischner | solid component `fleischner-2017-solid-component-long-axis` | `cannot-confirm`, `convention-not-satisfied` (subject to I-2.10 and I-3.6) |
| Q6/Q11 §5 | GR-5 / Fleischner | `fleischner_multiple_subsolid_any_gte_6mm` | `cannot-determine` (consumed by §9) |
| Q7 | GR-6 / Fleischner | `fleischner_multiple_solid_risk_category` | `cannot-determine` |
| Q8 | GR-7 / Fleischner | governing-lesion safeguard | `cannot-confirm` (≠ `false`) |
| Q9 | GR-4 / S3 | volume stability; VDT; general condition | `cannot-assess`; `not-available`; `cannot-determine` |
| Q11 §8 | GR-8 / Fleischner + CDR-1 | risk, safeguard, disposition | **none** |

### 3. Four-valued condition classification

The existing three-valued classification (`classifyConditions`; issue #17, ADR-0012 §5) gains one value, `NOT_ASSESSABLE`. No operator is added and the condition vocabulary is unchanged (ADR-0009).

Each condition or measurement operand is classified as **satisfied**, **contradicted** (a value is present and fails), **missing** (unanswered, or an Explicit Answer that is not accepted), or **not assessable** (an accepted Explicit Answer).

| Combination | Precedence |
|---|---|
| **AND** (within a rule, a sufficient-condition group, or a measurement operand set) | any contradicted → `NOT_MATCHED`; else any missing → `INDETERMINATE`; else any not assessable → `NOT_ASSESSABLE`; else `MATCHED` |
| **OR** (across `sufficientConditionGroups`) | any `MATCHED` → `MATCHED`; else any `INDETERMINATE` → `INDETERMINATE`; else any `NOT_ASSESSABLE` → `NOT_ASSESSABLE`; else `NOT_MATCHED` |

**Invariants**

- **I-3.1** *Missing outranks not assessable.* An unanswered input that could still decide the rule keeps it incomplete (Q9 §4).
- **I-3.2** *A known contradiction is never masked*, whether by a missing input or by an explicit one (issue #17 principle, ADR-0012 §5).
- **I-3.3** *An Explicit Answer is never a contradiction.* "Cannot confirm" never yields `NOT_MATCHED` or `OUTSIDE_CURRENT_RULESET_SCOPE` (Q8, Q9 §6).
- **I-3.4** For convention-bound measurement operands, an accepted Explicit Answer on the descriptor makes an otherwise unexcused missing operand **not assessable** instead of missing, subject to I-2.10 and I-3.6. An unconfirmed raw value is never consumed, substituted, or derived (Q3/Q5).
- **I-3.5** *Outcome neutrality without declarations.* Without any acceptance declaration, every Source Evaluation Outcome is the same as today. At rule level, the only difference is the one named in I-3.6 (a contradicted operand of a multi-operand measurement rule is no longer masked by an unresolved sibling operand); it is outcome-neutral for every existing Release and is regression-tested (§14). Source Applicability stays binary unless marked (§4).
- **I-3.6 — Measurement-shaped rules.**
  - **Operand resolution is unchanged:** convention lookup, the per-source `ambiguous` handling (issue #18), and governed `operandInapplicabilityPreconditions` (issue #26) work exactly as today.
  - **Excusal precedes explicit answers.** An operand that a governed `operandInapplicabilityPreconditions` entry excuses is excused (the rule's existing out-of-scope result), even if an Explicit Answer exists for that operand. That Explicit Answer is then not consumed and stays trace-only. Example: part-solid, whole nodule 5 mm confirmed, solid component `cannot-confirm` → `ACR-FLEISCHNER-PARTSOLID-SOLIDGT8MM` stays out of scope, and the `<6 mm` recommendation is released, not withheld as `CRITERION_NOT_ASSESSABLE`.
  - **Operands combine by the AND precedence above.** A contradicted operand decides the rule even when another operand is missing or not assessable. This extends ADR-0012 §5's three-valued principle to multi-operand measurement-shaped rules and narrows ADR-0012 §5's "measurement-shaped rules are not changed". It is outcome-neutral for all existing Releases: the only multi-operand rule, `ACR-FLEISCHNER-PARTSOLID-GTE6MM-SOLIDLT6MM-r1`, always ships with `ACR-FLEISCHNER-PARTSOLID-LT6MM-r1` on the same pathway and source, and that rule is unresolved whenever the whole-nodule operand is unresolved, so the source result does not change.

### 4. Three-valued Source Applicability as a governed opt-in

Every SAR in all existing Releases is an AND-only conjunction (`SAR-S3-r1`, `SAR-FLEISCHNER-r1`). The schema admits no OR or exclusion alternatives.

- A SAR revision may carry a governed marker that requests three-valued classification. The engine then classifies applicability with `classifyConditions`:
  - contradiction → `NOT_APPLICABLE`, even when sibling facts are unanswered (Q2);
  - no contradiction and something missing → `INSUFFICIENT_INPUT`;
  - all satisfied → Atomic Clinical Rule evaluation.
- Revisions **without** the marker keep binary `evaluateConditions`. Every historical Release contains only unmarked revisions.
- The marker is introduced with **new** revisions `SAR-S3-r2` and `SAR-FLEISCHNER-r2`, whose conditions are identical to r1, under the normal Approval lifecycle (ADR-0007). The Q2 approval thereby becomes an auditable approval event.
- Every Source Evaluation Outcome gains an additive structured applicability record: the SAR identity, its classification, the contradicted conditions, and the missing fields. Q13's "which confirmed fact established the exclusion" is read from it, never from `reason`.

This narrows ADR-0012 §5 ("Source Applicability Rules keep their current binary semantics") and ADR-0012 §8 ("three-valued SARs rejected for now") to **unmarked** revisions.

**Invariants**

- **I-4.1** *Per-source independence.* Each source's SAR is classified on its own. Another source can be applicable, not applicable, or unresolved at the same time (Q13 B, Q14).
- **I-4.2** *No explicit answers at SAR level* (I-2.4, Q1/Q11 §3).
- **I-4.3** *Grammar bound.* The marker is valid only for the AND-only SAR grammar. Any future SAR that needs OR or exclusion alternatives needs its own reviewed decision.
- **I-4.4** *Version-free gating.* Release artifacts carry no engine or schema version, so the semantics are selected only by governed revision content, never by Release metadata or Release identity.

> **OQ-1 — RESOLVED: CLINICAL/PRODUCT APPROVED OPTION A.** The new, governed `SAR-FLEISCHNER-r2` three-valued applicability semantics **also apply to GR-8 / Candidate D**. For example, age 30 with malignancy history and immunocompromise unanswered yields Fleischner `NOT_APPLICABLE` under the new SAR because its age criterion is contradicted; an unmarked historical r1 SAR still returns its historical `INSUFFICIENT_INPUT`. Source evaluation remains independent, and the pre-source Clinical Disposition stage keeps its existing priority. The GR-8 episode origin, fresh governing-lesion safeguard, clinician-attested risk, clinical disposition and explicit-answer permissions are **not changed**. This approved, deliberate SAR-outcome change requires new-regime regression cases as well as preservation of old-Release behaviour. [Approval](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359055629).

### 5. Governed Classification Declaration (new Rule Revision kind)

A fifth governed Rule Revision kind sits next to Pathway Gate, Source Applicability Rule, Atomic Clinical Rule and Clinical Disposition Rule.

**Common governance (all members)**

- inert JSON (ADR-0006); the Draft/Approved/Superseded/Rejected lifecycle with an approval event (ADR-0007); listed in the Release Manifest; historical Releases are immutable;
- provenance cites the Clinical/Product decision. `sourceType` is `Clinically-approved specification` and **never** `Source Guideline`; Release validation enforces this;
- conditions, where present, use only the existing AND-only `Condition` vocabulary;
- a closed `declarationType` vocabulary with the four members below. Every further member needs its own reviewed decision. Each member is a separately discriminated schema variant with its own validation. The engine selects declarations **by `declarationType` for the one stage that consumes that member**, never by iterating over all declarations generically;
- a declaration is never a Recommendation, never enters the Recommendation Set, and is never a Clinical Disposition.

#### 5.1 `product-eligibility-exclusion` (Q13 A, OQ-2)

- It is evaluated in a **pre-gate product eligibility stage** (§10) and binds to no Clinical Pathway.
- It carries a closed `exclusionKind`. The initial member is `lung-cancer-screening-context`.
- A match terminates evaluation before any Pathway Gate, Clinical Disposition, or source is evaluated. No source outcome is fabricated.

#### 5.2 `explicit-answer-acceptance` (Q3/Q5/Q6/Q7/Q8/Q9)

- It binds to exactly one `clinicalPathwayId` and one `recommendationSourceId`, and lists `{input descriptor, permitted answers[], governed guidance}`.
- Release validation:
  - the pathway and source exist in the Release;
  - each input is referenced by at least one Atomic Clinical Rule for that pathway and source;
  - there are no duplicate or overlapping declarations for the same `(pathway, source, input)`;
  - an input that is the partition field of a `sufficientConditionGroups` rule on that pathway and source is accepted **only if** that rule declares a `convergentPartition` (§9) whose accepted unresolved states include every permitted answer. Otherwise the Release is rejected. Any other treatment of a partition field needs its own reviewed decision.
- The guided UI may read Approved acceptance declarations to decide **which answer options to render** for the current pathway. That is presentation, not a clinical decision (ADR-0012 §6). Whether an answer is accepted is decided only by the engine (I-2.4, I-2.10, I-3.6).

#### 5.3 `recognized-source-conflict` (Q10)

- It binds to one `clinicalPathwayId` and one `recommendationSourceId`, and names an **exact set of ≥ 2 Atomic Clinical Rule revisions** by `(ruleId, revisionId)`. It never names them by position, name pattern, or similarity.
- It carries the closed reason code `incompatible-endpoints-no-governed-priority` and governed guidance (§6) keyed per member criterion `(ruleId, groupId?)`.
- The initial instance is `{ACR-S3-FOLLOWUP-DISCHARGE-VOLUME-OR-VDT-r3, ACR-S3-FOLLOWUP-WORKUP-VDT-UNDER400-r2}` on `incidental-solitary-solid-follow-up` / `s3`. **Neither member needs a new revision.** Because membership is revision-pinned, any later revision of a member needs a new revision of the declaration.
- Full contract: §8.

#### 5.4 `no-pathway-coverage` (Q12)

- It is evaluated **only** after a definite `NO_PATHWAY_MATCHED` (every gate `NOT_MATCHED`). It uses AND-only conditions with three-valued classification.
- It carries a closed `coverageKind`. The initial member is `pathway-not-yet-implemented`.
- It carries governed, morphology-specific guidance.
- Initial instances: solitary pure-ground-glass follow-up, and solitary part-solid follow-up (origin No).

### 6. Governed Process Guidance (no-dead-end content)

Governed Process Guidance is a content type with a stable `guidanceId`, a heading, a statement, and Clinical/Product provenance. It is carried by §5 declarations and surfaced in the trace with every terminal that the declaration produces.

- **I-6.1** Guidance is **not** source-attributed. It never claims that a Source Guideline recommended it (Q10 §2–3).
- **I-6.2** Guidance invents no CT interval, risk category, management action, or patient-specific choice (Q12, Q13 §4).
- **I-6.3** Guidance is composed deterministically from governed content selected by matched identities. It is never generated, and never chosen by parsing text.
- **I-6.4** Q10 guidance is **mandatory**. For the other non-recommendation terminals, bounded orientation is provided per Q13 §4 and Q14 §6. The texts are approved in the specification (OQ-5).
- **I-6.5 — Orientation for states no declaration produces.** Some required orientation belongs to states that no declaration produces: the TSI-06 volume-only partial state (§12), technical engine failures (I-8.7), a matched pathway with zero evaluated sources (I-11.7), input-quality failures (I-11.8), and an unclassified no-match in the guided UI (I-10.4). That orientation is **workflow-owned text**, approved by Clinical/Product in the specification, and selected only from structured trace data (state, descriptor, error class), never from `reason`. It is not Governed Process Guidance and is not recorded as such in the trace. I-6.1 and I-6.2 apply to it equally.

### 7. Two new Source Evaluation Outcome states

ADR-0010's vocabulary is extended from four to six states. The ADR-0012 §7 scientific source gap stays reserved as a separate, future seventh meaning.

| State | Meaning | Required payload | Recommendation Set |
|---|---|---|---|
| `CRITERION_NOT_ASSESSABLE` | The source applies, but no recommendation can be selected, because a required criterion was **explicitly** answered as not assessable and no decision-relevant input is still unanswered. | `notAssessableCriteria[]`: input descriptor, Explicit Answer, rule identity, acceptance-declaration identity. Deduplicated, in canonical identity order, never first-in-array. Plus guidance. | no entry |
| `SOURCE_RECOMMENDATION_CONFLICT` | The source applies, and an exactly declared set of its rules matched definitively with incompatible endpoints. No governed priority exists. | per §8 | no entry |

**Invariants**

- **I-7.1** Each evaluated source still produces exactly one Source Evaluation Outcome (ADR-0010).
- **I-7.2** Both states are **complete** terminal classifications in the sense of ADR-0012 §1. Neither is `INSUFFICIENT_INPUT`, `NOT_APPLICABLE`, `OUTSIDE_CURRENT_RULESET_SCOPE`, a source gap, or a Clinical Disposition, and neither is ever rendered as one.
- **I-7.3** Unanswered input never yields `CRITERION_NOT_ASSESSABLE`. Only accepted Explicit Answers do.
- **I-7.4** `CRITERION_NOT_ASSESSABLE` never carries a `RecommendationPayload`.

**Source-level aggregation** (extends the ADR-0011 table; rows marked *unchanged* are verbatim ADR-0011 behaviour):

| Rule-level results for one source | Source result |
|---|---|
| > 1 `RECOMMENDATION` | `SOURCE_RECOMMENDATION_CONFLICT` **only** under §8's trigger; otherwise `AmbiguousRuleMatchError` (*unchanged*) |
| exactly 1 `RECOMMENDATION`, every sibling `NOT_MATCHED`/out of scope | the recommendation (*unchanged*) |
| exactly 1 `RECOMMENDATION`, siblings `INDETERMINATE` or `NOT_ASSESSABLE` | released only if **every** such sibling is covered by the matched rule's directional `nonBlockingUnresolvedSiblings` (ADR-0011). Otherwise: any `INDETERMINATE` sibling, **covered or not** → `INSUFFICIENT_INPUT`; else → `CRITERION_NOT_ASSESSABLE`. A covered relation licenses releasing the matched recommendation; it never excuses missing input for a non-recommendation result. |
| 0 `RECOMMENDATION`, any `INDETERMINATE` | `INSUFFICIENT_INPUT` (*unchanged*) |
| 0 `RECOMMENDATION`, none `INDETERMINATE`, any `NOT_ASSESSABLE` | `CRITERION_NOT_ASSESSABLE` |
| 0 `RECOMMENDATION`, all `NOT_MATCHED` | `OUTSIDE_CURRENT_RULESET_SCOPE` (*unchanged*) |

**Worked S3 cases** (Q9; normative examples):

| Volume stability | VDT | General condition | Result |
|---|---|---|---|
| Yes | `not-available` | — | B1 discharge (B2 not assessable, covered by B1→B2) |
| `cannot-assess` | `not-available` | No | `CRITERION_NOT_ASSESSABLE` (two criteria named) |
| No | 500 | No | `OUTSIDE_CURRENT_RULESET_SCOPE` (*unchanged*, Q9 §6) |
| `cannot-assess` | 500 | No | `CRITERION_NOT_ASSESSABLE`, **not** out of scope |
| unanswered | `not-available` | No | `INSUFFICIENT_INPUT` (volume stability) |
| unanswered | 320 | unanswered | B2 work-up (*unchanged*, ADR-0011) |

### 8. Recognized source conflict (Q10): traceability and separation from authoring defects

**Trigger (all must hold)**

1. More than one Atomic Clinical Rule of one source on the matched pathway classifies `MATCHED`.
2. Exactly one Approved `recognized-source-conflict` declaration in the Active Release, for that pathway and source, names a rule set **identical** to the matched set. Equality is compared on `(ruleId, revisionId)` and is order-independent.
3. No non-member sibling of that source is `INDETERMINATE` or `NOT_ASSESSABLE`. (With the release validation in I-8.6 a declared pathway and source has no non-member sibling, so this condition can fail only through a Release defect, never through user input.)

If any condition fails, `AmbiguousRuleMatchError` is thrown exactly as today. That covers supersets, subsets, undeclared pairs, other sources, other pathways, and every historical Release.

**Binding trace content of `SOURCE_RECOMMENDATION_CONFLICT`**

- `conflictingEndpoints[]`, one per member rule. Each carries the rule identity (`ruleId`, `revisionId`), its full Recommendation Content as a **candidate endpoint**, its own provenance or provenance anchors, its matched criteria (`matchedSufficientConditionGroupIds` or `clinicalCriterionUsed`), and the **consumed input values** of the matched conditions (for example `s3_volume_stability_criterion_met = true`, `s3_vdt_days = 320`);
- the declaration identity (`ruleId`, `revisionId`) and its Clinical/Product provenance;
- the closed `withheldReason` `incompatible-endpoints-no-governed-priority`;
- `guidance[]`, composed deterministically from the declaration's entries for the **actually matched** criteria. Volume stability gives the measurement/observation-comparability focus; general condition gives the feasibility/appropriateness focus; both discharge criteria give both items (Q10 §2).

**Invariants**

- **I-8.1** *No automatic selection.* No candidate endpoint enters the Recommendation Set. The S3 contribution to the set is empty. Candidate endpoints are never rendered as recommendations or as "both recommended".
- **I-8.2** *No priority, no ordering.* Rule, file, or declaration order never affects the result (ADR-0011).
- **I-8.3** *No suppression.* Every matched criterion of every member appears in the trace.
- **I-8.4** *Authoring defects stay fail-closed and visible.* Only the exact governed set is reclassified. The UI and workflow **must not reinterpret** `AmbiguousRuleMatchError` or another authoring-defect exception as a clinical state. The guided UI must show a visible "Rule-Set defect — no result" technical failure, protected **both** during rendering/dry runs (for example by an Error Boundary) **and** in event-handler-triggered evaluation (which a React Error Boundary alone does not catch).
- **I-8.5** *Non-blocking relations never take part.* ADR-0011 directional relations neither create nor suppress a conflict.
- **I-8.6** *Release validation:* the members exist and are Approved in the same Release, share the source and effective pathway, number ≥ 2, have no duplicate declaration for the same set, every guidance key references a real `(ruleId, groupId)`, and the members are **the complete set of Approved Atomic Clinical Rules for that pathway and source in the Release**. Extending a recognized conflict to a pathway and source with further rules needs its own reviewed decision.
- **I-8.7 — Visible technical failure at every entry point.** Unexpected engine failures, invalid Rule-Set overlaps or declaration errors must fail closed in render-time dry runs **and** click/event evaluation. Affected evaluation output must not be presented as a clinical recommendation, and a previous result/trace must not remain apparently current after a failed attempt. The clinician receives a clear, non-clinical failure explanation, next-step orientation to independent clinical review (I-6.5), and a route to report the problem. Error identity and minimal diagnostic metadata are typed/auditable without collecting unnecessary patient identifiers or free-text clinical detail.
- **I-8.8 — Error classification cannot create clinical results.** Technical catch/error handling is only a safety and diagnostic mechanism. It must not produce `SOURCE_RECOMMENDATION_CONFLICT`; only the exactly matched, Approved §5.3 declaration can do so. The later specification defines typed handlers, recovery, safe logging, stale-result invalidation and dedicated regression tests.

### 9. Convergent partition (Q6)

A `sufficientConditionGroups` rule may declare a governed `convergentPartition` with:

- the partition field;
- the accepted unresolved states (`unanswered`, and/or a permitted Explicit Answer);
- a provenance role that cites the Clinical/Product convergence decision.

**Semantics.** When the group reduction is `INDETERMINATE` or `NOT_ASSESSABLE` **solely** because of the declared field, the rule matches. The result carries:

- **no** `matchedSufficientConditionGroupIds` (never "both groups");
- a `convergence` evidence record `{field, resolution}`.

A definite answer behaves exactly as without the declaration.

**Invariants**

- **I-9.1** *Release-time proof, not runtime inference.* The groups must provably form an exhaustive partition of the field: single-condition `eq true` / `eq false` on one boolean. Anything not provable rejects the Release.
- **I-9.2** No branch is inferred, and no branch-specific downstream semantics are activated (Q6 §2, §4).
- **I-9.3** The convergence is bounded to that rule's own recommendation. It never extends to later surveillance.

The initial instance is `ACR-FLEISCHNER-MULTIPLE-SUBSOLID-INITIAL-r2`: content and anchors unchanged, plus the Q6 convergence anchor.

### 10. Product eligibility and no-pathway coverage (Q12/Q13; OQ-2)

**Three levels stay separate.**

1. **Product/context eligibility:** the pre-gate stage, §5.1.
2. **Source applicability:** per source, §4.
3. **Rule-Set or pathway coverage:** `OUTSIDE_CURRENT_RULESET_SCOPE`, or `no-pathway-coverage` (§5.4) when no pathway exists.

**Product eligibility stage.** This stage exists only if the Release contains at least one `product-eligibility-exclusion` declaration. Its outcomes mirror the Clinical Disposition stage of ADR-0012 §4:

| Stage result | Effect |
|---|---|
| exactly one `MATCHED` | terminal product exclusion with guidance; no gate, disposition or source evaluated |
| more than one `MATCHED` | typed authoring error |
| none matched, any `INDETERMINATE` | stage-level `INSUFFICIENT_INPUT`; no gate, disposition or source evaluated |
| all `NOT_MATCHED` | continue to the Pathway Gates |

**Screening (OQ-2, approved by Clinical/Product on 2026-12-06).** The guided step 1 asks the assessment context as an **explicit choice**, with at least "incidental finding" and "lung-cancer screening programme". The screening answer matches the `lung-cancer-screening-context` exclusion. The result states the excluded level, the confirming input fact, and orientation toward assessment within the screening framework. No screening recommendation is fabricated, and no source `NOT_APPLICABLE` is created (Q13 §2, §4).

**No-pathway coverage.** After a definite `NO_PATHWAY_MATCHED`:

- exactly one matching `no-pathway-coverage` declaration → the trace records the no-match classification together with its guidance;
- more than one → typed authoring error;
- none → it stays unclassified. This is permitted for raw callers, and the guided UI must never present it as a result (I-10.4).

**Early stops before the Pathway Gates.** Three new stops end evaluation before any Pathway Gate is classified: the input-quality failure (I-2.8), the eligibility-stage `INSUFFICIENT_INPUT`, and the terminal product exclusion. For these stops:

- no gate is classified, and the trace records the stopping stage and its structured reason;
- pathway selection is recorded as **not evaluated**, which is distinct from `NO_PATHWAY_MATCHED` and from gate-stage `INSUFFICIENT_INPUT`, and never triggers no-pathway coverage;
- this is a bounded exception to the issue #17 trace contract that every gate is always classified and recorded. That contract continues to hold whenever gate selection runs.

**Invariants**

- **I-10.1** No synthetic Source Evaluation Outcome at either stage.
- **I-10.2** Pathway-gate exclusivity is untouched. Coverage runs only after gate selection has concluded `NO_PATHWAY_MATCHED`.
- **I-10.3** Source-specific exclusions are never promoted to product eligibility (Q1, Q13 §2).
- **I-10.4 — No guided dead end at no-match.** Every `NO_PATHWAY_MATCHED` state reachable through the guided workflow is either covered by an Approved `no-pathway-coverage` declaration or prevented by a navigation-level stop. The #40 closure probe must show zero guided-reachable unclassified no-matches. If one still occurs, the guided UI shows a visible, non-clinical coverage finding with orientation (I-6.5), never a result and never a blank screen.

The real solitary subsolid follow-up pathways remain the separate Wayfinder work packages registered under Q12 (#9).

### 11. Evaluation Completeness (Q14) and the guided-UI contract (extends ADR-0012 §6)

The engine adds a deterministic, additive `evaluationCompleteness` to the trace. It is computed **only** from states already in the trace:

| State | Condition |
|---|---|
| `COMPLETE` | The eligibility stage (if present) is resolved; then either **(a)** a product exclusion is a specifically governed terminal, **(b)** a definite no-match is governed as a coverage terminal, **(c)** a Clinical Disposition is an Approved terminal, **or (d)** a pathway matched, no pre-source stage is unresolved, **at least one Recommendation Source was evaluated**, and **every evaluated source** has a recognized terminal outcome: `RECOMMENDATION`, `NOT_APPLICABLE`, `OUTSIDE_CURRENT_RULESET_SCOPE`, `CRITERION_NOT_ASSESSABLE`, `SOURCE_RECOMMENDATION_CONFLICT`, or a later separately governed source gap. Merely having **zero** source outcomes is never sufficient for (d). |
| `PARTIAL` | At least one source is terminal and at least one source is `INSUFFICIENT_INPUT`. |
| `INCOMPLETE` | An eligibility, pathway, or disposition stage is unresolved; input-quality validation found contradictory/duplicate facts; no source is terminal; **or a pathway matched with zero evaluated sources and no explicitly governed pre-source terminal**. A zero-source matched pathway needs a structured coverage/configuration finding, not a fictional source outcome. |
| `UNCLASSIFIED_NO_MATCH` | `NO_PATHWAY_MATCHED` without a coverage classification. |

It also lists `unresolvedSources[]`, each with its structured `unresolvedRequiredInputs`.

**Invariants**

- **I-11.1** *The engine is the only authority.* Workflow and UI only read this summary and the trace. They never re-derive it, and they never parse `reason`.
- **I-11.2** *Per-source results are visible as soon as they are terminal* (Q14 §2), always labelled with their source and with the overall status `PARTIAL` while any source is open. Each open source is named, together with its remaining question, mapped from structured descriptors (including convention-bound measurements and explicit-answer controls).
- **I-11.3** *Only `COMPLETE` is a completed guided path.* A `PARTIAL` view is an open interaction, not a completed path, so ADR-0012 §6 holds. `INSUFFICIENT_INPUT` is never displayed as a source verdict.
- **I-11.4** *No synthesis.* There is no merged, ranked, or "guidelines agree" summary unless the source results prove it (ADR-0001, Q14 §5).
- **I-11.5** *Fail-closed default.* Any state not listed as terminal in this ADR counts as not complete.
- **I-11.6** *Product-wide dry run.* Every guided pathway uses the engine dry run for gating, as GR-8 already does. Authoring-defect exceptions are handled as visible non-clinical failures, by a render/dry-run Error Boundary **and** typed event-handler protection (I-8.4, I-8.7).
- **I-11.7 — No vacuous completeness.** A matched pathway with `sourceEvaluationOutcomes.length === 0` and no Approved independent early terminal must **never** be labelled `COMPLETE`; no guideline evaluation is not evidence that no guideline applies. An all-`NOT_APPLICABLE` source set **is** complete when each source was actually evaluated. The engine/trace identifies an empty-source matched pathway as missing source coverage or a configuration error; the UI must not claim a clinical conclusion. The specification distinguishes a governable coverage gap from an authoring defect and protects both fail-closed.
- **I-11.8 — Invalid input and stale-result isolation.** Duplicate/conflicting Explicit Answers prevent completed evaluation and produce a structured, correctable input-quality notice with the affected descriptor. After input change or any failed evaluation, the UI must not retain an earlier Recommendation Set as if it applied to the attempted input. The clinician can correct the entries and retry. Engine errors and input-quality problems are different from valid clinical conflicts and source non-recommendation states.
- **I-11.9 — Not-evaluated sources are not "not applicable".** A Recommendation Source that has no Approved Atomic Clinical Rule bound to the matched pathway is not evaluated and produces no Source Evaluation Outcome (existing engine behaviour). Completeness counts only evaluated sources (Q14 §4). The guided UI must never present a not-evaluated source as `NOT_APPLICABLE`, as "no recommendation", or as having been checked. Whether the trace should also list not-evaluated sources structurally is left to the specification (OQ-6).

### 12. Boundary with #42: the remaining functional gap (OQ-3)

The Fleischner volumetric measurement contract is **not** anticipated. No volume threshold, inclusivity correction, diameter/volume conversion, or volume-only terminal taxonomy is introduced (Q4, Q14 §2).

> **Named functional gap (TSI-06) — Clinical/Product-approved handling, hardening point 1 (Option A).** If a Fleischner-applicable solitary nodule has **only a volume** and no diameter, Fleischner remains `INSUFFICIENT_INPUT` (convention-bound diameter missing). The overall status stays `PARTIAL` when another source such as S3 has a valid terminal outcome, and that **valid S3 result with its provenance remains visible**. The UI names the missing Fleischner requirement and explains that Colibri has not yet implemented Fleischner volumetric assessment. It gives **concrete, bounded next-step orientation** (workflow-owned, I-6.5): when possible, provide or verify a diameter under the required Fleischner convention; otherwise assess the volumetric finding directly under the applicable primary guideline **outside Colibri**, until #42 has been source-verified, approved and implemented separately. This process orientation is **not** a source Recommendation and never enters the Recommendation Set. The whole-nodule Explicit Answers (`cannot-confirm`, `convention-not-satisfied`) are **accepted by the engine only when a raw diameter is present** (I-2.10), and the UI offers them only then. So a volume-only case cannot be completed until a diameter is entered or #42 lands. **This is a documented functional limitation, not completion of the ADR-0012 §6 guided terminal-state invariant. Product-wide compliance must be qualified accordingly until #42 closes.**

Nothing in §2–§11 needs to change for #42 to add a volume convention later through new governed content.

### 13. Orchestration (extends ADR-0010 and ADR-0012 §4)

    Clinical Input State (values + explicitAnswers)
      → Typed input-quality validation                [NEW: reject duplicates/value-answer conflict; no clinical outcome]
          invalid → structured incomplete/recoverable failure; no current usable result;
                    gates not classified, pathway selection "not evaluated"; stop
          valid → continue
      → Product eligibility stage                      [NEW; only if exclusion declarations exist]
          one MATCHED → terminal product exclusion (+ guidance); gates not classified; stop
          >1 MATCHED → typed authoring error
          none MATCHED, any INDETERMINATE → stage INSUFFICIENT_INPUT; gates not classified; stop
          all NOT_MATCHED → continue
      → Clinical Pathway Gate(s)                        [unchanged; every gate classified and recorded]
          NO_PATHWAY_MATCHED → no-pathway-coverage classification [NEW]; stop
      → Clinical Disposition stage                      [unchanged, ADR-0012 §4]
      → per-source Source Applicability Rule            [three-valued iff marked, §4]
      → per-source Atomic Clinical Rule classification  [four-valued, §3; measurement rules, I-3.6; convergence, §9]
      → source aggregation                              [§7 table; conflict, §8]
      → Source Evaluation Outcome                       [six states]
      → Recommendation Set                              [RECOMMENDATION only; unchanged]
      → Evaluation Completeness                         [NEW, §11]
      → Decision Execution Trace

**Changes to the ADR-0010 orchestration (complete list).** In addition to ADR-0012 §4's two pre-source stops, this ADR adds only: (1) three new stops before the Pathway Gates (input-quality failure, eligibility-stage `INSUFFICIENT_INPUT`, product exclusion); (2) the no-pathway coverage classification after `NO_PATHWAY_MATCHED`; (3) marker-gated three-valued Source Applicability; (4) four-valued Atomic Clinical Rule classification and the extended aggregation with two new outcome states; (5) the completeness summary. ADR-0010's "every Recommendation Source … is then evaluated independently" holds whenever a pathway is matched and no pre-source stage has stopped evaluation, for every source with at least one Approved Atomic Clinical Rule bound to that pathway (I-11.9).

### 14. Historical compatibility and protection of ADR-0011

**Historical Releases**

- Artifacts stay byte-for-byte immutable, and they still parse (every new schema element is additive).
- **Semantic neutrality by construction:**
  - historical SARs are unmarked, so they stay binary;
  - historical Releases contain no classification declarations, so Explicit Answers are invisible **to clinical classification**, no conflict is reclassified, and there is no eligibility stage and no coverage classification;
  - no historical rule declares a convergent partition;
  - the multi-operand measurement change of I-3.6 is outcome-neutral for every historical Release (I-3.5);
  - input-quality validation (I-2.8) runs under every Release but is neutral for historical inputs, because inputs without `explicitAnswers` cannot trigger it.
- **Required regression evidence**, under ADR-0012 §10 criteria: running every historical Release with the old and the new engine gives equal pathway selection, Source Evaluation Outcome state, Recommendation content and attribution, and Recommendation Set. Only additive trace data may differ (applicability record, completeness summary). Explicitly:
  - the historical B1+B2 collision **still throws** `AmbiguousRuleMatchError`;
  - a historical Release with "age 30, malignancy history unanswered" **still returns** `INSUFFICIENT_INPUT`;
  - part-solid, whole nodule unconfirmed and solid component confirmed and contradicting (e.g. 7 mm against `< 6`): the Fleischner source outcome is unchanged (I-3.6);
  - a **structural regression assertion**, required by the P1 specification, pins the I-3.6 neutrality proof. It must assert, for every historical Release, that:
    - `ACR-FLEISCHNER-PARTSOLID-GTE6MM-SOLIDLT6MM-r1` is the only measurement rule with more than one operand;
    - wherever it occurs, `ACR-FLEISCHNER-PARTSOLID-LT6MM-r1` is also present, with the same source, pathway binding and whole-nodule convention, a single whole-nodule condition, and no `operandInapplicabilityPreconditions`.

    This is in addition to the old/new engine comparison above, which still covers all 14 Release artifacts.

**ADR-0011 (protected; two bounded clarifications only)**

- Every existing aggregation row stays in force verbatim, as do: the directional, explicit, governed, provenance-backed nature of non-blocking relations, the "no inference" list, evaluate-all-then-classify, and the absence of first-match semantics.
- **Clarification 1:** for the directional non-blocking check, a `NOT_ASSESSABLE` sibling counts as unresolved, exactly like `INDETERMINATE`. No new relation data is needed; the existing B1↔B2 relations cover the Q9 cases. A relation only licenses releasing the matched recommendation (§7, row 3).
- **Clarification 2:** the row "more than one definite `RECOMMENDATION` → `AmbiguousRuleMatchError`, exactly as today" gains exactly one exception: the §8 exact-set governed conflict. Non-blocking relations never take part in it (I-8.5).

**Active Release, successor Release and Candidate D**

- The active Release `rel-914444e550cbabc9` is never modified. Executed by the new engine, it gives the same results as today for every input without `explicitAnswers` (only additive trace data differs). The evidence is a re-run of the audit's 8,640-state probe.
- Each successor Release that adds r2 SARs or declarations changes results **only** where an approved decision says so (three-valued applicability; accepted Explicit Answers; the Q10 conflict; Q6 convergence; coverage; eligibility). For every input with only definite values and no missing applicability siblings, its results equal the active Release's.
- Candidate D: there are no acceptance, conflict, convergence, or coverage declarations on GR-8. The ACR and CDR-1 behaviour, episode origin, fresh safeguard, disposition-stage precedence and risk lifecycle are unchanged. Explicit Answers injected on GR-8 fields without a value stay unanswered (I-2.4); a value plus an Explicit Answer is an input-quality failure (I-2.8), as on every pathway. The UI renders no explicit-answer options on GR-8. The **deliberate and Clinical/Product-approved change** is three-valued applicability after the new marked SAR-r2 rules are approved and included in a subsequent Release (**OQ-1: Option A approved**). Example: Fleischner age 30 with other applicability facts unanswered becomes `NOT_APPLICABLE` under r2, but remains `INSUFFICIENT_INPUT` under historical unmarked r1. The Candidate-D regression suite must explicitly test both regimes and the unchanged Clinical Disposition precedence.

### 15. Versioning implication

Implementation requires a **`SCHEMA_VERSION`** bump (the new Rule Revision kind and its member vocabularies, two outcome states, the `explicitAnswers` input fact and the trace-only raw solid-component context, the SAR marker, the convergent-partition property, and the additive trace types) and an **`ENGINE_VERSION`** bump (a new classification value, new stages, the extended aggregation, the measurement-operand combination, and the completeness summary). Exact numbers are chosen in the specification. Governed changes ship in new Rule-Set Releases. The ADR-0012 §7 source gap still needs its own later bump.

## Relationship to existing ADRs

- **ADR-0010 — extended.** The outcome vocabulary goes from four to six states. The orchestration changes are listed completely in §13. "One outcome per evaluated source" and "Recommendation Set = `RECOMMENDATION` only" are unchanged.
- **ADR-0011 — clarified** by exactly the two clarifications in §14. Its rejection of a fifth state concerned a "recommendation with unresolved sibling" state only. It is not reopened: no such state is introduced here.
- **ADR-0012 — extended.**
  - §1: this ADR is the "separately governed terminal classification" decision for `CRITERION_NOT_ASSESSABLE`, `SOURCE_RECOMMENDATION_CONFLICT`, the product exclusion and the coverage classification.
  - §5/§8: three-valued Source Applicability is allowed as a governed per-revision opt-in (§4), and the three-valued principle is extended to multi-operand measurement rules (I-3.6). Unmarked SARs stay binary.
  - §6: the open `NO_PATHWAY_MATCHED` question is decided by §10 and §11, and the completeness contract gains `PARTIAL`.
  - §3 (disposition vocabulary) and §7 (source-gap reservation) are unchanged.

## Preserved, unmodified

- **ADR-0001:** recommendations are collected, never merged; the Recommendation Set holds source Recommendations only.
- **ADR-0002:** transient input; Explicit Answers are closed-vocabulary facts with no free text.
- **ADR-0003:** provenance and rationale rules; guidance is Clinical/Product-provenanced.
- **ADR-0005:** the engine has zero UI dependency.
- **ADR-0006:** all new clinical semantics are inert JSON.
- **ADR-0007:** lifecycle and immutable Releases; the Manifest `kind` vocabulary is extended additively.
- **ADR-0009:** the fixed operator vocabulary; no OR/NOT in `conditions`; no general rules engine.
- **ADR-0010:** one outcome per evaluated source; the Recommendation Set semantics; the original four states keep their meanings.
- **ADR-0011:** in full, apart from the two clarifications in §14.
- **ADR-0012:** the Clinical Disposition kind and its vocabulary (§3), the §7 source-gap reservation, the §5 bare-condition semantics, and the §6 "engine is the oracle / no `reason` parsing" rules.

## Alternatives considered

Full comparison: the #40 architecture review, [7276822981](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7276822981).

| Topic | Alternative | Why not chosen |
|---|---|---|
| Explicit answers | Sentinel values in existing fields | Numeric fields (VDT) cannot hold them. Existing `eq` conditions would turn "cannot confirm" into a contradiction (`NOT_MATCHED` → out of scope), changing Candidate C/D and historical meaning. **Rejected.** |
| | One boolean field per question | Field explosion, contradictory pairs, and no "unless" in the vocabulary. **Rejected.** |
| | UI-only states | The fact is lost from the trace (Q3/Q5/Q9/Q11). **Rejected.** |
| | Field-scoped permission | Fields are shared across GR-6/7/8, so it would change Candidate D (Q11 §8). **Rejected.** |
| | UI-only precondition for convention answers | Puts clinical validity in the UI (ADR-0012 §6); a volume-only case could reach a terminal state through a raw caller. **Rejected** (I-2.10). |
| Terminal taxonomy | One generic `NO_SOURCE_RECOMMENDATION` + subtype | Workable, but it bundles clinically distinct meanings behind one label and invites a generic "no recommendation" display (Q10/Q14 §5). **Not chosen; acceptable fallback.** |
| | Subtype of `OUTSIDE_CURRENT_RULESET_SCOPE` | That state has a fixed coverage-gap meaning (Q3). **Rejected.** |
| | `INSUFFICIENT_INPUT` + flag | That state means incomplete (ADR-0012 §2). **Rejected.** |
| | Clinical Disposition | Different concept (ADR-0012 §3). **Rejected.** |
| Applicability | Global three-valued switch | Changes historical outcomes (ADR-0012 §8/§10). **Rejected.** |
| | Release-metadata gating | Releases carry no version. **Rejected.** |
| | UI hiding of inapplicable sources | A second rule engine (ADR-0012 §6). **Rejected.** |
| Input quality | Per-source `INSUFFICIENT_INPUT` for a value-answer conflict | Leaves other sources' results current for a structurally invalid input (hardening point 4). **Rejected** in favour of the global pre-stage (I-2.3, §13). |
| Q10 conflict | Symmetric property on both ACRs | Needs new B1/B2 revisions and duplicated guidance. Heavier, with no gain. |
| | Catching `AmbiguousRuleMatchError` | Would turn arbitrary defects into "conflicts". **Rejected.** |
| | Priority or merged rule | Forbidden (ADR-0011, Q10); destroys provenance. **Rejected.** |
| Q6 | Separate common rule (tautological conditions) | Loses branch provenance and works around the schema. **Rejected.** |
| | Common rule alongside r1 | Ambiguity when the size is known. **Rejected.** |
| | ADR-0011 relation | Wrong level: relations are between rules, not operands. **Rejected.** |
| | Default branch | Forbidden (Q6 §2). **Rejected.** |
| Q12/Q13 | Navigation-only stop | No trace; ADR-0012 §8. **Rejected.** |
| | Placeholder pathways without ACRs | Gives an empty "complete" result and mixes identity with coverage. **Rejected.** |
| | Synthetic source `NOT_APPLICABLE` | Forbidden. **Rejected.** |
| Q14 | Completeness only in the workflow | Not recorded in the trace. Interim only. |
| | Combined recommendation | Forbidden (ADR-0001). **Rejected.** |
| Governance shape | Four separate Rule Revision kinds instead of one kind with four members | Semantically equivalent, but more schema and Manifest vocabulary churn, and four copies of the shared lifecycle/provenance constraint. **Rejected.** Decided: one kind, four separately discriminated members, stage-specific selection (§5). |
| ADR shape | Amending ADR-0010/0011/0012 in place | Contradicts the repository's convention of extending accepted ADRs by new ADRs (ADR-0010 → ADR-0009; ADR-0011/0012 → ADR-0010) and scatters the cross-cutting compatibility. **Rejected.** Decided: one new, cross-cutting ADR. |

## Open decisions

| ID | Kind | Status |
|---|---|---|
| **OQ-1** | Clinical/Product confirmation | **RESOLVED — Option A APPROVED.** Three-valued source applicability under governed SAR-r2 revisions also applies on GR-8 / Candidate D; historical r1 semantics and the D clinical lifecycle remain protected. |
| **OQ-2** | Clinical/Product + UI | **APPROVED by Clinical/Product (2026-12-06).** Lung-cancer screening becomes a separately selectable assessment context at entry. It leads to an early, governed product exclusion (§5.1, §10) that explains that screening findings are outside the currently implemented Colibri scope. No screening management recommendation and no synthetic source-level `NOT_APPLICABLE` are produced. The UI design and the guidance texts are approved in the specification. |
| **OQ-3** | Boundary with #42 | **Decided by hardening point 1 (§12).** No volumetry is anticipated; TSI-06 remains a named functional gap and a compliance exception until #42. |
| **OQ-4** | Follow-up decision (Clinical/Product) | **Out of scope.** Whether the existing navigation stops NPM-03 (multiple-nodule follow-up with origin No, mixed sets, disseminated pattern) migrate to `no-pathway-coverage` declarations. This ADR does not decide it; the mechanism allows it. |
| **OQ-5** | Specification (Clinical/Product texts) | **Out of scope.** The governed guidance texts for every declaration, and the workflow-owned orientation texts of I-6.5. Mandatory content for Q10 is fixed by §8. |
| **OQ-6** | Specification details | **Out of scope.** Property and type names; the exact trace shapes, including the shape of the trace-only raw solid-component context (I-2.10) and of the "pathway selection not evaluated" record (§10); whether and how the trace records not-evaluated sources structurally (I-11.9); the canonical ordering details; and the version numbers. |

## Clinical/Product hardening decision register (post-architecture-review)

| Decision | Approved result | Normative location | Source |
|---|---|---|---|
| OQ-1 | Three-valued source applicability applies to Candidate D with new SAR revisions; clinical lifecycle and historical r1 behaviour unchanged | §4, §14 | [#40 OQ-1](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359055629) |
| OQ-2 | Screening is an explicit assessment context with an early, governed product exclusion; no screening recommendation, no synthetic source `NOT_APPLICABLE` | §5.1, §10 | acceptance decision of 2026-12-06 (recorded on #40) |
| Hardening point 1 | Volume-only: visible valid S3 result, Fleischner unresolved, overall `PARTIAL`, concrete outside-Colibri next step; #42 independent | §12, I-2.10 | [#40 point 1](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359103626) |
| Hardening point 2 | No empty-source `COMPLETE` without expressly governed early terminal | §11 | [#40 point 2](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359137375) |
| Hardening point 3 | Fail-closed visible engine-error handling in rendering/dry runs **and** event handlers; no stale results; no conversion of authoring errors into clinical conflicts | §8, §11 | [#40 point 3](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359176972) |
| Hardening point 4 | At most one explicit answer per canonical descriptor; duplicates and value-answer conflicts are structured, correctable input-quality failures | §2, §11, §13 | [#40 point 4](https://github.com/stratjan/nodule_management/issues/40#issuecomment-7359198282) |

**Deferred and open after acceptance:**

- **#42:** the Fleischner volumetry contract and TSI-06 (§12).
- **OQ-4:** migration of the existing NPM-03 navigation stops.
- **OQ-5:** Clinical/Product approval of the concrete guidance and orientation texts.
- **OQ-6:** specification details on types, trace structures and versioning.
- **Specification items from the acceptance review:**
  - the typed distinction between a coverage gap and a configuration defect for a matched pathway with zero evaluated sources (I-11.7);
  - an optional marker distinguishing `NOT_ASSESSABLE` from `INDETERMINATE` in the record of tolerated unresolved siblings;
  - the structured trace record of not-evaluated sources (I-11.9).
- **#9:** the solitary subsolid follow-up pathways (Q12).

No implementation authorization is inferred from this acceptance.

## Scope boundary

This ADR does not decide: exact identifiers and Zod shapes; UI wording and layout; guidance texts; the number and grouping of new Releases; the implementation package plan (recommended order in the review: P1 foundation → P2 S3 GR-4 → P3 applicability → P4 Fleischner explicit answers → P5 Candidate A → P6 eligibility/coverage → P7 product-wide completeness); the solitary subsolid follow-up pathways (#9 roadmap); or the Fleischner volumetry contract (#42). All of these belong to later specification work, each needing its own readiness review and implementation authorization.

CONTEXT.md is updated with this ADR:
- new entries for **Explicit Answer**, **Governed Classification Declaration** (with its four members), **Governed Process Guidance**, **Evaluation Completeness**, `CRITERION_NOT_ASSESSABLE`, and `SOURCE_RECOMMENDATION_CONFLICT`;
- updates to **Source Evaluation Outcome** (six states), **Source Applicability Rule** (governed three-valued opt-in), **Rule Revision** / **Rule-Set** (fifth kind), **Recommendation Set** (the excluded-states list gains the two new states), and **Decision Execution Trace** (input-quality and eligibility stops with "pathway selection not evaluated", no-match classification, completeness summary).

No existing term's core meaning is redefined.

---

**Status: ACCEPTED (2026-12-06).** Acceptance does not authorize `/to-spec`, implementation, Rule Revisions, a Rule-Set Release or `ready-for-agent`. Each implementation package (P1–P7) needs its own specification, readiness review and implementation authorization.
