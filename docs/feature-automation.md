# Continuous feature automation

Runway can prepare and release complete synthetic feature kits without per-feature manual implementation. Automation is **disabled by default** until the operator configures approved limits, inference authentication, a release App, and branch protection.

**Fully automated means supported content can move from research to deployment without a per-feature manual merge.** It does not mean unattended tenant changes, live demos, readiness approval, or bypassing required reviews. If repository or organization policy requires a human decision, the pipeline stops for it.

## What runs

1. **Research:** the daily scout fetches allowlisted official sources, selects new signals and existing features due for weekly reassessment, and writes one structured proposal PR.
2. **Generation:** a separate producer checks out the trusted research base, validates the proposal against its fetched evidence, and generates docs, a data-only demo, illustrations, assessments, and slides. It runs project, browser, artifact, and PowerPoint checks without release credentials.
3. **Publication:** a repository-scoped GitHub App creates a content-only release PR. Exact-head CI must succeed before the separate release job merges it. Main-push Pages validation/deployment publishes the site.

The proposal PR is research input, not the feature release. Source snapshots, proposal lineage, generated file hashes, release commits, and check results are linked by run IDs. Missing output is incomplete work, not “nothing new.”

### Scout status on the Flight deck

The footer shows **Last Scout run**: its start time in UTC, outcome (or in-progress status), and a link to the run. Pages reads the latest Scout run on `main` from this repository during the build. This requires Actions read permission; a failed lookup blocks deployment rather than displaying a successful fallback.

This is a build-time snapshot, not live status. Scout success does not prove its findings were published. A release merge triggers a new Pages build; a Scout run without a release does not. To refresh the snapshot independently, manually run **Publish Runway Pages** after Scout finishes.

Local builds do not query Actions by default and show “not recorded in this build.” Set `RUNWAY_SCOUT_REPOSITORY=owner/repo` to include a snapshot; `GH_TOKEN` can supply Actions read authentication. The deployed portal makes no runtime network calls. Build, Scout, and automated assessment dates never renew human verification or readiness.

## Readiness is not publication approval

An automatically generated kit can publish with **Hold for evidence**. Machine-generated features remain lifecycle **unverified**, with `verifiedOn: null`, automated provenance, and required findings of `unknown` or `fail`. Human-reviewed lifecycle stages and readiness passes require substantive source review.

Existing curated records retain their human verification dates and findings. Automated reassessments add a separate conservative review and keep the verdict on hold; they never silently renew dates or promote readiness. Sources leaving a feed remain in the evidence archive. Failed retrieval does not replace good evidence or masquerade as a fresh assessment.

Offline tests certify the kit's input/output and reset behavior, not a real Copilot feature or tenant policy. Live status remains **not-run**.

## Operator setup

Use repository-scoped Actions configuration, not the `github-pages` environment.

| Type | Name | Purpose |
| --- | --- | --- |
| Secret | `COPILOT_GITHUB_TOKEN` | Approved Copilot inference authentication |
| Variable | `RUNWAY_AGENTIC_ENABLED` | `true` enables the scout's schedule/manual run |
| Variable | `RUNWAY_AUTOMATION_ENABLED` | `true` enables trusted generation after research |
| Variable | `RUNWAY_AUTOPUBLISH_ENABLED` | `true` enables machine PR publication and release |
| Variable | `GH_AW_DEFAULT_MAX_TURNS` | Must match the approved `maxTurns` policy |
| Variable | `GH_AW_DEFAULT_TIMEOUT_MINUTES` | Must match the approved `timeoutMinutes` policy |
| Variable | `RUNWAY_APP_ID` | Dedicated release GitHub App ID |
| Variable | `RUNWAY_APP_INSTALLATION_ID` | Its installation ID for this repository |
| Secret | `RUNWAY_APP_PRIVATE_KEY` | App private key; never available to research or generation |

In [automation.json](../catalog/automation.json), explicitly configure `maxItemsPerRun`, `maxResearchDocuments`, `maxTurns`, and `timeoutMinutes`; set `enabled` and `billingApproved` after approval. Set `publicationEnabled` only for automatic release. Missing values fail closed.

Approve a real provider/account billing budget before enabling. Runtime, turn, and soft AI-credit limits do not guarantee a billed-spend cap.

Install the App only on this repository. It needs Contents and Pull requests write, Actions and Checks read, and Administration read to inspect branch protection. It must **not** bypass branch rules or grant administration write. Configure strict, up-to-date required status checks for `quality` and `workflow-source` on `main`; the release job refuses to merge without them. If organization policy requires human approval, automation stops rather than bypassing it.

