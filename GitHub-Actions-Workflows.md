# GitHub Actions Workflows

> CI/CD automation for JNode: build, test, boot verification, the agent-driven issue pipeline, and wiki maintenance.

## Overview

JNode uses GitHub Actions for continuous integration, automated testing, boot verification, AI-assisted issue resolution, and wiki maintenance. Eight workflows cover the full development lifecycle from code push to documentation updates.

All workflows use `concurrency` groups to prevent redundant runs and share common setup patterns (JDK 8, QEMU, artifact caching).

The agent workflows (`triage.yml`, `auto-triage.yml`, `ticket-runner.yml`, `orchestrator.yml`, `watchdog.yml`) plus the JavaScript state machines form a single system documented separately in [[Agent-Issue-Pipeline]]. This page is the file-level reference.

## Workflows

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| Java CI | `ant.yml` | push/PR to `master`, manual | Build combined ISO, run JUnit tests, 32+64-bit QEMU boot, CI self-heal |
| Auto Triage | `auto-triage.yml` | `issues: opened`, `issue_comment: created` | Receptionist: posts and re-posts `/oc triage` requests |
| Triage | `triage.yml` | `/oc triage` issue comment | Read-only classification run |
| OpenCode | `opencode.yml` | issue/PR comment with `/oc` (excluding `/oc triage` and `/oc approve`) | AI agent resolves issues or reviews PRs |
| Ticket Runner | `ticket-runner.yml` | `/run`, `/oc approve`, `kind/` label, workflow completion, PR review | Per-ticket multi-turn DEV→REVIEW→FEEDBACK→HUMAN_REVIEW→MERGE loop |
| Task Orchestrator | `orchestrator.yml` | `/orchestrate` comment, workflow completion, PR review | Batch coordination over a master issue |
| Stall Watchdog | `watchdog.yml` | schedule every 15 min, manual | Re-post a trigger when a workflow wakeup was provably lost |
| Wiki Update | `wiki-update.yml` | Weekly cron (Sunday 06:00 UTC), manual | Analyze commits and update wiki pages |
| Pages | `pages.yml` | push to `master` (pages paths), manual | Deploy MkDocs documentation to GitHub Pages |

## Java CI (`ant.yml`)

Six main jobs plus heal: `build` → `test`, `boot32`, `boot64`, `boot32-L2`, `mauve32`; `heal` keys on `build`, `test`, `boot32`, `boot64` and `mauve32`.

**Concurrency:** `ant-${{ github.ref }}` with `cancel-in-progress: true`.

### Build Job

1. `actions/checkout@v4`, JDK 8 (Zulu), `apt-get install nasm yasm`
2. `./build.sh clean -Dbuild.properties.file=../.github/qemu/jnode.properties cd-x86-combined-lite regression-tests`
3. Upload `*/build/**` and `all/lib/classlib.jar` as artifact `jnode-build` (1-day retention, `if-no-files-found: error`)

### Test Job

Downloads the artifact, runs `./test.sh all`, publishes JUnit XML via `test-summary/action@v2` (`show: all`) on `**/build/reports/junit/*.xml`, and uploads `jnode_test_results.zip`. Both steps are `if: always()`.

### Boot Jobs

`boot32` and `boot64` both `needs: build`. Each downloads the artifact, uses `xorriso` to extract `all/build/cdroms/jnode-x86-combined-lite.iso`, installs its own GRUB menu (`.github/qemu/menu-ci-32.lst` / `menu-ci-64.lst` as `boot/grub/menu.lst`) and remuxes, then boots with a **300s** timeout per attempt and **one retry** (two attempts total) polling serial output for a case-insensitive `System has finished`. The retry absorbs a transient QEMU stall that would otherwise fail the whole PR; the final failure prints the captured serial log.

```
# 32-bit
qemu-system-x86_64 -cdrom /tmp/jnode-ci-32.iso -m 1024 -M pc -cpu pentium \
  -boot once=d,menu=off -net none -serial file:/tmp/com1.txt -display none
# 64-bit
qemu-system-x86_64 -cdrom /tmp/jnode-ci-64.iso -m 1024 -M pc -cpu qemu64 \
  -boot once=d,menu=off -net none -serial file:/tmp/com1_64.txt -display none
```

Artifacts: `jnode_boot_log_32bit` / `jnode_boot_log_64bit`. The two jobs are separate because the 32-bit VM must use `-cpu pentium` and its own GRUB menu; a single job cannot exercise both entry paths.

