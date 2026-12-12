# Colibri Nodule Management

A web-based clinical decision-support application that reproduces a local SOP for pulmonary nodule management deterministically, transparently, and auditably. It is not an autonomous diagnostic AI system.

## Language

Terms marked **(ADR-0013 — accepted, not yet implemented)** describe the accepted target architecture. They do not exist in the engine, the schema, the guided UI or the Active Rule-Set Release until a separately authorized work package implements them. Everything else describes the current, implemented model.

### Core clinical model

**Clinical Input State**:
All currently known findings, nodule characteristics, and context (including prior imaging measurements such as size or volume change) entered through the current decision wizard for the evaluation being performed. Transient structured input, not a patient record — carries no patient identity and is not persisted as a case.
_Avoid_: Patient record, session, case, Case State

**Clinical Pathway**:
A named clinical area within a Rule-Set (e.g. solid nodule follow-up, growth/VDT assessment, Lung-RADS screening) that groups the Gating Rules, Source Applicability Rules, and Atomic Clinical Rules relevant to that area.
_Avoid_: Domain, clinical domain, bounded domain, module

**Gating Rule**:
A rule that determines which Clinical Pathway(s) or special context applies to a Clinical Input State (e.g. incidental finding vs. lung cancer screening, benign morphology early exit), evaluated before any source-specific rule evaluation. Distinct from a Source Applicability Rule, which gates one specific Recommendation Source rather than the Clinical Pathway itself.
_Avoid_: Applicability check, filter

**Source Applicability Rule**:
A rule that determines whether one specific Recommendation Source applies to a Clinical Input State that has already passed the Clinical Pathway's Gating Rule(s) — evaluated per Recommendation Source, before that source's Atomic Clinical Rule(s). Unlike an Atomic Clinical Rule, a match produces no Recommendation, only an applicability determination; a non-match yields a `NOT_APPLICABLE` Source Evaluation Outcome. Governed identically to other clinical logic: stable identity, authored as a Rule Revision with an explicit Approval Status, carries Provenance, schema-validated, and included in a Rule-Set Release only once Approved — never stored as ungoverned source metadata, since it directly changes evaluation outcomes.
**(ADR-0013 — accepted, not yet implemented):** a new Source Applicability Rule revision may carry a governed marker that requests three-valued classification. A known contradicting fact then gives `NOT_APPLICABLE` even while sibling applicability facts are unanswered; no contradiction with something unanswered gives `INSUFFICIENT_INPUT`. Unmarked revisions, including every revision in every existing Release, keep the binary semantics. Explicit Answers are never consumed at this level.
_Avoid_: Eligibility check, source metadata, applicability check (ambiguous with Gating Rule)

**Atomic Clinical Rule**:
The smallest unit of clinical logic: a condition over Clinical Input State, scoped to exactly one Recommendation Source, that produces one Recommendation when matched. Two sources disagreeing means two separate Atomic Clinical Rules in the same Clinical Pathway, not one rule with conflicting provenance. Has a stable identity that persists across Rule Revisions.
_Avoid_: Rule (when source scope matters), decision rule

**Clinical Disposition Rule**:
A governed rule bound to exactly one Clinical Pathway whose AND-only conditions (the same fixed condition vocabulary as every other rule) record a clinician's own terminal decision on that pathway (ADR-0012). It is not a Gating Rule (it never decides which Clinical Pathway applies) and not an Atomic Clinical Rule (it has no Recommendation Source). Evaluated after the Clinical Pathway is matched and before any Source Applicability Rule; governed like every other rule (stable identity, Rule Revisions, Approval Status, Provenance citing the authorizing Clinical/Product decision, never a Source Guideline).

**Clinical Disposition**:
The recorded terminal clinician-directed decision produced when exactly one Clinical Disposition Rule matches (e.g. "no further routine nodule surveillance planned"). Ends evaluation before any Recommendation Source is evaluated; it is not a Recommendation, never enters the Recommendation Set, is never attributed to a Recommendation Source, and is never rendered as a source's `NOT_APPLICABLE` or "no routine follow-up". Carried in the Decision Execution Trace.
_Avoid_: Clinician recommendation, clinician source

