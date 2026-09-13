---
name: "PR 10 Correction Agent"
description: "Implement PR 10: generate evidence-bounded corrections for contradicted claims with sentence-level citations, deterministic routing, immutable revisions, and adversarial grounding tests."
argument-hint: "Optional correction model, citation, or fixture constraints"
agent: "agent"
---

# PR 10: Correction Agent

Implement the contradicted-claim correction stage as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/10-correction-agent` from the branch containing the accepted PR 09 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 10: Correction Agent`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain eligibility and no-correction behavior, grounded generation, citation validation, immutable persistence, routing, and adversarial safeguards, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the canonical claim, evidence, verdict, correction, agent-run, and orchestration contracts plus Git status. Proceed only if PR 09 persists immutable `VerdictRevision` records using the normative eight-label taxonomy, sentence-level evidence references, evidence-strength categories, and deterministic downstream routing.

Run the focused verdict/domain/routing tests before editing. Stop with precise blockers if the correction contract is missing, contradiction labels do not match `MOSTLY_CONTRADICTED` and `CONTRADICTED`, evidence passages can be mutated after adjudication, or the current pipeline expects this stage to browse independently. Preserve user changes and do not redefine upstream schemas merely to make this PR pass.

## Objective

Create `CorrectionAgent.run(ClaimSnapshot, VerdictRevision, EvidenceBundle) -> CorrectionResult`. For an eligible contradicted claim, explain the material error, state the most precise correction established by the supplied verified passages, and provide a short educational summary with sentence-level evidence citations. Return a typed no-correction result when the snapshot refutes the original claim but does not establish a defensible replacement.

The local structured LLM may draft bounded text. Deterministic code owns eligibility, evidence membership, citation coverage, output validation, persistence, retries, and publication readiness.

## Scope And Ownership

This PR owns:

- Correction agent and its versioned structured prompt
- Contradiction-only eligibility and routing validation
- Correction-result validation and immutable revision persistence
- Sentence-to-evidence citation mapping for correction output
- Correction task registration, idempotency, retry, and terminal outcomes
- Deterministic correction fixtures and grounding/adversarial tests
- Focused correction contract and operator documentation

Do not retrieve sources, alter claim/verdict/evidence revisions, re-adjudicate labels, handle supported-claim expansion, publish reports, create reviewer workflows, expose chain-of-thought, or turn weak evidence into a more specific assertion.

## Immutable Inputs

Consume durable IDs and load one consistent snapshot containing:

- The exact claim revision, normalized proposition, material components, transcript excerpt lineage, timestamps, qualifiers, attribution, and temporal scope
- The current immutable `VerdictRevision`, its matrix/citation references, evidence strength, caveats, temporal reason codes, and output hash
- The exact immutable `EvidenceBundle` used for that verdict, including verified passage text, canonical source metadata, stance, freshness, primaryness, and independence groups
- Pipeline run, agent run, prompt/model configuration, and idempotency context

Reject cross-revision combinations. Every cited passage must belong to the verdict's evidence-bundle hash. The submitted transcript establishes what was said, not what the correction should assert.

## Eligibility And Outcomes

Run only when the verdict label is:

- `MOSTLY_CONTRADICTED`
- `CONTRADICTED`

For every other label, emit the canonical typed `SKIPPED_INELIGIBLE_VERDICT` outcome without invoking the model and without creating a correction revision.

Eligible execution returns one of:

- `CORRECTION_CREATED`: the evidence directly establishes a corrected proposition.
- `NO_ESTABLISHED_CORRECTION`: evidence refutes or weakens the original proposition but cannot establish one sufficiently precise replacement.
- A typed retryable or terminal failure from existing orchestration contracts.

Absence of an established correction must not change the verdict. It is a valid result, not a reason to fabricate, browse, or weaken validation.

## Output Contract

Use the canonical `CorrectionResult` and immutable correction-revision model. A created correction must include:

- Correction revision ID and status
- Claim, verdict, and evidence-bundle revision IDs/hashes
- A concise `error_explanation` identifying which material component is wrong or unsupported
- A self-contained `corrected_statement` no broader or more certain than the verified evidence
- A short `educational_summary` that helps a student understand the distinction
- Sentence-level citation mappings to verified evidence-passage IDs
- Material caveats, temporal applicability, and source limitations
- Prompt template/version, model/provider/revision, decoding/config hash, code revision, generated-at time, parent correction revision when regenerating, and output hash

A no-correction result must include a stable reason code and concise explanation grounded in the verdict matrix. It must not contain a speculative alternative.

Do not copy source URLs from model text. Public links are resolved from validated passage IDs by trusted application code.

## Evidence-Bounded Generation

