# Agent Factory Controls

> Model routing, capability-based GitHub API resolution, base-currency merge refusal and squash-subject normalisation in the JNode agent factory.

## Overview

The agent issue pipeline (`.github/scripts/`) has two kinds of control surface that change independently of the ticket state machine:

1. **Model routing** — which model runs the coding, review and triage roles, and at what reasoning-effort variant.
2. **Merge controls** — how the factory talks to the GitHub API, refuses to merge a branch that is behind its base, and builds the squash-merge subject.

These were hardened in the 2026-11 round. The design rule is to keep the edit surface in one place (`.github/scripts/model-config.js`) and to resolve GitHub API routes by **capability** rather than by an assumed client shape.

## Key Components

| File / Function | Role |
|---|---|
| `.github/scripts/model-config.js` | `ROLE_MODELS`, `MODEL_VARIANTS`, `DEFAULT_VARIANT`, `modelFor()`, `resolveModel()`, `allowedModels()` |
| `.github/scripts/orchestrator-helpers.js` | `compareHeadToBase()`, `checkBaseCurrency()`, `baseCurrencyComment()`, `stripTitleDecorations()`, `mergeSubject()` |
| `.github/scripts/ticket-runner.js` | Per-ticket DEV/REVIEW loop; base-currency check before MERGE |
| `.github/scripts/orchestrator.js` | CI-gated auto-merge and human-approval path; same guard |
| `.github/scripts/tests/orchestrator-helpers.test.js` | Route-shape, base-currency and subject tests |
| `.opencode/skills/jnode-issue-resolver/SKILL.md` | Commit-subject hygiene rule |

## How It Works

### Role models

`ROLE_MODELS` is the only place a role's model is named:

```js
const ROLE_MODELS = {
  coding: "opencode/mimo-v2.6-flash-free",
  review: "opencode/deepseek-v4.1-flash-free",
  triage: "opencode/deepseek-v4.1-flash-free"
};
```

From 2026-12-02:

- **coding** moved to `mimo-v2.6-flash-free` (free, 200k context, 32k output, multimodal coding positioning), the maintainer's pick. It replaced `beam-free`. The endpoint exposes **no reasoning-effort variant** for this model: every value (`none`, `low`, `medium`, `minimal`, `xhigh`, `max`, `thinking`) is rejected as "Variant unavailable" (verified live 2026-12-02). It is therefore listed with the **empty string**, which means "send no variant"; the role's old default of `high` would have failed every DEV turn. Losing effort control is the main trade-off against Beam's `low`..`max` ladder.
- **review** stays on `deepseek-v4.1-flash-free` at `max`, the known-good fallback. The independence the review slot exists for is preserved: Mimo writes, DeepSeek checks.
- **triage** is also DeepSeek at `max`, so review and triage are the same model. The reviewer is still independent of the *writer*, but no longer a third family independent of the triager.

`MODEL_VARIANTS` records the effort each model wants. Only models whose preference differs from the default, or which expose no variant at all, are listed:

```js
const MODEL_VARIANTS = {
  "opencode/mimo-v2.6-flash-free": "",   // no variant: send none
  "opencode/beam-free": "max",
  "opencode/deepseek-v4.1-flash-free": "max"
};
```

`DEFAULT_VARIANT` is `"high"`. An **unlisted** model keeps the default rather than failing on a typo. An entry whose value is the **empty string** is different: it means the endpoint exposes no variant for that model, so the run must be sent without one. `variantFor(model)` therefore distinguishes "not listed" from "listed with an empty value"; a plain `MODEL_VARIANTS[model] || DEFAULT_VARIANT` would collapse the two and turn the empty entry back into `high`, which is exactly the failure the map shape exists to prevent. A per-run `<!-- MODEL: ... -->` override is accepted only for `allowedModels()`; it lets a reviewer post a review on another known model when DeepSeek is quota-blocked, without editing the file.

`resolveModel(body)` picks `review` on `/^\s*\/oc\s+review\b/`, otherwise `coding`. `triage.yml` asks for `triage` by name. The workflow carries a default `OPENCODE_MODEL`, but the selected role model **and** variant are exported into the job environment at run time as `SELECTED_MODEL`/`SELECTED_VARIANT`, and `OPENCODE_MODEL` is overwritten with the selected model so the commit hook cannot name a model that did not run.

### Capability-based compare route

