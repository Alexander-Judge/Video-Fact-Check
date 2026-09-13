# Video-Fact-Check Overnight PR Prompts

These workspace prompt files are implementation briefs for the Video-Fact-Check roadmap. Run them from VS Code with **Chat: Run Prompt...** or choose the corresponding entry from the chat prompt picker.

Each prompt instructs the coding agent to implement and validate one reviewable change, create its named `dev/xanderjudge/<feature-number>-<purpose>` branch, commit and push the validated work, and open a pull request for review. Every pull request description must explain the delivered code, implementation decisions, validation results, and remaining risks or follow-ups rather than merely copying the prompt.

## Product Boundaries

- Six explicit AI stages: transcript, atomic claim extraction, evidence retrieval, verdict adjudication, correction, and expansion
- Next.js and FastAPI monorepo with PostgreSQL, Redis, S3-compatible storage, SearXNG, faster-whisper, and a configurable local OpenAI-compatible LLM
- Anonymous English MP4/WebM submissions by upload or direct HTTPS media URL
- Maximum 15 minutes and 250 MB during beta
- AI-only adjudication with no human editorial review
- Validation-passing reports are automatically public and search-indexed
- Raw media is private and removed seven days after report completion
- Full uploaded videos and transcripts never appear in public reports
- YouTube, Vimeo, social platforms, live streams, accounts, multilingual processing, diarization, and PDF export are deferred

## Ordered Dependencies

Do not run all prompts concurrently in the same working tree. Each prompt checks its prerequisites and must stop rather than invent missing contracts.

```mermaid
flowchart TD
    P01[PR 01 Scaffold] --> P02[PR 02 Domain contracts]
    P02 --> P03[PR 03 Providers and orchestration]
    P03 --> P04[PR 04 Secure ingestion]
    P02 --> P05[PR 05 Submission UI]
    P04 --> P05
    P04 --> P06[PR 06 Transcript agent]
    P06 --> P07[PR 07 Claim extraction]
    P07 --> P08[PR 08 Evidence retrieval]
    P08 --> P09[PR 09 Verdict adjudication]
    P09 --> P10[PR 10 Correction]
    P09 --> P11[PR 11 Expansion]
    P05 --> P12[PR 12 Public reports]
    P10 --> P12
    P11 --> P12
    P12 --> P13[PR 13 Evaluation gates]
    P13 --> P14[PR 14 Deployment hardening]
```

Recommended waves:

1. Run PRs 01, 02, 03, and 04 sequentially.
2. PR 05 may begin from PR 02 contracts with deterministic mocks, but integrate it after PR 04. Run PR 06 after PR 04.
3. Run PRs 06, 07, 08, and 09 sequentially.
4. PRs 10 and 11 may run concurrently only in separate worktrees based on the same integrated PR 09 state; each prompt creates its own named feature branch.
5. Merge PRs 05, 10, and 11, then run PRs 12, 13, and 14 sequentially.

## Parallel Isolation

PRs 10 and 11 are the only implementation prompts designed to run in parallel. Run them from separate worktrees at the same integrated PR 09 parent, allow each prompt to create its named branch, then review and merge both pull requests before PR 12. Do not run two prompts concurrently in one working tree.

## Prompt Index

| PR | Prompt | Branch | Purpose |
| --- | --- | --- | --- |
| 01 | `01-architecture-scaffold.prompt.md` | `dev/xanderjudge/01-architecture-scaffold` | Monorepo, local services, CI, health checks, and initial docs |
| 02 | `02-domain-contracts.prompt.md` | `dev/xanderjudge/02-domain-contracts` | Canonical schemas, persistence, migrations, provenance, and generated API types |
| 03 | `03-provider-orchestration.prompt.md` | `dev/xanderjudge/03-provider-orchestration` | Provider protocols, deterministic fixtures, queues, retries, and stage coordination |
| 04 | `04-secure-media-ingestion.prompt.md` | `dev/xanderjudge/04-secure-media-ingestion` | Uploads, direct media URLs, SSRF defenses, FFmpeg validation, and retention |
| 05 | `05-submission-progress-ui.prompt.md` | `dev/xanderjudge/05-submission-progress-ui` | Accessible submission, consent, progress, cancellation, and errors |
| 06 | `06-transcript-agent.prompt.md` | `dev/xanderjudge/06-transcript-agent` | Local timestamped transcription and uncertainty preservation |
| 07 | `07-claim-extraction-agent.prompt.md` | `dev/xanderjudge/07-claim-extraction` | Atomic, traceable, checkability-aware claims |
| 08 | `08-evidence-retrieval-agent.prompt.md` | `dev/xanderjudge/08-evidence-retrieval` | Balanced search, safe retrieval, exact passages, and source provenance |
| 09 | `09-verdict-adjudication-agent.prompt.md` | `dev/xanderjudge/09-verdict-adjudication` | Eight-label evidence adjudication and deterministic routing |
| 10 | `10-correction-agent.prompt.md` | `dev/xanderjudge/10-correction-agent` | Evidence-bounded corrections for contradicted claims |
| 11 | `11-expansion-agent.prompt.md` | `dev/xanderjudge/11-expansion-agent` | Evidence-bounded context for supported claims |
| 12 | `12-automated-public-reports.prompt.md` | `dev/xanderjudge/12-automated-public-reports` | Publication validator, indexed reports, revisions, and management actions |
| 13 | `13-evaluation-quality-gates.prompt.md` | `dev/xanderjudge/13-evaluation-quality-gates` | Gold corpus, metrics, adversarial tests, and release thresholds |
| 14 | `14-deployment-hardening.prompt.md` | `dev/xanderjudge/14-deployment-hardening` | Production profiles, lifecycle jobs, observability, backups, and load tests |

## Overnight Safety Checklist

Before starting a prompt:

1. Ensure its prerequisite PRs are present and their checks pass.
2. Start from a clean worktree on the branch containing the accepted prerequisite changes; the prompt creates its feature branch after its gate passes.
3. Confirm the `origin` remote and Git hosting authentication can push a branch and create a pull request.
4. Confirm required local services and disk space are available.
5. Do not place secrets in prompt arguments or tracked environment files.
6. Keep only one prompt active per working tree.

After an agent finishes:

1. Read its reported commands and verify no check was presented as passing when it was skipped.
2. Open the reported pull request and inspect its commits and diff for scope creep, generated artifacts, media, model weights, or credentials.
3. Run the repository's affected checks independently.
4. Review evidence-lineage and security invariants before merging.
5. Merge prerequisite changes before launching the next dependent prompt.

## Shared Quality Rules

- Preserve user-authored and unrelated changes.
- Make the smallest implementation that completely satisfies the assigned PR.
- Validate immediately after the first substantive edit, then after each repair.
- Never treat a search-result snippet as verified evidence.
- Never infer that a claim is false merely because evidence was not found.
- Never publish an assertion whose citation cannot be traced to a fetched, stored, exact passage.
- Never request, persist, or expose hidden chain-of-thought.
- Record model, prompt, code, query, and evidence revisions needed for reproducibility.
- Report blockers precisely instead of bypassing missing prerequisites.