`boot32-L2` (job timeout 60 min) is the pure L2/L2 boot smoke test. It drops `all/build/x86/32bits/bootimage` and both kernel blobs, builds with `-Djnode.compiler=L2 -Djnode.jit.compiler=L2`, verifies the build log's compiler union (`Compiling using X86-Stub and X86-L2 compilers`, `Compiler union X86-Stub X86-L2`), re-masters with `menu-ci-32.lst`, and boots under `qemu-system-x86_64 -M pc,accel=kvm:tcg -cpu pentium -m 2048`. It waits up to **1800 s** for `System has finished` and fails on `CompileError|Error in compilation|panic|FATAL|Unbalanced item handling`. The 2048 MB and TCG ceiling are deliberate: L2/L2 thrashes at 1024 MB and a TCG boot takes over 10 minutes. CI builds the ISO directly with `build.sh`, not `mk-ox-iso.sh`, whose `ox/` staging depends on a per-machine `/tmp/jars/mauve` path. See [[L2-Oracle-Harness]].

`mauve32` (job timeout 90 min) runs the in-guest Mauve fast list with `--timeout 1800`. The timeout is only a hung-guest ceiling: `run_mauve.sh` stops QEMU as soon as the guest halts, and healthy fast-list runs take 765-1168 s. The script also heartbeats the poll so the stall watchdog cannot mistake a quiet long run for a hung job.

### Heal Job

`needs: [build, test, boot32, boot64]`, `if: failure() && !cancelled() && github.event_name == 'pull_request'`, permissions `issues: write` + `pull-requests: write`, token `secrets.GH_PAT || secrets.GITHUB_TOKEN`. The `!cancelled()` gate is load-bearing: cancelling a stalled QEMU boot still makes `failure()` true, and without the gate the job posts a bogus `/oc fix` with `jobs: unknown`.

Posts `/oc fix CI failed for <sha7> (jobs: <failed>): <runUrl>` to the PR, guarded by a `<!-- CI-HEAL:<sha7> -->` marker so at most one heal is attempted per SHA, and skipped when the PR carries `no-auto` or `agent/in-progress`. The failed job list comes from `toJSON(needs)`. `ticket-runner.js postCiFixOnce` is the second, independent producer of the same marker-deduped comment. See [[Agent-Issue-Pipeline]].

## Auto Triage (`auto-triage.yml`)

Workflow `Auto Triage`, job `triage`, `permissions: issues: write` only — **no checkout at all**.

- `issues: opened` gate: not a PR, author is not a bot, no `no-auto`/`kind/orchestrator`, no `ORCHESTRATOR_STATE` in the body, and no triage has happened yet.
- `issue_comment: created` gate: not a PR, author not a bot, body does not start with `/oc|/run|/orchestrate`, does not contain `opencode.ai/s/` (agent results post via PAT so the session link is the only tell), no `no-auto`/`kind/orchestrator`/orchestrator state, no `agent/in-progress`, the comment carries `agent/needs-info`, and `triageCount` is `> 0` and `< 3`.
- Message builders `NEW_ISSUE_MSG(n)` and `RE_TRIAGE_MSG(n)` both carry the same "Triage run ONLY … FORBIDDEN: git checkout -b, git push, gh pr create, any branch, any PR" clause.

## Triage (`triage.yml`)

Workflow `Triage`, `run-name: "Triage #${{ github.event.issue.number }} - ${{ github.event.issue.title }}"`. Trigger: `issue_comment: types: [created]` only. Concurrency `triage-<n>`, `cancel-in-progress: false`, `timeout-minutes: 20`.

**Permissions: `contents: read`, `pull-requests: read`, `issues: write`.** No `id-token`, no `contents: write` — committing, pushing and opening PRs are structurally impossible, which is why the skill's "no branches" rule is defence in depth rather than the enforcement mechanism.

Job `if`: not a PR, body starts with or contains ` /oc triage`, does not contain `opencode.ai/s/`, and `author_association` is COLLABORATOR/MEMBER/OWNER. An anchored non-triage command (`/oc <verb>` where the verb is not `triage`) is exempt even if its prose later quotes ` /oc triage` (`#866`); `triage-trigger.js` mirrors the gate for `node:test`.