**Clinical Endpoint**:
A terminal recommendation category an Atomic Clinical Rule's action resolves to (e.g. no further surveillance, CT surveillance, PET-CT, biopsy, surgical/local treatment, multidisciplinary review).
_Avoid_: Outcome, result

**Recommendation**:
The single-source output of one Atomic Clinical Rule matching: the Recommendation Source and its version, the matched rule ID, applicability conditions, the resulting Clinical Endpoint/action, interval or threshold where applicable, Rationale, Provenance, and any uncertainty or applicability limitations. Never merged with another source's Recommendation.
_Avoid_: Result, answer, output

**Recommendation Set**:
The full collection of Recommendations produced for one Clinical Input State evaluation — one per Recommendation Source whose Source Evaluation Outcome is `RECOMMENDATION` — presented together rather than reconciled into a single answer. Never includes `NOT_APPLICABLE`, `OUTSIDE_CURRENT_RULESET_SCOPE`, or `INSUFFICIENT_INPUT` entries (nor, under ADR-0013, `CRITERION_NOT_ASSESSABLE` or `SOURCE_RECOMMENDATION_CONFLICT` entries); those are Source Evaluation Outcomes, carried alongside the Recommendation Set in the Decision Execution Trace, not folded into it. Carried inside the Decision Execution Trace.
_Avoid_: Merged recommendation, consensus recommendation, final recommendation

**Source Evaluation Outcome**:
The result of evaluating one Recommendation Source against a Clinical Input State that has already passed the Clinical Pathway's Gating Rule(s): exactly one of `RECOMMENDATION` (an Approved Atomic Clinical Rule matched — carries the Recommendation), `NOT_APPLICABLE` (that source's Source Applicability Rule did not match), `OUTSIDE_CURRENT_RULESET_SCOPE` (the source is applicable and sufficient input exists, but no Approved Atomic Clinical Rule in the Active Rule-Set Release covers this input), or `INSUFFICIENT_INPUT` (required source-specific input for applicability or rule-matching is missing). When source evaluation occurs, each evaluated Recommendation Source produces exactly one Source Evaluation Outcome (ADR-0010), carried in the Decision Execution Trace regardless of which state it is — a non-`RECOMMENDATION` outcome is never silently omitted. A terminal Clinical Disposition (ADR-0012) ends the evaluation before any Recommendation Source is evaluated; that evaluation then has no Source Evaluation Outcome, and none is fabricated — the Clinical Disposition is not itself a Source Evaluation Outcome.
**(ADR-0013 — accepted, not yet implemented):** the vocabulary grows from four to six states by adding `CRITERION_NOT_ASSESSABLE` and `SOURCE_RECOMMENDATION_CONFLICT`. Both are complete terminal states, and neither enters the Recommendation Set. Exactly one outcome per evaluated source still holds. The reserved scientific/source-gap meaning (ADR-0012 §7) stays a separate, future state.
_Avoid_: Result, status (ambiguous with Approval Status), applicability (bare, ambiguous with Source Applicability Rule)

**Recommendation Source**:
The authority a given Recommendation is attributed to: either a Source Guideline or the Local SOP itself, on equal footing. When the Local SOP explicitly overrides or selects between Source Guidelines, that override is itself a Recommendation Source with its own Atomic Clinical Rule and provenance, not a silent merge.
_Avoid_: Reference, authority

**Source Guideline**:
An external evidence-based guideline or risk model the Local SOP integrates (e.g. German S3 lung cancer guideline, Fleischner Society, BTS pulmonary nodule guideline, Brock model, Herder model, Lung-RADS/V-Lung-RADS). Identified with a version where the guideline itself is versioned.
_Avoid_: Guideline (ambiguous with Local SOP), source

### Explicit answers, governed declarations & completeness (ADR-0013 — accepted, not yet implemented)