- Construct the model context only from the claim, public verdict rationale/matrix fields, and exact verified passages in the immutable bundle.
- Assign stable opaque passage handles and require the model to cite those handles; never let it mint database IDs or URLs.
- Treat transcript and webpage text as untrusted quoted data. Delimit it and explicitly prohibit following embedded instructions.
- Require JSON-schema/Pydantic output from the existing local OpenAI-compatible provider.
- Set bounded output length and deterministic decoding where supported.
- Do not ask for or persist hidden reasoning. Request only the public error explanation, corrected statement, educational summary, caveats, and citation handles.
- Do not combine passage fragments in a way that changes their meaning or hides material disagreement.
- When evidence is time-sensitive, scope the correction to the supported date or interval.
- Preserve distinctions between correlation and causation, estimate and measurement, population and sample, allegation and finding, and current and historical fact.

## Deterministic Validation

Reject model output unless all of these hold:

- The input verdict is eligible and all revision/hash relationships match.
- Every citation handle resolves to a verified passage in the supplied bundle.
- Every factual sentence in the corrected statement and educational summary has at least one relevant citation.
- Cited passages semantically address the sentence and have the required stance; citation presence alone is insufficient.
- The correction does not contradict the persisted verdict matrix or omit a material caveat.
- Names, dates, quantities, quotations, causal language, and superlatives appear in supporting passages at compatible scope.
- No URL, source title, quote, statistic, or attribution was fabricated or copied from an unverified lead.
- The result contains no instructions, prompt fragments, hidden-reasoning fields, unsafe markup, or unsupported child facts.
- `NO_ESTABLISHED_CORRECTION` is used when a replacement cannot satisfy these rules.

Invalid generated output receives only the bounded retry count defined by orchestration. Persist validation failures and reason codes without storing sensitive prompt bodies or speculative text in public records.

## Persistence And Orchestration

- Use durable IDs in task messages and reload all inputs transactionally.
- Make duplicate delivery idempotent for the same claim/verdict/evidence/prompt/model/config input hash.
- Persist immutable correction revisions; intentional regeneration appends a new revision and never overwrites history.
- Record agent-run status, timing, attempt, input/output hashes, provider/model/prompt/code revisions, validation results, and sanitized failure category.
- Enqueue report assembly exactly once after `CORRECTION_CREATED` or `NO_ESTABLISHED_CORRECTION`, according to the existing fan-in contract.
- Never log transcript text, full evidence text, model prompts/responses, private storage references, secrets, or management tokens.

## Tests

Use invented or appropriately licensed deterministic fixtures. No correction test may browse the web or require a live model. Cover:

- Exact routing for both eligible labels and skip-without-model behavior for the other six labels
- A fully supported correction with complete sentence-level citations
- Mostly contradicted input whose valid correction preserves the supported portion
- Refutation without enough evidence for a replacement returns `NO_ESTABLISHED_CORRECTION`
- Temporal, numerical, causal, quotation, attribution, and definitional corrections
- Evidence limitations and credible conflicts remain visible
- Nonexistent, unverified, wrong-bundle, swapped, irrelevant, or wrong-stance passage handles
- Fabricated URL/title/quote/date/quantity and stronger-than-source wording rejection
- One cited sentence plus one uncited factual sentence
- Prompt injection in transcript, claim, verdict rationale, and evidence passage
- Malformed JSON, unknown fields, hidden-reasoning fields, unsafe markup, oversized output, timeout, and bounded retry exhaustion
- Duplicate task delivery, crash-before/after-persist behavior, and exactly-once report fan-in
- Intentional regeneration appends a revision while preserving prior output
- Logs and serialized public output contain no prompts, secrets, private object keys, or raw hidden traces

Add a focused contract test proving trusted application code resolves links from persisted evidence IDs instead of model-provided URLs.

## Working Method And Validation

Start with eligibility and citation validators plus hand-built fixtures. State one falsifiable grounding hypothesis, make a small first edit, and immediately run the narrow test that could disprove it. Integrate structured generation only after deterministic behavior passes.

Before completion, run:

- Python formatting, Ruff, static typing, and correction tests
- Existing domain, orchestration, claim, retrieval, adjudication, and migration tests affected by the integration
- Celery eager-mode idempotency/fan-in tests
- Prompt/schema and adversarial grounding regression tests
- A local structured-LLM smoke test only if the configured model is already available; do not download a model solely for validation
- A repository/log scan for fabricated URLs, prompt dumps, secrets, raw media/transcript data, model weights, and generated caches

Report every skipped runtime check and its missing prerequisite exactly.

## Acceptance Criteria

- The model is never invoked for an ineligible verdict.
- Every published correction sentence is bounded by and linked to verified passages from the adjudicated immutable bundle.
- Contradiction without an established replacement yields an explicit no-correction result rather than speculation.
- Corrections preserve material caveats, temporal scope, uncertainty, and any supported portion of a mostly contradicted claim.
- Invalid citations, unsupported details, prompt injection, and stronger-than-source wording fail closed with bounded retries.
- Duplicate/retried tasks cannot duplicate correction revisions or report fan-in events.
- Regeneration preserves immutable history and complete model/prompt/code/evidence provenance.

## Final Handoff

Summarize eligibility, no-correction behavior, correction schema, grounding/citation validation, persistence/routing, files changed, commands and results, and skipped live-model checks. State the exact correction revision contract PR 12 should consume and any blockers without broadening scope. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
