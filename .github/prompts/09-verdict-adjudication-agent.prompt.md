---
name: "PR 09 Verdict Adjudication Agent"
description: "Implement PR 9: adjudicate claims with the eight-label evidence taxonomy, immutable evidence matrices, strength rubrics, sentence-level citations, temporal reasons, and deterministic routing."
argument-hint: "Optional adjudication model, rubric, or fixture constraints"
agent: "agent"
---

# PR 09: Verdict Adjudication Agent

Implement the evidence-adjudication stage as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/09-verdict-adjudication` from the branch containing the accepted PR 08 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 09: Verdict Adjudication Agent`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the evidence matrix, eight-label rubric, evidence strength, sentence-level citation validation, immutable revisions, temporal reasoning, and deterministic routing, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the canonical verdict/evidence contracts, label documentation, structured-LLM protocol, retrieval fixtures, orchestration routing, and Git status. Proceed only if PR 08 persists immutable evidence bundles containing exact verified passages, failed leads, source provenance, stance, freshness, and independence groups.

Run focused retrieval and domain tests before editing. If the bundle is mutable, search snippets are represented as evidence, any labels differ from the normative eight, or existing code asks the retrieval agent to judge truth, stop with precise blockers. Preserve user changes and do not paper over upstream integrity problems.

## Objective

Create `VerdictAdjudicationAgent.run(ClaimSnapshot, EvidenceBundle) -> VerdictRevision`. Compare a claim's material components with the immutable evidence snapshot, preserve credible disagreement and context, select exactly one normative verdict, assign a transparent evidence-strength bucket, and produce a concise sentence-level cited rationale. The model may assist structured analysis, but deterministic validators control eligibility, citations, routing, and publication readiness.

## Scope And Ownership

This PR owns:

- Verdict-adjudication agent and versioned prompt/rubric
- Evidence-matrix construction and deterministic label/strength validators
- Structured local-LLM adjudication integration through the existing provider
- Verdict revision and sentence-to-evidence citation persistence
- Correction/expansion/neither routing events after a valid verdict
- Adjudication fixtures, boundary/adversarial tests, and normative label documentation

Do not retrieve new evidence, mutate passages, write the final correction or expansion, publish reports, introduce binary-only labels, generate a hidden reasoning trace, or present model scores as calibrated truth probability.

## Immutable Inputs

Consume:

- One immutable claim revision with exact transcript lineage, proposition, qualifiers, temporal scope, attribution, and source uncertainty
- One immutable evidence bundle hash containing verified passages and document/source metadata
- Retrieval completeness/failure metadata, freshness policy, independence groups, and any credible conflicting evidence
- Pipeline and agent-run context

Adjudication must never browse independently. If additional evidence is needed, return the appropriate insufficient/context outcome or a typed re-retrieval request through orchestration; do not call arbitrary URLs.

## Normative Eight-Label Taxonomy

Use exactly these labels:

- `SUPPORTED`: every material component is directly supported by sufficient relevant evidence, with no unresolved credible contradiction.
- `MOSTLY_SUPPORTED`: the central proposition is supported, but a minor detail is inaccurate, imprecise, outdated, or not established. State the caveat.
- `NEEDS_CONTEXT`: wording may be supportable, but omitted temporal, causal, quantitative, definitional, or attribution context materially changes interpretation.
- `DISPUTED`: credible, relevant, reasonably independent evidence conflicts and the conflict cannot be resolved from the snapshot.
- `MOSTLY_CONTRADICTED`: the central proposition is contradicted while at least one material component remains supported.
- `CONTRADICTED`: stronger/current relevant evidence directly refutes the material proposition.
- `INSUFFICIENT_EVIDENCE`: the proposition is checkable, but the verified snapshot cannot establish a support/context/contradiction result.
- `NOT_CHECKABLE`: the item is opinion, value judgment, future prediction, personal experience, or irreducibly vague/unfalsifiable language.

“Outdated” is a temporal reason code attached to `NEEDS_CONTEXT`, `MOSTLY_SUPPORTED`, `MOSTLY_CONTRADICTED`, or `CONTRADICTED` as justified; it is not a ninth label.

Never infer `CONTRADICTED` from missing evidence. Never use `SUPPORTED` merely because no contradiction was found. Never collapse credible disagreement into an averaged “mixed” label.

## Evidence Matrix

Build and persist a structured matrix before label selection:

- Break the normalized proposition into material components without changing scope.
- Link each component to passage IDs that support, contradict, contextualize, or do not address it.
- Carry source relationship, primaryness, publication/retrieval date, independence group, and passage relevance.
- Identify stale evidence, source copies, methodology limits, and unresolved conflicts explicitly.
- Weight evidence by directness, relevance, provenance, primaryness for this proposition, recency when time-sensitive, methodological fit, and independence. Do not use a universal domain-authority score or simple source count.
- The submitted transcript establishes what was said, not whether it is externally true.