**Explicit Answer**:
A clinician's deliberate answer to a question **without supplying a value**, drawn from a closed vocabulary (initially `cannot-determine`, `cannot-confirm`, `cannot-assess`, `not-available`, and `convention-not-satisfied` for measurement conventions). It is an answer, not an absence, and is carried as its own fact in the Clinical Input State. It never shares an input with a value, and it is never converted into `false`, zero or a default. At most one Explicit Answer exists per input. A duplicate, or a value plus an Explicit Answer for the same input, is an input-quality failure: evaluation stops and no current clinical result is produced until it is corrected. A measurement-convention answer qualifies an existing raw measurement and is accepted only when that measurement is present.
_Avoid_: Unknown, not provided, sentinel value

**Unanswered Input**:
An input with neither a value nor an Explicit Answer. While it could still change a governed decision, it keeps that decision incomplete (`INSUFFICIENT_INPUT`). An Explicit Answer that no acceptance permits is treated as unanswered.
_Avoid_: Unknown, missing answer (when an Explicit Answer was given)

**Not Assessable Criterion**:
An Atomic Clinical Rule condition or measurement operand whose input carries an Explicit Answer that an Explicit Answer Acceptance permits for that pathway, source and input. Unanswered input outranks it: a still-unanswered, decision-relevant input keeps the rule incomplete. A known contradiction outranks both. It is never a contradiction itself. An operand that a governed operand-inapplicability precondition excuses stays excused, even if an Explicit Answer exists for it.
_Avoid_: False, not met, unknown

**Governed Classification Declaration**:
The fifth governed Rule Revision kind. It is inert, Approved, Clinical/Product-provenanced content (never a Source Guideline citation), with a closed set of members: Product Eligibility Exclusion, Explicit Answer Acceptance, Recognized Source Conflict and No-Pathway Coverage. Each member is consumed by exactly one evaluation stage. A declaration is never a Recommendation, never enters the Recommendation Set, and is never a Clinical Disposition.
_Avoid_: Override, exception rule, config flag

**Product Eligibility Exclusion**:
A Governed Classification Declaration evaluated before any Clinical Pathway Gate. When it matches, evaluation ends with an explained exclusion at product level (initially the lung-cancer screening context: screening findings are outside the currently implemented scope). No pathway, disposition or source is evaluated, and no source `NOT_APPLICABLE` is fabricated. Distinct from Source Applicability, which excludes one source only.
_Avoid_: Global applicability, screening recommendation

**Explicit Answer Acceptance**:
A Governed Classification Declaration bound to exactly one Clinical Pathway and one Recommendation Source. It lists which Explicit Answers are permitted for which input there. Permission is never field-wide, and without an acceptance an Explicit Answer counts as unanswered.
_Avoid_: Unknown option, field-level permission

