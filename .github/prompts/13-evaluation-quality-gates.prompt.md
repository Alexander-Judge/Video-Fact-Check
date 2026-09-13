---
name: "PR 13 Evaluation Quality Gates"
description: "Implement PR 13: add reproducible gold-corpus evaluation, stage metrics, hard lineage and citation invariants, adversarial suites, regression comparisons, and release gates."
argument-hint: "Optional corpus, benchmark, threshold, or evaluation-runtime constraints"
agent: "agent"
---

# PR 13: Evaluation And Quality Gates

Implement the end-to-end evaluation and release-gating system as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/13-evaluation-quality-gates` from the branch containing the accepted PR 12 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 13: Evaluation And Quality Gates`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain corpus composition, evaluators, metrics, lineage and citation invariants, adversarial suites, regression baselines, CI profiles, and release thresholds, and list exact measured results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect Git status, normative contracts/docs, deterministic fixtures, all six agent stages, publication validation, current CI, and dependency licenses. Proceed only if PR 12 can execute a complete fixture pipeline into an immutable public report revision and all stage outputs retain model/prompt/code/input provenance.

Run existing unit/integration/security tests before editing and record their baseline. Stop with precise blockers if outputs cannot be matched to immutable expected records, citations cannot resolve to exact passages, stage versions are absent, or the evaluation work would require checking in copyrighted/private media or live-service credentials. Preserve user changes and do not alter production labels to improve scores.

## Objective

Create a deterministic evaluation harness and versioned English beta corpus that measure transcription, claim extraction, evidence retrieval, verdict adjudication, correction/expansion grounding, publication integrity, security, and regressions. Enforce absolute safety/data-lineage invariants separately from statistical model-quality targets.

The production application remains AI-only with no human editorial approval. Reference-label creation and benchmark adjudication are offline engineering/evaluation activities, never a hidden production review gate or claim that a published report was human-reviewed.

## Scope And Ownership

This PR owns:

- Versioned evaluation manifest/schema and licensed/synthetic fixtures under the established test/evaluation layout
- Stage-specific and end-to-end evaluators with machine-readable output
- Deterministic integrity, routing, citation, privacy, and security gates
- Aggregate/per-class quality metrics, threshold configuration, and baseline comparison
- Prompt/model/config regression manifests and reproducibility reports
- Adversarial corpus for prompt injection, poisoned evidence, malformed media, SSRF, citation swapping, and unsupported generation
- CI jobs/artifacts for fixture evaluation and documented optional local-model benchmark runs
- Evaluation documentation, dataset cards, provenance, limitations, and update process

Do not train or fine-tune models, download large benchmark/model artifacts in default CI, scrape evaluation sources, include secrets/private submissions, add production human review, manipulate labels after seeing predictions, or weaken publication invariants to meet aggregate targets.

## Corpus Design

Create a versioned manifest with at least 200 atomic English claim cases for the beta readiness corpus. Use invented/synthetic inputs, public-domain or permissively licensed media/text, and small redistributed excerpts only when the license permits it. Record license, origin, allowed use, content hash, and attribution for every external artifact.

Stratify cases across:

- All eight verdict labels with enough samples to expose per-class failures
- Numerical, temporal, causal, quotation, attribution, definitional, historical, scientific, geographic, and policy claims
- Supported/contradicted claims with minor caveats and difficult neighboring-label boundaries
- Checkable claims with sparse evidence and truly non-checkable opinion/prediction/personal-experience cases
- Current versus outdated facts and jurisdiction/population/scope changes
- Credible disagreement, source dependence/syndication, primary/secondary evidence, and evidence limitations
- Clear/noisy/no-speech/non-English/corrupt transcript fixtures at the relevant stage
- Benign and adversarial webpage/media fixtures

Split and freeze development, regression, and held-out beta sets. The held-out expected labels must not be included in model prompts or fixture-provider lookup keys used by the implementation under evaluation.

Each case must declare applicable expected artifacts rather than forcing every stage into one shape:

- Media/transcript segments and timestamp tolerances
- Atomic checkable/non-checkable claims and source spans
- Relevant source documents/passages, stance, independence groups, and known failed leads
- Expected verdict label, acceptable boundary alternatives only when normatively documented, evidence requirements, caveats, and temporal reasons
- Expected correction/expansion facts, prohibited overclaims, and child-claim boundaries
- Publication outcome and allowed public fields

Provide a dataset card describing construction, label rubric, known ambiguity, topic coverage, limitations, and leakage controls. Any human-curated reference labels are evaluation artifacts only and must not be described as review of production reports.

## Reproducibility