App-created PRs trigger normal CI; App-created merges trigger Pages. No token needs to be copied into URLs, Git config, prompts, artifacts, or history.

### Configure the release App

An authorized repository/account administrator completes this setup once:

1. Open the owning account's **Settings → Developer settings → GitHub Apps → New GitHub App**. Choose a unique release-specific name and use the public repository URL as its homepage. This Actions-driven integration does not need user OAuth authorization or webhook delivery; leave user authorization options unused and deactivate webhooks.
2. Grant only these **repository permissions**:

   | Permission | Access | Used for |
   | --- | --- | --- |
   | Contents | Read and write | Create content commits/branches and merge the validated release |
   | Pull requests | Read and write | Create and inspect release PRs |
   | Actions | Read-only | Validate run lineage and read artifacts |
   | Checks | Read-only | Verify exact-head CI results |
   | Administration | Read-only | Inspect required branch protection; never modify it |

   GitHub includes Metadata read access. No organization-wide permissions or webhook subscriptions are needed for this release path. Do not grant Administration write or add the App to a branch/ruleset bypass list.
3. Register the App, record its numeric **App ID** (not its client ID), and generate a private key. Store the downloaded PEM securely outside the repository and shared folders.
4. Use **Install App**, select the intended account, and choose **Only select repositories → copilot-runway**. Open that installation's configuration page and record its numeric installation ID from the URL, for example `/settings/installations/INSTALLATION_ID`. The App ID and installation ID are different identifiers.
5. In the repository's **Settings → Secrets and variables → Actions**, set `RUNWAY_APP_ID` and `RUNWAY_APP_INSTALLATION_ID` as repository variables. Add the entire PEM as the repository secret `RUNWAY_APP_PRIVATE_KEY`. Use the secure UI or approved secret tooling; never paste the key into a command, chat, Git URL, or documentation.
6. Configure strict, up-to-date required checks `quality` and `workflow-source` on `main`. The current release code inspects the branch-protection API; a ruleset-only configuration is not assumed to satisfy that check. Retain any required human approvals and accept that they prevent unattended merging.
7. Configure the separate Scout inference credential and approved policy/budget values above. Enable `RUNWAY_AGENTIC_ENABLED` and `RUNWAY_AUTOMATION_ENABLED` for research and generation. Enable `RUNWAY_AUTOPUBLISH_ENABLED` and the policy's `publicationEnabled` only when automatic release is approved.

These instructions describe repository configuration, not a claim that any particular installation is enabled. Check the actual repository variables, secrets, App installation, and branch policy.

### Which identity does what?

| Stage | Identity / credential | Boundary |
| --- | --- | --- |
| Scout reasoning | Approved `COPILOT_GITHUB_TOKEN` inference credential | Not the release App; cannot authorize release writes |
| Scout draft proposal | Agentic Workflow safe-output job using its scoped Actions identity | Research JSON only; not a content release or merge |
| Producer generation and lineage reads | Scoped job `GITHUB_TOKEN` where needed | No release private key or App installation token in the generation job |
| Release PR creation | Release App installation token | Repository-scoped content and PR writes |
| Exact validated merge | A separately minted release App installation token | Branch rules and exact-head checks still apply |
| Pages build/deployment | Pages workflow job tokens and deployment OIDC | Separate permissions; the release token does not deploy the site |

The release App authenticates **as its installation**, not as the operator's interactive GitHub account or local SSH identity. Account refreshes and SSH configuration are not part of this Actions identity flow.

The publish and merge jobs each perform this credential lifecycle:

1. Read the App ID, installation ID, and private key only in the trusted token-minting step.
2. Sign a short-lived App JWT with the private key. The current code sets its expiry five minutes ahead.
3. Exchange that JWT for an installation access token, explicitly restricted to this repository and the permissions above. A JWT authenticates the App to request a token; it is not itself the credential used for content writes.
4. Mask the installation token and pass it through a job step output to the release operation as `GH_TOKEN`. It is not stored in Git configuration, release artifacts, or site data.
5. Attempt token revocation in an `always()` cleanup step. Cancellation or runner loss can prevent cleanup; expiry remains a backstop, not a substitute for incident containment. A later release job mints its own token rather than reusing an artifact-carried credential.

### Audit attribution

Check the release PR's App/bot actor and merge event, then follow its research/producer run links, exact commit SHA, and attestation. The human who dispatched a workflow, the App performing an API operation, and Git commit metadata are separate attribution surfaces.

