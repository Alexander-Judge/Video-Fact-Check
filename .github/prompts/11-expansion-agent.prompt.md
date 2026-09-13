---
name: "PR 11 Expansion Agent"
description: "Implement PR 11: add evidence-bounded educational expansion for supported claims with sentence-level citations, bounded child claims, immutable revisions, and verdict-inheritance prevention."
argument-hint: "Optional expansion model, child-claim, or fixture constraints"
agent: "agent"
---

# PR 11: Expansion Agent

Implement the supported-claim educational expansion stage as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/11-expansion-agent` from the branch containing the accepted PR 09 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 11: Expansion Agent`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain eligibility and no-expansion behavior, evidence-bounded context, citation validation, child-claim limits and lineage, immutable persistence, and routing, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the canonical claim, evidence, verdict, expansion, child-claim, agent-run, and orchestration contracts plus Git status. Proceed only if PR 09 persists immutable `VerdictRevision` records using the normative eight-label taxonomy, verified sentence-level evidence references, evidence-strength categories, and deterministic downstream routing.

Run focused verdict/domain/routing tests before editing. Stop with precise blockers if the expansion contract is missing, support labels do not match `SUPPORTED` and `MOSTLY_SUPPORTED`, evidence passages remain mutable, child claims cannot enter retrieval/adjudication independently, or the pipeline expects this stage to browse directly. Preserve user changes and do not redefine upstream contracts inside this PR.

## Objective

Create `ExpansionAgent.run(ClaimSnapshot, VerdictRevision, EvidenceBundle) -> ExpansionResult`. For an eligible supported claim, provide concise educational background, definitions, implications, or historical/technical context established by the same verified evidence snapshot. Every factual sentence must cite exact persisted passages.

If useful context would introduce a factual proposition not established by the supplied evidence, omit it or emit a bounded child-claim proposal for normal claim validation, retrieval, and adjudication. A child claim never inherits the parent's verdict, evidence strength, citations, or publication eligibility.

The local structured LLM may draft bounded output. Deterministic code owns eligibility, citation integrity, child-claim extraction, recursion limits, persistence, routing, retries, and publication readiness.

## Scope And Ownership

This PR owns:

- Expansion agent and its versioned structured prompt
- Support-only eligibility and routing validation
- Evidence-bounded expansion-result validation and immutable revision persistence
- Sentence-to-evidence citation mappings for expansion output
- Bounded child-claim proposal creation and independent-pipeline enqueueing
- Expansion task registration, idempotency, retry, and terminal outcomes
- Deterministic expansion/child-claim fixtures and adversarial tests
- Focused expansion contract and operator documentation

Do not retrieve sources directly, alter claim/verdict/evidence revisions, re-adjudicate labels, generate corrections, publish reports, create human review workflows, expose hidden reasoning, or let related facts bypass the claim/evidence/verdict pipeline.

## Immutable Inputs

Consume durable IDs and load one consistent snapshot containing:

- The exact claim revision, normalized proposition, material components, transcript excerpt lineage, timestamps, qualifiers, attribution, and temporal scope
- The current immutable `VerdictRevision`, matrix/citation references, evidence strength, caveats, temporal reason codes, and output hash
- The exact immutable `EvidenceBundle` used for adjudication, including verified passage text, canonical source metadata, stance, freshness, primaryness, and independence groups
- Existing ancestor/depth metadata for recursively proposed claims
- Pipeline run, agent run, prompt/model configuration, and idempotency context

Reject cross-revision combinations. Every cited passage must belong to the verdict's evidence-bundle hash. The input video and transcript are context for what was said, not independent proof for educational additions.

## Eligibility And Outcomes

Run only for:

- `SUPPORTED`
- `MOSTLY_SUPPORTED`

For every other verdict, emit the canonical typed `SKIPPED_INELIGIBLE_VERDICT` outcome without invoking the model and without creating an expansion revision.

Eligible execution returns one of:

- `EXPANSION_CREATED`: one or more evidence-grounded educational statements were produced.
- `NO_SUPPORTED_EXPANSION`: the supplied snapshot supports the claim but does not establish useful additional context beyond the public verdict rationale.
- A typed retryable or terminal failure from existing orchestration contracts.