A `timeout-minutes: 2` preflight reads the anonymous rate limit and fails the run before the agent when the core quota is unreadable or `<= 1`; the agent step is gated on `steps.preflight.outcome == 'success'`.

Steps: checkout with `persist-credentials: true` → git identity (`opencode-agent` / `opencode-agent@users.noreply.github.com`) → `gh repo clone LSantha/jnode_ai.wiki .wiki` with `secrets.GH_PAT` → JDK 8 zulu → **lock the checkout** `chmod -R a-w .` then `chmod -R u+w .git` → run the agent → `opencode-post-step.js` (`if: success() || failure() || cancelled()`) → cleanup.

The **deterministic prompt** is supplied via `with: prompt:` as a single line rather than relying on skill discovery. It mandates loading `jnode-triage-issue`, auditing `kind/*` and `area/*` labels first, exactly one report opening `## Triage`, then the body addendum, and returning the report as the final response (`Do not call gh issue comment for the report; return the report as your final response and the GitHub action will post it`), with no preamble, no branches/commits/pushes/PRs and no completion summary.

Cleanup (`if: always()`): `git checkout -q master` **first** (the lockdown can leave HEAD detached or on an agent branch), then `git branch --list 'opencode/*' | xargs -r git branch -D`, then `rm -rf /tmp/triage-* /tmp/oc-triage-*`.

No QEMU, no ISO build, no cache — unlike `opencode.yml`. JDK is present so `git log` / `gh` / jar inspection work, but building is explicitly banned by the skill.

## OpenCode (`opencode.yml`)

Triggered by issue or PR comments containing `/oc`; only collaborators, members, or owners can trigger. The trigger comment **is** the prompt — there is no `prompt:` override, and `/oc triage` is excluded so triage never falls through into a build run. The `opencode.ai/s/` session link is also excluded (the agent self-retrigger guard).

**Flow:**
1. Checkout, clone the wiki with `secrets.GH_PAT`, set up JDK 8, install `qemu-system-x86` and `socat`
2. Copy `.github/qemu/jnode.properties` for build config
3. Cache the ISO (`actions/cache@v4`, key `jnode-iso-${{ hashFiles('**/*.java','**/build.xml','build.sh') }}`), build `sh build.sh cd-x86-lite` if needed
4. **Preflight** (`timeout-minutes: 2`): read the anonymous `api.github.com/rate_limit` core remaining; fail when it is unreadable or `<= 1`, so the agent step is skipped (`steps.preflight.outcome == 'success'`)
5. Run the OpenCode agent with the role-selected model (`mimo-v2.6-flash-free` for coding with no effort variant, `deepseek-v4.1-flash-free` at `max` for review), `use_github_token: true`, via the pinned `anomalyco/opencode/github@v1.19.6` (`timeout-minutes: 85`)
6. Post-step: apply an `agent/*` label (a failed preflight becomes `agent/blocked`), and close the issue only when the evidence gate allows it

All three agent workflows pin `anomalyco/opencode/github@v1.19.6`; there are no `@latest` references. Per-step timeouts are 85 (opencode), 15 (triage) and 45 (wiki) minutes.

**Permissions:** `id-token: write`, `contents: write`, `pull-requests: write`, `issues: write`. `timeout-minutes: 90` (raised from 45 because ISO build plus QEMU plus a full agent turn overran the old limit).

## Orchestrator (`orchestrator.yml`)

Workflow `Task Orchestrator`. Coordinates a batch of tasks under a `kind/orchestrator` master issue, with state hidden in an `<!-- ORCHESTRATOR_STATE: … -->` JSON block in the master body. Triggered by `/orchestrate`, workflow completion, and PR review submission. Uses `actions/github-script@v7` to call `.github/scripts/orchestrator.js`.

**Concurrency:** `orchestrator-concurrency` with `cancel-in-progress: false` (runs must complete).

## Ticket Runner (`ticket-runner.yml`)

Workflow `Ticket Runner`, single job `run-ticket` calling `.github/scripts/ticket-runner.js`. Triggers: `issue_comment:[created]`, `issues:[labeled]`, `workflow_run:[opencode, Java CI, Triage]/[completed]`, `pull_request_review:[submitted]`.