The generated commit message includes a `Co-authored-by: Copilot` trailer. That trailer is credit metadata, **not** the authenticated release identity, a signature, approval, or proof of human verification. Do not use a displayed author name alone to establish release provenance.

### Verify the first automatic release

1. Manually run **Runway preview scout** on `main`. Confirm successful research and inspect the structured proposal. A missing proposal for a nonempty queue is incomplete research.
2. Check **Runway feature producer → generate**. Confirm grounded data validation, tests, artifacts, and slide verification passed. An empty queue legitimately needs no release; do not fabricate a feature to test publication.
3. For publishable output, confirm the producer's **publish** job creates a separate `[Runway Release]` PR through the installed App and uploads `runway-release-attestation`. The Scout draft PR is not this release PR.
4. Confirm `quality` and `workflow-source` pass for the release PR's exact head. Inspect **Runway automatic release** for the validated merge and token cleanup.
5. Confirm the resulting main-push **Publish Runway Pages** build and deployment succeed. Reload the Flight deck and check its build time and Scout snapshot. A merged PR or successful Scout alone does not prove publication.

### Official identity references

Checked **2026-10-19** for this setup guidance; these checks do not renew feature evidence dates:

- [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app)
- [Generating an installation access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- [Triggering workflows from workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)

## Structured research output

The scout reads `catalog/proposals/.research.json`, prepared by trusted code. It contains `runId`, `baseSha`, a bounded `queue`, and fetched `documents` with URL, text, fetch date, and SHA-256.

Write only `catalog/proposals/runway-batch.json`:

```json
{
  "schemaVersion": 1,
  "runId": "EXACT_RESEARCH_RUN_ID",
  "baseSha": "EXACT_RESEARCH_COMMIT_SHA",
  "decisions": [
    {
      "id": "EXACT_QUEUE_ITEM_ID",
      "outcome": "pending",
      "reason": "Required evidence or a supported demo is missing.",
      "citations": []
    }
  ]
}
```

Return exactly one decision per queue item. Outcomes:

- **feature:** a major new capability with a complete supported kit. Include `feature`, `sources`, and `enterpriseUseCases`.
- **review:** an existing feature reassessment. Include `findings`, one `{gate,status,reason,next}` per required gate; only unknown/fail.
- **excluded:** a routine release or otherwise out-of-scope signal, with the reason.
- **unchanged:** reviewed, no material change; do not renew human dates.
- **pending:** insufficient evidence or an unsupported demo. Record the attempt but keep it retryable, behind unattempted work; never renew assessment dates.

Every feature/review needs citations of exactly `{url,sha256,quote}`. The quote must be an exact 20–1200-character passage from the matching trusted document. A valid host or plausible title alone is not evidence. Do not infer lifecycle or tenant eligibility from a release number.

### Feature contract

Follow the existing feature record structure in [features.json](../catalog/features.json), with these restrictions:

- Unique stable kebab-case ID, concise text, `icon: "apps"`, `featured: false`, `verifiedOn: null`.
- `lifecycle` has `status: "unverified"`, `source`, and an explicit signal/uncertainty note.
- Each source is new, cited, and has `title`, `shortTitle` (maximum 40 characters), official `url`, `publisher`, `kind`, and `verifiedOn: null`.
- All source references belong to those grounded sources; never overwrite human source records.
- Enablement entries contain `title`, `detail`, empty `command`, and `sources`. Do not invent executable commands.
- Every required gate has `gate`, unknown/fail `status`, `reason`, `sources`, and `next`.
- `cost` includes `headline`, `detail`, explicit `assumptions`, and `sources`; unmeasured cost stays unmeasured.
- `demo` includes `title`, `minutes`, `mode`, `status: "kit-tested"`, `liveStatus: "not-run"`, `runbook: "demos/FEATURE_ID/README.md"`, `prompt`, `expected`, `remoteCleanup`, and `recipe`. Trusted generation must validate the recipe before the claim is accepted.
- Include one to three distinct enterprise-use strings, each no longer than 80 characters.

The materializer adds machine provenance; the agent cannot invent it. Unknown JSON keys or unsupported operations are rejected. Name/tagline/summary limits are 80/160/600 characters. Gate reasons/next actions are limited to 400/240 characters. Use at most six enablement steps, five value points, eight limitations, and a 1–30 minute demo. Keep detail in the runbook rather than repeating the summary.

### Supported synthetic recipe

Recipes are data, never JavaScript, shell, SVG, HTML, or templates. Version 1 supports only `classify-required-booleans`.

```json
{
  "schemaVersion": 1,
  "files": {
    "input.json": "{\"operation\":\"classify-required-booleans\",\"requiredFields\":[\"audit\"],\"records\":[{\"id\":\"demo-app\",\"audit\":false}]}"
  },
  "output": "result.json",
  "expected": {
    "schemaVersion": 1,
    "operation": "classify-required-booleans",
    "classification": "synthetic",
    "summary": {"total": 1, "passed": 0, "blocked": 1},
    "results": [{"id": "demo-app", "decision": "blocked", "missing": ["audit"]}]
  },
  "steps": [{"title": "Inspect the input", "detail": "Check the synthetic audit field."}],
  "controlStory": ["Synthetic input", "Evaluate required controls", "Inspect blocked result"]
}
```

Use 1–5 required boolean fields and 1–10 unique synthetic records. Exactly one `input.json` file is allowed. Output is a simple JSON filename. Steps and story strings are bounded plain text. Expected output must exactly match the trusted interpreter.

Only use this recipe when it meaningfully illustrates the capability's control story. If it cannot, return pending; do not pretend a generic classification exercises the real feature. Adding new executable recipe operations requires a normal reviewed infrastructure change.

## Validation and recovery

The dashboard footer shows **Site built** with a UTC timestamp and **Latest automated assessment** with the newest machine-assessment date included in that build. If none exists, it says **not recorded**. Build time is not deployment completion: confirm the Pages run succeeded. Neither value changes the top-bar human **Evidence reviewed** date or proves live readiness. An unchanged/excluded queue decision or source scan alone is not a new feature assessment.

```powershell
npm run automation:prepare
npm run artifacts
npm run check
npm run artifacts:check
python scripts\verify_pptx.py
npm run workflow:compile
```

Preparation is a live source fetch and requires configured inference limits; unit/integration tests use synthetic sources instead. Generation uses trusted base-branch scripts only. Model content cannot modify workflows, dependencies, instructions, scripts, gates, policy, or credentials.

If the main branch advances during generation/release, regenerate against its new head. Never force-push stale content. Inspect **Runway feature producer**, **Runway automatic release**, and **Publish Runway Pages** separately: research completion, PR creation, merge, and successful deployment are different outcomes.

### Find the blocked stage

| Symptom | Check | Next action |
| --- | --- | --- |
| Scout or producer skipped | Enablement variables, approved policy, source branch/repository, upstream run result | Correct the prerequisite; rerun Scout on current `main` when new research is needed |
| Successful Scout, no release | Queue, proposal decisions, producer `generate`/`publish`, publication flag | Distinguish empty queue from failed/missing output; inspect pending decisions and generation failures |
| Scout draft PR CI needs approval | Safe-output identity and repository Actions policy | Follow required approval policy; do not confuse draft-proposal checks with App-created release-PR checks |
| App token mint fails | Numeric App/installation IDs, PEM secret, installation repository access and granted permissions | Correct secure configuration; accept permission changes if GitHub requires it; never print credentials |
| Release PR exists but CI does not run | PR actor, Actions policy, workflow triggers and checks | Verify it was created using the release App token; do not replace it with a broad personal token or bypass checks |
| Merge blocked | Exact-head checks, strict branch protection, required reviews, attestation and file hashes | Satisfy legitimate controls; investigate changed content; never force a merge |
| Main advanced or release base changed | Research base SHA versus current `main` | Rerun research/generation against the current head; do not force-push stale content |
| Automatic release skipped after ordinary PR CI | Whether the PR is an attested `runway/automated-*` release | No release action is expected for unrelated PRs |
| Merge succeeded, site unchanged | Separate Pages build/deploy result and deployed build timestamp | Fix the failing Pages stage; a manual Pages run refreshes the snapshot but does not publish unmerged Scout findings |
| Token cleanup failed | Exact job's revoke step and App installation | Treat the token as potentially active; contain access through approved App/key controls and investigate before resuming |

To stop new inference, disable `RUNWAY_AGENTIC_ENABLED`. To stop generation, disable `RUNWAY_AUTOMATION_ENABLED`. To stop publication, disable `RUNWAY_AUTOPUBLISH_ENABLED` and the policy publication flag. Already active jobs may need cancellation by exact run ID. Revoke the App installation token or disable the App if emergency credential containment is required. Do not delete session stores or unrelated resources.