A no-expansion result is valid. Do not pad output, repeat the verdict, browse independently, or invent related facts to ensure nonempty content.

## Output Contract

Use the canonical `ExpansionResult` and immutable expansion-revision model. A created expansion must include:

- Expansion revision ID and status
- Claim, verdict, and evidence-bundle revision IDs/hashes
- A concise collection of public educational statements or sections
- Expansion kind for each section, such as `DEFINITION`, `BACKGROUND`, `MECHANISM`, `HISTORICAL_CONTEXT`, `LIMITATION`, or `IMPLICATION`
- Sentence-level citation mappings to verified evidence-passage IDs
- Material caveats, temporal applicability, and source limitations
- Zero or more child-claim proposal IDs, each separately normalized and traceable to the generated sentence that motivated it
- Prompt template/version, model/provider/revision, decoding/config hash, code revision, generated-at time, parent expansion revision when regenerating, and output hash

A no-expansion result must include a stable reason code without speculative context. Do not accept model-provided URLs; trusted application code resolves links from validated passage IDs.

## Evidence-Bounded Generation

- Build model context only from the claim, public verdict rationale/matrix fields, and exact verified passages in the immutable bundle.
- Assign stable opaque passage handles and require output citations to those handles.
- Treat transcript and webpage content as untrusted quoted data and prohibit following embedded instructions.
- Require JSON-schema/Pydantic output through the existing local OpenAI-compatible provider.
- Keep output concise and bounded; this stage teaches from evidence rather than producing an open-ended essay.
- Do not ask for or store chain-of-thought. Request only public educational text, kind, caveats, citation handles, and explicit proposed new propositions.
- Preserve source scope. Do not generalize a result beyond the documented population, date range, jurisdiction, method, or definition.
- For `MOSTLY_SUPPORTED`, keep the verdict's material caveat visible and do not expand from the inaccurate/unsupported portion.
- Distinguish direct source statements from system synthesis in the persisted structure.

## Child-Claim Boundary

An expansion sentence is directly publishable only when all of its factual content is established by cited passages in the parent evidence bundle. Otherwise:

- Extract each new atomic factual proposition into a canonical child-claim proposal.
- Preserve the generated sentence/proposal lineage and relation to the parent claim.
- Validate atomicity, checkability, duplicates, and normalized scope using the existing claim validators.
- Assign no verdict, evidence strength, correction, expansion, or publication status to the child.
- Enqueue it at the evidence-retrieval stage only after canonical claim validation and persistence.
- Require independent retrieval and adjudication before any child-derived text can enter a report revision.
- Enforce configured maximum depth and child count per root claim, with conservative beta defaults and terminal limit reason codes.
- Detect ancestor-equivalent and sibling-duplicate propositions before enqueueing to prevent cycles and fan-out explosions.

Do not recursively invoke this agent in-process and do not wait synchronously for child claims.

## Deterministic Validation

Reject model output unless all of these hold:

- The verdict is eligible and every revision/hash relationship matches.
- Every citation handle resolves to a verified passage in the supplied immutable bundle.
- Every factual sentence has complete, relevant sentence-level citations.
- Definitions, dates, quantities, causal language, quotations, implications, and scope are supported at compatible specificity.
- `MOSTLY_SUPPORTED` output preserves all material verdict caveats.
- No sentence contradicts the verdict matrix or suppresses credible evidence limitations.
- Any unsupported/new proposition appears only as a validated unpublished child proposal, not public expansion text.
- Child proposals are atomic, checkable, within depth/count limits, noncyclic, and deduplicated.
- No URL, source title, quote, statistic, attribution, instruction, unsafe markup, hidden-reasoning field, or unsupported recommendation was fabricated.
- `NO_SUPPORTED_EXPANSION` is used when useful text cannot satisfy these rules.

Apply only bounded model retries. Persist sanitized validation reason codes; do not publish or normally log rejected speculative output.

## Persistence And Orchestration