**Flow:**
1. Parses the issue body for existing state (hidden JSON comment)
2. On `/run`: validates not a PR, not orchestrator-managed; creates fresh state
3. DEV phase: posts `/oc fix` to trigger the agent; agent creates a PR
4. On completion, **checks for a PR first** — if one exists, advances to REVIEW unconditionally
5. REVIEW phase: posts the `/oc review` prompt with the verdict requirement
6. FEEDBACK phase: on `request-changes`, posts `/oc fix Address review feedback.`
7. HUMAN_REVIEW phase: waits for native GitHub PR review
8. MERGE phase: squash-merges the approved PR (with verification) and closes the issue

**State format:**
```html
<!-- TICKET_RUNNER_STATE:
{ "phase": "DEV|REVIEW|FEEDBACK|HUMAN_REVIEW|MERGE|DONE|FAILED",
  "pr": 123,
  "turn": 0, "max_turns": 7, "retries": 0,
  "review_in_progress": false,
  "started": "2026-09-06T22:00:00.000Z",
  "history": [] }
-->
```

**Key features:**
- Concurrency per issue/PR/run (`ticket-runner-<id>` group, `cancel-in-progress: false`)
- Guards against PR-direct triggers and orchestrator-managed issues
- Retries up to 3 times per failed phase; turn limit prevents infinite feedback loops
- Human review gate unless the merge-safety gate is satisfied
- `review_in_progress` prevents a green CI run and a completing review racing into two reviews
- A manual `/run` bypasses all auto-start guards

**Commands:** `/run`, `/run --turns N`, `/run --max-turns N`, `/run --reset`, `/run --fresh`

## Pages (`pages.yml`)

Deploys MkDocs documentation to GitHub Pages.

**Trigger:** Push to `master` affecting `.github/pages/**` or the workflow itself.

**Build:**
1. Python 3.11, install `mkdocs-material`, `mkdocs-git-revision-date-localized-plugin`, `mkdocs-minify-plugin`
2. `mkdocs build --strict --verbose` in `.github/pages/`
3. Deploy via `actions/deploy-pages@v4`

## Wiki Update (`wiki-update.yml`)

Workflow `Weekly Wiki Update`. Runs every Sunday at 06:00 UTC (`cron: '0 6 * * 0'`) or via manual dispatch.

**Flow:**
1. Checkout (`persist-credentials: false`, `fetch-depth: 0`) and clone the wiki
2. Determine the commit range: `github.event.inputs.since` → `.wiki/.last-wiki-update` → `date -d '7 days ago'`; `until=$(date +%Y-%m-%d)`
3. `git log --oneline --since=… --reverse`; write `commit_count` and `skip=true|false`
4. Run the OpenCode agent with a prompt to analyze the commits and follow the `update-wiki` skill, gated on the `timeout-minutes: 2` rate-limit preflight and `steps.preflight.outcome == 'success'`
5. Update the `.wiki/.last-wiki-update` marker and push it from inside the wiki clone

**Inputs:** `since` (optional) — override the start date (YYYY-MM-DD)

**Key features:**
- Concurrency group `wiki-update` with `cancel-in-progress: true`
- Reads `.wiki/.last-wiki-update` for incremental updates
- Agent step is gated on `skip != 'true'`, so a no-commit week costs one job
- The agent must push to the wiki repo manually, then create and close an issue titled `Weekly Wiki Update: <since> to <until>`
- `Report results` writes to `$GITHUB_STEP_SUMMARY`
- **60-minute job timeout** (`timeout-minutes: 60`) with a 45-minute agent step: the pass runs the same agent on a heavier task than `/oc` (which now allows 90), and both the 2026-09-20 and 2026-10-18 runs died at exactly 30:00 mid-agent with no Weekly Wiki Update issue.
- **A rate-limit preflight gates the agent.** The wiki pass now fails fast when the anonymous core quota is unreadable or `<= 1` instead of spending a job on an action that cannot start.
- **The marker push has credentials and an identity.** The wiki clone is a separate repo, so the step installs `GH_TOKEN` (`secrets.GH_PAT`), runs `gh auth setup-git`, sets `user.name "LSantha"` / `user.email "LSantha@users.noreply.github.com"`, skips cleanly when the marker is unchanged, and no longer masks a real push failure with `|| true`. Before this the marker was stuck at 2026-10-04: the clone had no credentials ("could not read Username") and then no identity ("Author identity unknown"), both hidden by `|| true`.

**Permissions:** `id-token: write`, `contents: write`, `issues: write`. `timeout-minutes: 60`.

## Stall Watchdog (`watchdog.yml`)