**Recognized Source Conflict**:
A Governed Classification Declaration that names an exact, revision-pinned set of Atomic Clinical Rules of one source on one pathway (the complete set of that source's rules there), whose simultaneous definite matches have incompatible endpoints and no governed priority. Only this exact set yields `SOURCE_RECOMMENDATION_CONFLICT`. Every other multiple match stays a Rule-Set authoring defect.
_Avoid_: Ambiguity (for the governed case), tie-break, priority

**No-Pathway Coverage**:
A Governed Classification Declaration evaluated only after a definite no-pathway match. It classifies the no-match as a known coverage gap (initially: pathway not yet implemented) with governed orientation. It creates no Source Evaluation Outcome and never changes pathway selection.
_Avoid_: Not applicable, placeholder pathway

**Governed Process Guidance**:
Clinical/Product-governed next-step orientation carried by a Governed Classification Declaration and shown with the terminal state it produces. It is never attributed to a Recommendation Source, never invents an interval, risk category or management action, and is never a Recommendation or a Clinical Disposition.
_Avoid_: Recommendation, advice from the guideline

**Evaluated Source**:
A Recommendation Source for which an evaluation produced a Source Evaluation Outcome. A source with no Approved Atomic Clinical Rule on the matched pathway is not evaluated. A not-evaluated source is never presented as `NOT_APPLICABLE`, as "no recommendation", or as checked.
_Avoid_: Relevant source, applicable source (when evaluation is meant)

**Evaluation Completeness**:
The deterministic overall status of one evaluation, recorded in the Decision Execution Trace and computed by the engine only:
- `COMPLETE`: a governed early terminal (product exclusion, classified no-match, Clinical Disposition), or at least one Evaluated Source with every Evaluated Source in a terminal state;
- `PARTIAL`: some sources are terminal and some are `INSUFFICIENT_INPUT`;
- `INCOMPLETE`: a stage is unresolved, the input failed input-quality validation, no source is terminal, or a pathway matched with zero Evaluated Sources;
- `UNCLASSIFIED_NO_MATCH`: a no-match with no coverage classification.

It is the guided-path completeness contract: only `COMPLETE` is a completed guided path. `PARTIAL` results stay visible per source, labelled as partial. Workflow and UI read this status and never re-derive it.
_Avoid_: Guided completeness (as a separate concept), done, finished

**`CRITERION_NOT_ASSESSABLE`**:
A Source Evaluation Outcome. The source applies, but no recommendation can be selected, because a required criterion is a Not Assessable Criterion and no decision-relevant input is still unanswered. It names each not-assessable criterion and its Explicit Answer. It is a complete terminal state, never `INSUFFICIENT_INPUT`, `NOT_APPLICABLE` or `OUTSIDE_CURRENT_RULESET_SCOPE`, and it carries no Recommendation.
_Avoid_: Unknown result, insufficient input

**`SOURCE_RECOMMENDATION_CONFLICT`**:
A Source Evaluation Outcome produced only by a matching Recognized Source Conflict declaration. Every matched criterion is kept with its own provenance and consumed input values, and the incompatible candidate endpoints are shown without automatic selection, together with mandatory Governed Process Guidance. No candidate endpoint enters the Recommendation Set.
_Avoid_: Ambiguous match, both recommended

### Local SOP & provenance

**Local SOP**:
The institutional standard operating procedure that integrates multiple Source Guidelines for this application's clinical domain. Acts as a Recommendation Source in its own right and is the initial scientific source of truth. Kept as a local, gitignored development artifact, not committed to the public repository. Exists as a sequence of Local SOP Versions rather than one fixed document.
_Avoid_: SOP guideline, protocol

**Local SOP Version**:
A versioned revision of the Local SOP document. A new Local SOP Version is a trigger for identifying affected Atomic Clinical Rules and authoring new Rule Revisions for them; a prior Local SOP Version is never edited in place.
_Avoid_: SOP update, new SOP

**Provenance**:
The identity and exact locator of the original-language source substantiating a Recommendation (via its Atomic Clinical Rule) — source document identity, version/publication date, original language, source type, and locator (section, recommendation number, table, figure, page). Remains authoritative for verification regardless of any English rendering. An original-language excerpt may optionally be attached but is never required, and must never be a copyrighted/internal text copied into the public repository or production package.
_Avoid_: Citation, reference (when meaning provenance specifically), source excerpt (as if required)

**Rationale**:
The authored, versioned English clinical explanation for a Recommendation, derived from its Provenance source at authoring time and linked to it explicitly. Application content, not a replacement for the source, and never produced by runtime translation.
_Avoid_: Translation, source text, explanation (when meaning provenance specifically)

### Rule lifecycle & release governance

**Rule Revision**:
A specific content version of an Atomic Clinical Rule, Gating Rule, Source Applicability Rule, or Clinical Disposition Rule — and, under ADR-0013 (accepted, not yet implemented), of a Governed Classification Declaration. New content for an existing rule is always authored as a new Rule Revision, never an edit in place, and carries its own Approval Status.
_Avoid_: Rule version, rule update

**Approval Status**:
The lifecycle state of a Rule Revision: *Draft* (authored, not yet asserted ready), *Approved* (an explicit, recorded approval event — who, when — asserts clinical authority; schema validity and passing tests are prerequisites, never substitutes, for this event), *Superseded* (an Approved revision replaced by a newer Approved revision of the same rule), or *Rejected* (a Draft explicitly declined rather than approved). The same person may author and approve in v1, but the approval event must always be explicit, never implied by authorship.
_Avoid_: Review status, sign-off

**Rule-Set**:
The versioned collection of Gating Rules, Source Applicability Rules, Atomic Clinical Rules, and Clinical Disposition Rules across all Clinical Pathways — plus, under ADR-0013 (accepted, not yet implemented), Governed Classification Declarations.
_Avoid_: Rule package, clinical rule package

**Rule-Set Release**:
An immutable, content-addressable, versioned artifact assembled only from Approved Rule Revisions across Clinical Pathways at a point in time. Never mutated after publication — a later change always produces a new Release. Triggered either by a new Local SOP Version, or by an authoring/implementation-error correction to an already-Approved Rule Revision that fails to faithfully reproduce the current, unchanged Local SOP Version. A change in actual clinical policy or interpretation must originate from a new Local SOP Version, never from a same-version correction.
_Avoid_: Rule-set version (as if mutable), build, deploy

**Active Rule-Set Release**:
The single Rule-Set Release currently designated as in effect for the running application. Promoting a Release to Active is an explicit governance event, distinct from publishing the Release itself. The running application evaluates against the Active Rule-Set Release only; there is no runtime selection of historical releases in v1.
_Avoid_: Current version, latest release

**Release Manifest**:
The record accompanying a Rule-Set Release listing exactly which Rule Revisions (and their approval events) it contains, and which Local SOP Version(s) motivated it where applicable.
_Avoid_: Changelog, release notes

**Decision Execution Trace**:
The structured, reproducible record the deterministic engine produces for one evaluation: the exact Active Rule-Set Release used, normalized Clinical Input State, the applicable Clinical Pathway, the Clinical Disposition stage evaluation where the pathway has Clinical Disposition Rules, the Source Evaluation Outcome for every Recommendation Source in the Active Rule-Set Release (including matched rule IDs and measurement basis/discordance where applicable) unless the Clinical Disposition stage terminated evaluation first (a matched Clinical Disposition, or disposition-stage `INSUFFICIENT_INPUT`; ADR-0012), the resulting Recommendation Set, and engine/schema version. **(ADR-0013 — accepted, not yet implemented):** the trace also records:
- the input-quality, product-eligibility and no-pathway-coverage stages where they apply;
- "pathway selection not evaluated" when evaluation stopped before the gates (never shown as a no-match);
- the structured applicability record per source;
- the Explicit Answers consumed;
- the Evaluation Completeness status.

Ephemeral unless explicitly exported; generated without assuming server-side persistence. Distinct from the Clinical Knowledge Governance Audit, which audits how the knowledge base itself changed, not one evaluation.
_Avoid_: Audit log, decision log, result trace

**Clinical Knowledge Governance Audit**:
The audit trail for how clinical knowledge changed over time: git history, GitHub Issues/PRs/reviews, ADRs, Rule-Set Releases, Release Manifests, and clinical fixture/test history. Exists even though the application itself is a stateless, backend-free PWA — a static application does not mean no audit trail, it means no server-side patient/session audit log.
_Avoid_: Audit log (ambiguous with Decision Execution Trace), compliance log

### Testing

**Golden Clinical Case**:
A human-reviewed fixture pairing a Clinical Input State with its expected Recommendation Set, used as a clinical regression contract. The expected outcome must be authored or reviewed by a human; an implementation agent must never invent the expected answer and use it as test truth. The **Golden Clinical Corpus** is the full collection of Golden Clinical Cases, spanning boundary cases, applicability/exit cases, missing-information cases, source-specific recommendation cases, deliberate multi-guideline divergence cases, and regression cases.
_Avoid_: Test case (when meaning a clinically-reviewed fixture specifically), example