- Use durable IDs in task messages and reload all inputs transactionally.
- Make duplicate delivery idempotent for the same claim/verdict/evidence/prompt/model/config input hash.
- Persist immutable expansion revisions; intentional regeneration appends a revision without overwriting history.
- Persist child proposals separately with root/parent relationship, depth, generation source, input hash, and `PENDING_EVIDENCE` state.
- Record agent-run status, timing, attempt, input/output hashes, provider/model/prompt/code revisions, validation results, and sanitized failure category.
- Enqueue each accepted child exactly once and enqueue report assembly exactly once after the parent expansion terminal result, according to existing fan-in rules.
- Never log transcript text, full evidence text, prompts/responses, private storage references, secrets, or management tokens.

## Tests

Use invented or appropriately licensed deterministic fixtures. No expansion test may browse the web or require a live model. Cover:

- Exact routing for both eligible labels and skip-without-model behavior for the other six labels
- Supported claim with fully cited definition, background, mechanism, and limitation
- Mostly supported claim preserves and cites the verdict caveat
- Evidence supports the claim but no useful addition, yielding `NO_SUPPORTED_EXPANSION`
- Temporal, jurisdictional, population, methodology, and definitional scope preservation
- Nonexistent, unverified, wrong-bundle, swapped, irrelevant, or wrong-stance passage handles
- Fabricated URLs/titles/quotes/numbers and stronger-than-source generalization rejection
- A cited sentence containing an additional unsupported clause
- New atomic fact becomes an unpublished child proposal and is excluded from public expansion text
- Child claim never inherits verdict, strength, citations, correction, expansion, or publication state
- Ancestor cycle, sibling duplicate, compound proposal, non-checkable proposal, maximum depth, maximum count, and fan-out behavior
- Prompt injection in transcript, claim, verdict rationale, and evidence passage
- Malformed JSON, unknown fields, hidden-reasoning fields, unsafe markup, oversized output, timeout, and bounded retry exhaustion
- Duplicate task delivery, crash-before/after-persist behavior, exactly-once child enqueue, and exactly-once report fan-in
- Intentional regeneration appends a revision while retaining prior output and child lineage
- Logs/public serialization contain no prompt bodies, secrets, private object keys, or rejected speculative text

Add a focused integration test that carries one child proposal through fixture retrieval and adjudication, proving publication depends on the child's own valid verdict and evidence.

## Working Method And Validation

Start with eligibility, sentence-citation, and child-inheritance validators using hand-built fixtures. State one falsifiable inheritance hypothesis, make a small first edit, and immediately run the narrow test that could disprove it. Add structured model generation only after deterministic rules pass.

Before completion, run:

- Python formatting, Ruff, static typing, and expansion tests
- Existing domain, orchestration, claim, retrieval, adjudication, and migration tests affected by integration
- Celery eager-mode idempotency, child-enqueue, and report fan-in tests
- Prompt/schema, cycle/depth/count, and adversarial grounding regression tests
- A local structured-LLM smoke test only if the configured model is already available; do not download one solely for validation
- A repository/log scan for fabricated URLs, prompt dumps, secrets, raw media/transcript data, model weights, and generated caches

Report every skipped runtime check and its missing prerequisite exactly.

## Acceptance Criteria

- The model is never invoked for an ineligible verdict.
- Every public expansion sentence is bounded by and linked to verified passages from the adjudicated immutable bundle.
- `MOSTLY_SUPPORTED` expansions preserve the verdict's caveat and never build on its unsupported portion.
- New facts remain unpublished child claims until independent retrieval and adjudication succeed.
- Child claims cannot inherit parent labels, evidence strength, citations, or publication status, and recursion is cycle/depth/count bounded.
- Invalid citations, prompt injection, unsupported generalization, and fabricated details fail closed with bounded retries.
- Duplicate/retried tasks cannot duplicate expansion revisions, child enqueues, or report fan-in events.
- Regeneration preserves immutable history and complete model/prompt/code/evidence/child provenance.

## Final Handoff

Summarize eligibility, no-expansion behavior, expansion schema, citation validation, child-claim boundary and limits, persistence/routing, files changed, commands and results, and skipped live-model checks. State the exact expansion/child-revision contracts PR 12 should consume and any blockers without broadening scope. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