Workflow `Stall watchdog`, scheduled every 15 minutes (`cron: '*/15 * * * *'`) plus manual dispatch. Calls `.github/scripts/watchdog.js`, a **trigger re-emitter** rather than a second state machine. It reads runner state and the Actions runs API and, only when a wakeup was provably lost, re-posts the trigger a human would (`/run`, `/orchestrate`, or the marker-deduped CI-heal `/oc fix`) and removes a leaked `orchestrator/locked` label. It never advances a phase, merges, or labels a ticket, so every existing guard still applies. Dry-run by default; see [[Agent-Issue-Pipeline]] for the evidence rules, cooldown/attempt cap and fail-closed read.

## Key Components

| Component | File | Purpose |
|-----------|------|---------|
| `ant.yml` | `.github/workflows/ant.yml` | `Java CI` — build, test, boot32, boot64, heal |
| `auto-triage.yml` | `.github/workflows/auto-triage.yml` | `Auto Triage` — receptionist |
| `triage.yml` | `.github/workflows/triage.yml` | `Triage` — read-only classification run |
| `opencode.yml` | `.github/workflows/opencode.yml` | `opencode` — the build agent |
| `ticket-runner.yml` | `.github/workflows/ticket-runner.yml` | `Ticket Runner` — per-ticket state machine |
| `orchestrator.yml` | `.github/workflows/orchestrator.yml` | `Task Orchestrator` — batch coordination |
| `watchdog.yml` | `.github/workflows/watchdog.yml` | `Stall watchdog` — 15-minute lost-wakeup recovery |
| `pages.yml` | `.github/workflows/pages.yml` | MkDocs deployment |
| `wiki-update.yml` | `.github/workflows/wiki-update.yml` | Weekly wiki maintenance |
| `jnode.properties` | `.github/qemu/jnode.properties` | QEMU build configuration |
| `menu-cdrom.lst` | `.github/qemu/menu-cdrom.lst` | Local GRUB menu for manual QEMU boots (no `cmd=halt`) |
| `menu-ci-32.lst` / `menu-ci-64.lst` | `.github/qemu/` | GRUB menus injected by the CI boot jobs |
| `opencode-post-step.js` | `.github/scripts/opencode-post-step.js` | Report scanners, `agent/*` label decision (incl. `agent/blocked` on preflight failure), evidence-gated closure |
| `opencode-trigger.js` / `triage-trigger.js` | `.github/scripts/` | Trigger and triage-gate predicates shared with the workflow `if:` expressions |
| `ticket-runner.js` | `.github/scripts/ticket-runner.js` | Per-ticket multi-turn state machine |
| `orchestrator-helpers.js` | `.github/scripts/orchestrator-helpers.js` | Shared REST helpers, verdict parsing, merge-safety gate, base-currency check, `mergeSubject`, verified `mergePR` |
| `model-config.js` | `.github/scripts/model-config.js` | Role → model/effort mapping (`coding`, `review`, `triage`) |
| `orchestrator.js` | `.github/scripts/orchestrator.js` | Batch orchestration logic |
| `trusted-author.js` | `.github/scripts/trusted-author.js` | Allowlist and bot detection shared by the runners and workflow guards |
| `watchdog.js` | `.github/scripts/watchdog.js` | Evidence-based trigger re-emitter (dry-run by default) |
| `prepare-commit-msg` | `.github/hooks/prepare-commit-msg` | Multi-source `Assisted-by:` trailer + agent co-author strip |
| `sync-labels.js` | `.github/scripts/sync-labels.js` | Label bootstrap CLI |
| `tests/*.test.js` | `.github/scripts/tests/` | 329 `node:test` unit tests (Node 24) |
| `AGENTS.md` | `.github/AGENTS.md` | 304-line pipeline spec |

## Gotchas