`checkBaseCurrency(prNumber)` needs to compare a PR head with the current base tip. The GitHub client exposes the same operation under different names depending on the SDK generation:

- `github.rest.repos.compare`
- `github.rest.repos.compareCommits`

`compareHeadToBase(headSha, baseRef)` probes `typeof ... === "function"` at call time, tries the available names in order, logs the chosen one, and finally falls back to a raw request:

```js
github.request({
  method: "GET",
  url: "/repos/" + owner + "/" + repo + "/compare/" + headSha + "..." + baseRef
});
```

The previous code called `github.rest.repos.compare` directly. That method was absent on the runner (`is not a function`), so every current branch was refused fail-closed. The unit tests had mocked the same assumed name, masking the mismatch. Route tests now model a runtime with only one spelling, the URL fallback, and an unreadable fallback.

### Base-currency guard

`checkBaseCurrency(prNumber)` fetches the PR, its `base.ref`/`head.sha`, and the current base tip, then calls `compareHeadToBase` with `headSha...baseRef`. It returns:

```js
{ current, base, lag, total }
```

- `current` is true when the merge-base commit equals the base tip.
- `lag` is a list of `{ sha, subject }` for commits on the base that are not on the head. It is capped at the compare page size (250); a synthetic `{ sha: "", subject: "... and N more" }` covers the remainder.
- `total` is `total_commits` and is the count to report, not `lag.length`.
- Failure to read the PR, base, merge-base or compare returns `{ current: false, base: "", lag: [] }` (fail-closed).

Refusal points:

- `ticket-runner.js` checks **before** the MERGE phase, including under `--force`. It records `merge_refused_base_stale`, resets retries, returns the ticket to REVIEW and comments with the `"human"` remedy.
- `orchestrator.js` checks only when CI is green. A stale auto-merge routes to `HUMAN_REVIEW` with the `"auto"` remedy.
- The human-approval path also checks; a stale branch returns to REVIEW and comments with the human remedy.

`--force` deliberately does **not** bypass the guard. The documented escape is GitHub's own merge button. `baseCurrencyComment` names up to 11 lag commits and varies the remedy for `review`, `human` and `auto` entries; an empty `lag` renders "base branch state could not be read".

### Squash-subject normalisation

`mergeSubject(pr)` builds `#<issue> - <clean title> (#<PR>)`. It delegates to `stripTitleDecorations(title, num, prNumber)`, which repeats until stable:

- strips a leading `#<digits>` plus optional `-`, `:`, en-dash or whitespace
- removes a trailing `(<n> chars)` / `(<n> char)` (case-insensitive)
- removes a trailing `(#<n>)` only when `<n>` equals the resolved issue or PR number

Issue precedence is `closingIssueNumber(body)` → `issueFromHeadRef(opencode/issueN-)` → `issueFromTitle(title)`. `issueFromTitle` accepts the same separators after the number.

Example: `#963: FAT dirty-set flush; tests green (37 chars)` becomes `#963 - FAT dirty-set flush; tests green (#964)`.

`mergeSubject` cannot remove arbitrary status phrases. That is why the resolver skill separately forbids them (below).

### Commit-subject hygiene

The `jnode-issue-resolver` skill requires the commit subject to stay under 72 characters **including** the `#<issue> - ` prefix, and forbids:

- the character count (`(37 chars)`)
- test status (`tests green`, `tests pass`, `all pass`, `N/N tests`, `PR pending`)

Verification belongs in the PR body. The issue number must not be repeated after the `#<N> - ` prefix. This keeps the squash subject a description of the change rather than a status report.

### Role matrix

| Role | Model | Effort | Independence |
|---|---|---|---|
| `coding` (DEV/`/oc fix`) | `opencode/mimo-v2.6-flash-free` | none (`""`) | writes the change |
| `review` (`/oc review`) | `opencode/deepseek-v4.1-flash-free` | `max` | different model from the writer |
| `triage` | `opencode/deepseek-v4.1-flash-free` | `max` | same model as review |

A model switch is a map edit plus a comment; it is not a workflow edit. The per-run override can only choose a model already accepted by `allowedModels()`, which keeps an experiment from silently disabling the independent-review guarantee.

### Per-run override

A trigger comment may carry an HTML marker:

```html
<!-- MODEL: opencode/beam-free -->
```