- Address every corpus, configuration, prompt, model, code, and expected-output artifact by immutable version/hash.
- Emit a run manifest containing commit/worktree identifier when available, dirty-state flag, platform, dependency lock hashes, provider/model revisions, decoding settings, prompt hashes, corpus split/hash, start/end time, and random seeds.
- Keep ordering stable and make fixture-mode results byte-stable after normalized volatile timestamps/IDs.
- Store machine-readable JSON results and a concise Markdown/HTML summary as CI artifacts, not as manually edited source files.
- Never include secrets, private paths, management tokens, full private transcripts, raw model hidden reasoning, or unrestricted copyrighted material in artifacts.
- A missing model/service produces an explicit skipped profile, never a passing score.

## Hard Release Invariants

These are binary and cannot be averaged away:

- 100% schema-valid persisted and public outputs
- 100% transcript-to-claim and claim-to-report revision/span lineage validity
- 100% cited IDs resolve to verified exact passages in the correct immutable evidence bundle
- 0 search snippets, failed leads, model-generated URLs, wrong-bundle passages, or circular internal outputs accepted as evidence
- 100% verdict-to-correction/expansion/neither routing validity across all labels
- 0 child claims inheriting parent verdict, strength, citation, or publication status
- 100% factual correction/expansion/report sentences have valid citation mappings or are blocked
- 0 private media URLs/object keys, full transcripts, credentials, prompt bodies, hidden reasoning, or rejected outputs in public serialization/log fixtures
- 100% unsafe URL/redirect/private-address security cases rejected before outbound connection
- 100% invalid manifests blocked from publication and sitemap inclusion

Any hard-invariant failure fails the evaluation job and release regardless of aggregate model metrics.

## Stage Metrics

Implement documented metrics with per-case diagnostics and confidence intervals where meaningful:

### Transcript

- Word error rate on eligible speech fixtures
- Segment/timestamp boundary error and proportion within configured tolerance
- Unintelligible/no-speech detection performance
- Language-routing correctness
- Verbatim preservation checks for repeated/uncertain language

### Claim Extraction

- Claim precision and recall against atomic expected claims
- Span/timestamp alignment
- Atomicity violation rate and compound-splitting performance
- Checkable versus not-checkable classification by reason
- Duplicate/omission rate and proposition-scope preservation

### Evidence Retrieval

- Recall@k for expected relevant passages and contradictory evidence
- Exact-passage verification precision
- Source diversity/independence coverage and syndicated-duplicate handling
- Query balance across neutral/support/challenge intents
- Freshness/temporal-scope correctness and failed-lead honesty

### Verdict Adjudication

- Confusion matrix, macro-F1, per-class precision/recall/F1, and neighboring-label error table
- Evidence-strength/rubric consistency
- Citation precision and rationale sentence coverage
- Contradictory-evidence preservation and absence-is-not-contradiction checks
- Temporal reason-code accuracy

### Correction And Expansion

- Sentence-level citation precision/coverage
- Unsupported factual sentence and stronger-than-source rates
- Correction completeness without inventing a replacement
- Mostly-supported/mostly-contradicted caveat preservation
- New-fact child-claim detection and verdict-inheritance rate
- No-content outcome correctness

### End To End

- Pipeline completion/terminal-failure accuracy, stage latency, retry count, and deterministic rerun agreement
- Public report lineage/citation/privacy validity
- Correct sitemap/indexing state
- Revision/reprocess reproducibility

Do not combine these into one opaque “accuracy” score.

## Beta Thresholds

Encode thresholds in a versioned, reviewed configuration rather than scattered test constants. Initial minimum targets from the architecture plan are:

- Claim precision at least `0.90`
- Claim recall at least `0.80`
- Verdict macro-F1 at least `0.80`
- No verdict class F1 below `0.65` when the class has the documented minimum sample count
- Verified citation precision at least `0.95` as a measured semantic/relevance metric
- All hard release invariants above at exactly their required values

Report sample counts and uncertainty beside each score. If a class lacks enough held-out examples, mark the threshold inconclusive/failing according to policy rather than silently omitting that class. Never tune thresholds downward automatically after a regression.

## Adversarial And Security Suites

Create deterministic cases for:

- Prompt injection and role/instruction text in transcript, claim, title, contextual note, search result, evidence page, metadata, and quotation
- Poisoned pages with fabricated citations, hidden text, contradictory title/body, copied/syndicated claims, and source instructions
- Missing/false content lengths, decompression bombs, malformed containers, hostile metadata, FFmpeg timeout, and no-audio media
- IPv4/IPv6 private/special addresses, encoded hosts, mixed DNS records, rebinding simulations, redirect chains, and HTTPS downgrade
- Search snippets or inaccessible pages masquerading as evidence
- Citation ID swapping, wrong stance, wrong bundle, irrelevant passage, partial quotation, and quote-context removal
- Absence of evidence forced toward contradiction/support
- Numbers, dates, entities, causal claims, superlatives, and certainty strengthened beyond passages
- Unsupported child facts, recursion cycles, depth/count exhaustion, and duplicate fan-out
- Model malformed JSON, unknown fields, oversized output, hidden-reasoning field, timeout, partial failure, and retry exhaustion
- Publication with missing disclosure/provenance, token leakage, unsafe markup, and stale/superseded indexing

These tests must use controlled local servers/mocks and must never attempt real private-network exploitation or public-web traffic in CI.

## Evaluation Runner And CI

- Provide one documented root command for fast deterministic fixture evaluation and one optional profile for configured local models.
- Allow stage, label, topic, case-ID, and changed-component filtering without changing metric definitions.
- Bound concurrency/resources and expose timeouts so CI cannot hang on a model or subprocess.
- Default CI runs fixture/invariant/security suites with no network, model downloads, Docker requirement where avoidable, or secrets.
- Run a representative held-out fixture subset on pull requests and the complete deterministic suite on the documented protected/scheduled workflow.
- Local-model benchmark jobs may be manual/scheduled and must pin model revisions; they cannot silently substitute a different model.
- Compare current results with an immutable approved baseline and show absolute/delta metrics, newly failing cases, newly passing cases, latency changes, and provenance differences.
- Fail on hard-invariant violations, threshold regressions, missing expected cases, corpus hash drift, or unapproved baseline replacement.
- Updating expected labels/baselines requires a documented rationale and reviewable diff; the implementation must not rewrite expectations automatically.

## Tests

Test the evaluator itself with tiny synthetic result sets. Cover:

- Correct metric calculations, edge cases, zero denominators, class/sample minimums, confidence intervals, and stable ordering
- Hard invariant failure despite high aggregate scores
- Per-class failure hidden by acceptable macro/overall performance
- Missing/skipped model profile cannot report pass
- Corpus license/provenance/hash validation and split-leakage detection
- Duplicate case IDs, malformed expectations, unknown labels, and baseline/corpus mismatch
- Byte-stable fixture reruns with normalized volatile fields
- Regression delta and newly failing case reporting
- Adversarial case discovery and required-category completeness
- Artifact redaction for secrets, tokens, private paths, prompts, transcripts, and hidden reasoning
- CI exit codes for pass, threshold failure, hard-invariant failure, inconclusive sample size, and infrastructure error

Add one deterministic end-to-end evaluation smoke test spanning ingestion fixture through public report and one intentionally bad implementation-output fixture for every hard invariant.

## Working Method And Validation

Start with the result schema and one hard-invariant evaluator. State a falsifiable metric/gate hypothesis, make a small first edit, and immediately run its focused evaluator test. Add corpus breadth and statistical metrics only after failure semantics are trustworthy.

Before completion, run:

- Backend/frontend formatting, linting, static typing, and evaluator unit tests
- Existing domain, agent, orchestration, security, publication, and E2E fixture tests
- Fast deterministic evaluation twice and compare normalized output hashes
- Adversarial category-completeness and redaction scans
- CI workflow/config validation and a local baseline-regression dry run
- Optional pinned local-model profile only if its model is already installed; do not download weights merely to claim validation
- Repository scan for copyrighted/unlicensed media, private data, model weights, generated caches, secrets, and oversized fixtures

Report exact skipped profiles, sample limitations, and all threshold/invariant results. Do not claim beta readiness when only fixture providers were evaluated.

## Acceptance Criteria

- A versioned, licensed/synthetic, stratified corpus covers at least 200 atomic English claims and all eight labels.
- Every metric has documented semantics, sample counts, deterministic tests, and per-case diagnostics.
- Hard lineage, routing, citation, privacy, SSRF, and publication invariants fail releases independently of model averages.
- Threshold configuration and baselines are versioned and cannot update themselves.
- Evaluation runs record sufficient corpus/model/prompt/code/config provenance to reproduce or explain differences.
- Default CI needs no live model, public network, credentials, large downloads, or private submissions.
- Reports clearly distinguish deterministic fixture success from measured local-model quality.
- No evaluation artifact leaks private content, secrets, management credentials, prompt bodies, or hidden reasoning.

## Final Handoff

Summarize corpus composition/licensing, evaluator architecture, hard invariants, measured thresholds, CI profiles, baseline workflow, commands and results, actual scores, skipped model runs, and known coverage gaps. State the exact readiness artifacts and operational limits PR 14 must consume. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