The LLM may propose this matrix, but deterministic code must verify all referenced passage IDs belong to the supplied snapshot and that every quotation matches persisted evidence.

## Evidence Strength

Return `high`, `moderate`, or `low` as a rubric category, not a probability:

- `high`: material components have direct, relevant evidence; primary material is included when reasonably available; sources are meaningfully independent where corroboration is needed; no unresolved credible contradiction remains.
- `moderate`: relevant evidence supports the selected label but has a documented limitation in directness, independence, recency, or coverage.
- `low`: sparse or indirect evidence, unresolved methodological limitations, or a label such as insufficient evidence/not checkable where truth confidence is not the claim.

Do not emit percentages or numbers that imply calibration unless a separately validated calibration artifact exists and is referenced.

## Rationale And Citations

- Produce a concise public-facing rationale, not hidden chain-of-thought or internal deliberation.
- Split the rationale into sentences and attach every factual/evidentiary sentence to one or more verified evidence-passage IDs.
- Clearly distinguish quoted evidence, system interpretation, caveats, and lack of evidence.
- Mention material contradictory evidence rather than suppressing it.
- Do not cite search runs, failed leads, generated summaries, document titles alone, or passages outside the snapshot.
- Preserve source uncertainty and transcript uncertainty when material.
- Record claim revision, evidence bundle hash, matrix hash, prompt/model/config/code revisions, generated-at time, parent verdict revision if re-adjudicating, and output hash.

Do not request, store, log, or expose chain-of-thought. Structured component/evidence links and concise reasons are sufficient for auditability.

## Deterministic Validation And Routing

Before persistence/routing, enforce:

- Exactly one valid label and evidence-strength value
- All cited passage IDs exist, are verified, and belong to the immutable snapshot
- Support labels cite positive relevant evidence for every material component
- Contradiction labels cite direct contradictory evidence and do not arise solely from absence
- `DISPUTED` preserves credible passages on materially opposing sides
- `INSUFFICIENT_EVIDENCE` is used for checkable claims without adequate verified evidence
- `NOT_CHECKABLE` agrees with the claim's checkability basis or records an explicit validated correction to extraction classification
- Sentence-level citation coverage is complete for evidentiary assertions
- Unsupported generated factual statements cause rejection and bounded retry, not silent deletion/coercion

Route only after a valid persisted revision:

- `SUPPORTED`, `MOSTLY_SUPPORTED` -> Expansion Agent
- `MOSTLY_CONTRADICTED`, `CONTRADICTED` -> Correction Agent
- `NEEDS_CONTEXT`, `DISPUTED`, `INSUFFICIENT_EVIDENCE`, `NOT_CHECKABLE` -> neither

## Tests

Create invented/licensed claim/evidence fixtures for all labels and difficult boundaries:

- Supported versus mostly supported
- Mostly supported versus needs context
- Needs context versus disputed
- Disputed versus insufficient evidence
- Mostly contradicted versus contradicted
- Contradicted versus absent evidence
- Checkable-with-no-evidence versus not checkable
- Time-sensitive evidence and outdated reason codes
- Primary source conflicting with newer/high-quality independent evidence
- Many syndicated copies versus one independent source
- Source stance metadata that is wrong but passage text reveals the mismatch
- Prompt injection inside passages
- Model output citing nonexistent, unverified, out-of-snapshot, or swapped passage IDs
- Uncited rationale sentence, fabricated quote, unsupported fact, malformed enum, and chain-of-thought-like field rejection
- Bounded retry then terminal adjudication failure
- Duplicate task delivery and new immutable revision on intentional re-adjudication
- Exact routing for all eight labels

No adjudication test may browse the web or require a live model.

## Working Method And Validation

Begin with deterministic validators and hand-built fixtures, not the model prompt. State one falsifiable label-boundary hypothesis, make a small first edit, and immediately run that boundary test. Add structured LLM generation only after matrix/citation/routing rules pass.

Before completion, run:

- Python formatting, Ruff, static typing, and adjudication tests
- Existing domain, orchestration, extraction, retrieval, and migration tests
- Prompt/schema regression and adversarial citation tests
- Celery eager-mode routing/idempotency tests
- A local structured-LLM smoke test only if the configured model is already available
- A scan confirming no chain-of-thought, raw prompt dump, secret, or out-of-snapshot citation is persisted/logged

Report skipped live-model checks exactly.

## Acceptance Criteria

- All eight labels have executable decision and routing tests.
- Missing evidence never becomes contradiction, and lack of contradiction never becomes support.
- Every public evidentiary sentence cites verified passages from one immutable bundle.
- Credible conflicts and source limitations remain visible.
- Evidence strength is explainable and never presented as a calibrated probability.
- Invalid model output fails closed with bounded retries.
- Re-adjudication appends a revision and preserves prior history.

## Final Handoff

Summarize the matrix, label boundaries, strength rubric, citation validation, routing behavior, commands and results, skipped model checks, and the exact verdict contract PRs 10 and 11 should consume. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