- **The OpenCode action is pinned, with per-step timeouts.** All three agent workflows use `anomalyco/opencode/github@v1.19.6` (no `@latest`) and per-step `timeout-minutes` (85/15/45); `workflow-opencode-pin.test.js` guards the wiring.
- **ISO caching** — `opencode.yml` caches the ISO build. If build scripts or Java files change, the cache key hash changes and a rebuild occurs. Stale caches can cause boot failures.
- **QEMU boot timeout** — `boot32`/`boot64` get 300 s per attempt and one retry. The retry exists because a transient stall on an otherwise good ISO failed a PR; do not remove it to "speed up" failures without first making the boot deterministic. `boot32-L2` gets 1800 s because a TCG L2/L2 boot is much heavier.
- **Mauve timeout is a hung-guest ceiling, not a runtime budget.** The VM is stopped at the halt marker, so raising 1800 s does not slow a green run; lowering it turns a slow but healthy fast-list run into zero results.
- **Wiki auto-push** — the wiki-update workflow clones `.wiki/` as a separate git repo. Changes must be pushed explicitly from within `.wiki/`, not via the main repo's auto-push. See [[Changelog]].
- **Concurrency groups** — `ant.yml` and `wiki-update.yml` cancel in-progress runs; `triage.yml`, `ticket-runner.yml`, `orchestrator.yml` and `watchdog.yml` do NOT cancel (runs must complete). Choose carefully when adding new workflows.
- **Agent pushes use the PAT, not `GITHUB_TOKEN`.** `opencode.yml` checks out with `persist-credentials: false` and installs `GH_PAT` as the https extraheader. A `GITHUB_TOKEN` push is attributed to `github-actions[bot]` and GitHub parks the PR's Java CI run in `action_required`, stalling the loop.
- **Agent models are selected per role, not only by the workflow default.** `.github/scripts/model-config.js` maps `coding` to `opencode/mimo-v2.6-flash-free` (from 2026-12-02) and both `review` and `triage` to `opencode/deepseek-v4.1-flash-free` (at `max` effort). Mimo exposes no effort variant, so `MODEL_VARIANTS` lists it as `""` and the job sends no variant; review still sends `max`. `opencode.yml` still carries `OPENCODE_MODEL` as a fallback and exports the selected role model/variant into the job; `triage.yml` and `wiki-update.yml` pass the DeepSeek model as `with: model`. A per-run `<!-- MODEL: -->` override is limited to `allowedModels()`. See [[Agent-Factory-Controls]].
- **The ant builder heap is 2G, overridable with `JNODE_MAXHEAP`.** Boot-image generation OOM'd at the old 768M ceiling on the 64-bit image; `build.sh` now defaults to `-Xmx2G` and `build.bat` sets `JNODE_MAXHEAP=2G` when unset. See [[Build-System]].
- **A stale base refuses the merge.** `checkBaseCurrency()` runs before MERGE (including `--force`) and before auto-merge; a branch that does not contain the base tip records `merge_refused_base_stale` and returns to REVIEW/HUMAN_REVIEW. The documented escape is the GitHub UI merge button.
- **Permissions** — agent workflows need `id-token: write` for OIDC and `contents: write` for wiki cloning. `triage.yml` deliberately has neither, which is what makes a push impossible.
- **Workflow run names are load-bearing** — `ticket-runner.js` extracts the issue number from `Triage #123 - title` in `workflow_run.display_title`. Renaming the workflow breaks auto-start after triage.
- **A merge that returns 204 or an unparseable body is not a failure** — `mergePR` re-fetches the PR and requires `merged === true`. See [[Agent-Issue-Pipeline]].
- **US-ASCII everywhere.** The only exception is the em dash (`—`, U+2014) in the `opencode.yml` run name; `.github/AGENTS.md` renders it as a plain hyphen. See [[Code-Conventions]].
- **Two CI-heal producers share one marker.** `ant.yml heal` and `ticket-runner.js postCiFixOnce` both post, deduped by `<!-- CI-HEAL:<sha7> -->`.
- **Only failure/timed_out heal.** `heal` requires `!cancelled()` and `handleJavaCICompletion` ignores `cancelled`; a cancelled run is not a defect to fix.
- **Boot jobs retry once, not indefinitely.** A genuinely broken ISO still fails after two 300s attempts and uploads the serial log.

## Related Pages

- [[Agent-Issue-Pipeline]] — Deep dive on the triage/ticket-runner/orchestrator state machines, labels, and gates
- [[Agent-Factory-Controls]] — Model routing, compare-route capability, base-currency guard and `mergeSubject`
- [[Build-System]] — Ant build targets and BootImageBuilder
- [[Testing]] — JUnit tests, black-box command tests, and boot testing
- [[Boot-Log]] — Serial output used by boot job verification
- [[Boot-CD-ROM-Builder]] — The combined 32+64-bit ISO the boot jobs consume
- [[Architecture]] — System layers and CI integration points