`resolveModel(body)` still selects the role, then the override is accepted only if the requested model is in `allowedModels()`. An unknown or disallowed model is ignored in favour of the role default, so a typo cannot take the pipeline down. The override is recorded in the run's `Assisted-by:` trailer.

### Model history

| Date | Coding | Review | Note |
|---|---|---|---|
| before 2026-11-06 | DeepSeek | DeepSeek | known-good fallback |
| 2026-11-06 | crouton | DeepSeek | first JFAT batch |
| 2026-11-09 | Inkling | DeepSeek | second JFAT round; review/triage same model |
| 2026-11-20 | Beam | DeepSeek | Inkling deprecated (`Model unavailable`); Beam is coding-focused |
| 2026-12-02 | Mimo | DeepSeek | Beam replaced; Mimo exposes no effort variant, so coding runs with `variant: ""` |

`crouton-alpha-free` and `inkling-2-small-free` are no longer in `MODEL_VARIANTS`; an override naming them is rejected by `allowedModels()`. `beam-free` remains in `MODEL_VARIANTS` (at `max`) so it is still a valid explicit override, even though it no longer runs the coding role by default.

## Control Flow

```
PR opened / updated
  → CI green
  → checkBaseCurrency(pr)
       → compareHeadToBase(head, base)
            → repos.compare | repos.compareCommits | GET /compare/
       → current? ──no──→ record merge_refused_base_stale, back to REVIEW/HUMAN_REVIEW
            │yes
            ↓
  → verdict approve + diff budget + CI gate
  → mergePR()
       → mergeSubject(pr) → commit_title
       → squash merge (204 / empty body tolerated)
       → re-fetch PR, require merged === true
       → delete head branch (best effort)
```

The order matters: the base check runs **before** the merge call, so a stale branch never produces a merge commit that later needs to be replayed.

## Test Coverage

| Test area | Focus |
|---|---|
| `orchestrator-helpers.test.js` compare route | only `repos.compare`, only `repos.compareCommits`, raw URL fallback, unreadable fallback |
| `orchestrator-helpers.test.js` base currency | current head, behind base, pagination, fail-closed on unreadable PR/base |
| `orchestrator-helpers.test.js` subject | duplicate `#N` prefix, `(37 chars)` suffix, trailing `(#PR)`, issue precedence |
| `ticket-runner.test.js` | refusal before MERGE, `--force` does not bypass, history event |
| `orchestrator.test.js` | auto-merge refusal and human-approval path |

Run the suite with `node --test .github/scripts/tests/*.test.js` (329 cases on Node 24).

## Gotchas & Non-Obvious Behavior

- **Mocking the convenience API can hide a production failure.** The compare-route tests must exercise the actual runtime client shape, including the raw URL fallback.
- **Fail-closed has no `total`.** History may record `undefined` and `ticket-runner` may log `lag.length` (possibly zero) rather than the true count.
- **Compare paginates at 250.** Use `total_commits` for counters, not the synthetic lag entry.
- **`--force` is not a base-currency override.** Only the GitHub UI merge button is.
- **Review and triage are the same model.** Independence is preserved against the writer, not against the triager.
- **A deprecated coding model breaks every DEV turn.** Inkling was retired because the provider answered "Model unavailable"; the role model must be a model the provider still serves, not merely one that passed a probe earlier.
- **A model with no variant must be listed with an empty string.** `variantFor` distinguishes "unlisted" (take `DEFAULT_VARIANT`, `high`) from "listed as `""`" (send no variant). Using `||` collapses the two and makes the run fail with "Variant unavailable".
- **Effort entries are endpoint-specific.** `mimo-v2.6-flash-free` rejects every effort value; do not give it a non-empty entry. Verify against the live endpoint when adding a model, rather than copying another model's ladder.
- **DeepSeek quota is a single point of failure** for review; the per-run `<!-- MODEL: -->` override is the escape hatch.
- **`mergeSubject` only strips numeric decorations.** A status phrase in the PR title survives into the squash subject unless the author removes it.
- **GitHub usually dismisses approvals after a branch update.** The human remedy says to approve again.

## Related Pages

- [[Agent-Issue-Pipeline]] — parent pipeline: phases, state, labels, recovery
- [[GitHub-Actions-Workflows]] — workflow wiring and model pins
- [[Code-Conventions]] — commit message trailers and subject conventions
- [[Testing]] — `node:test` suites for the factory helpers
