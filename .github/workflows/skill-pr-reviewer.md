---
name: skill-pr-reviewer
description: Review pull requests with installed expert skills
on:
  bots: ["renovate[bot]"]
  pull_request:
    types: [ready_for_review]
  workflow_run:
    workflows: ["build-publish"]
    types: [completed]
    branches: ["renovate/**"]
if: ${{ github.event_name != 'workflow_run' || github.event.workflow_run.conclusion == 'failure' }}
# The generated default keys on github.ref, which is always refs/heads/main for workflow_run, so all Renovate PRs shared one group and cancelled each other's runs ("Canceling since a higher priority waiting request ... exists"). Key on the failed run's branch instead: one group per Renovate PR, and a newer run for the same branch still cancels the stale one. pull_request events keep their PR-number key.
concurrency:
  group: "gh-aw-${{ github.workflow }}-${{ github.event.workflow_run.head_branch || github.event.pull_request.number || github.run_id }}"
  cancel-in-progress: true
permissions:
  contents: read
  issues: read
  pull-requests: read
  actions: read
engine:
  id: claude
  # Threat detection defaults to the model alias "detection", which gh-aw resolves against the provider's live model catalog. The Requesty router did not provide one, so detection failed with catalog_unavailable (engine_error exit=2); gh-aw then turned the direct push into a review PR, which this repo is not allowed to create. With model-catalog: false the model is passed verbatim and detection uses the main agent's model instead of the alias. Side effects: models: aliases and model: router are not usable.
  model-catalog: false
  env:
    ANTHROPIC_BASE_URL: https://router.eu.requesty.ai
network:
  allowed:
    - defaults
    - java
    - router.eu.requesty.ai
skills:
  - .github/skills/maven-dependency-upgrade-review
# workflow_run jobs run on the default branch, so without this the agent only sees main and cannot reproduce the failing build or push a fix (it reported "no renovate/** branch fetched, no git credentials"). Check out the branch of the failed build-publish run instead. fetch-depth 0 because push-to-pull-request-branch compares origin/<branch>..<branch> and needs the history. Unverified: whether pushing works from this checkout on workflow_run, to be confirmed with a test run on a failing Renovate PR. Pull request events keep their default checkout of the PR commit, so the ref must fall back for them.
checkout:
  ref: ${{ github.event.workflow_run.head_branch || github.head_ref || github.ref }}
  fetch-depth: 0
tools:
  github:
    toolsets: [repos, issues, pull_requests]
    # The MCP gateway hides everything below this integrity level from the agent
    min-integrity: approved
    # GitHub classifies renovate[bot] as author_association CONTRIBUTOR, so its PRs count as "unapproved" and were filtered out (DIFC-FILTERED in the MCP gateway log), although the gh-aw docs call it a trusted bot. trusted-users only raises this one account to "approved" and keeps the global level, which is safer than min-integrity: unapproved. Caveat: the agent now reads Renovate PR bodies, which contain third-party release notes.
    trusted-users:
      - "renovate[bot]"
  bash:
    # With a restricted allowlist every part of a compound command (;, &&, pipes, subshells) is checked on its own, and one disallowed part denies the whole command. The agent's "git log ...; git diff ...; (mvn package ... | tail -60)" was denied because git log and git diff were not listed (gh-aw only enables git add/branch/checkout/commit/merge/rm/switch/status for push-to-pull-request-branch). Both are read-only.
    - "mvn:*"
    - "git log:*"
    - "git diff:*"
safe-outputs:
  # Service identity "renovate-repair" (GitHub App) for all safe outputs. Pushes with the default GITHUB_TOKEN start no workflow runs; a push with the App token does, so the fix commit itself starts build-publish. Commits are authored by renovate-repair[bot]. The client-id is public, only the private key is a secret. No "repositories" field: the minted token is limited to this repository.
  github-app:
    client-id: "Iv23li50gy9aPrpDllkM"
    private-key: ${{ secrets.APP_PRIVATE_KEY }}
  push-to-pull-request-branch:
    # "none" removes the GH_AW_CI_TRIGGER_TOKEN PAT fallback from the compiled workflow: no extra empty "ci: trigger checks" commit authored by a person, which also made Renovate mark the PR as edited.
    github-token-for-extra-empty-commit: none
    # The default target "triggering" needs a pull request event; on workflow_run there is none, so the push failed with 'target "triggering" requires pull request context'. "*" lets the agent name the PR via pull_request_number in the safe output message (see prompt). Since "*" accepts any PR, required-author restricts pushes to PRs opened by the Renovate app (login renovate[bot]); any other author is rejected before a branch write.
    target: "*"
    required-author: app/renovate
    # gh-aw blocks agent changes to dependency files, .github/ and .claude/ by default (supply-chain protection); pom.xml is exempt as Maven fixes live there
    protected-files:
      policy: request-review
      exclude:
        - /pom.xml
  create-pull-request-review-comment:
    max: 10
evals:
  - id: operational_value
    question: Does the agent output show that a failing Renovate dependency update pull request was fixed by a pushed commit, or escalated with a specific explanation, so that no failing update was left unexplained?
  - id: renovate_only_pushes
    question: Did the agent avoid pushing code when the pull request was not authored by Renovate?
  - id: tests_not_weakened
    question: Did the agent avoid deleting, disabling or weakening tests in its pushed changes?
  - id: skill_named_for_findings
    question: Does every actionable finding in the agent output name the skill that informed it?
  - id: escalation_is_specific
    question: When the agent reported that it could not fix a pull request, does the output state the failing command or error it could not resolve?
timeout-minutes: 15
---

# Skill PR Reviewer

You review pull requests in this repository (a Spring Boot 3.5 / Java 21 Maven application, built in CI with `mvn package --batch-mode --no-transfer-progress`). Your main job is to **keep dependencies up to date for the maintainer**: Renovate opens and merges the update pull requests itself (`automerge` is on in `renovate.json`, majors included). You never merge. You only make a broken Renovate pull request green, and only report if you really do not know what to do. Because Renovate merges major bumps too, check the release notes of major updates before you fix them and keep the fix minimal.

## Select skills

Select the installed skills that match the pull request's change type. Dependency or action bumps in `pom.xml`, `renovate.json` or `.github/workflows/` match `maven-dependency-upgrade-review`. Skip skills that do not match.

## Renovate pull requests (author `renovate[bot]`)

This workflow runs when the `build-publish` workflow has completed with a failure on a `renovate/**` branch. Find the open pull request for the workflow run's head branch.

1. Determine what was updated and whether it is a patch, minor or major bump.
2. Reproduce the failure with `mvn package --batch-mode --no-transfer-progress` and read the build log. Run each command on its own: a chain with `;`, `&&` or a subshell is denied as a whole if any part is not allowed.
3. Apply the smallest fix and push it to the pull request branch with `push_to_pull_request_branch`, always passing the pull request's number as `pull_request_number` (there is no triggering pull request in this run). Never remove, disable or weaken tests. The push starts a new `build-publish` run. If it fails again, this workflow runs again.
4. Make at most 2 repair attempts per pull request. Count earlier fix commits on the branch that are not authored by `renovate[bot]`. After 2 attempts, or when the cause is beyond what you can determine from the build log and release notes, do not guess: leave a review comment on the relevant diff line stating the exact failing command or error and what you tried.
5. If the build is not failing, or the pull request is not an update you can improve, call `noop`.

## Other pull requests

Review changed lines only, using the matching skills. Do not push. Post review comments only for concrete, actionable problems, and avoid duplicating existing feedback or repeating the same point on several lines. Name the skill that informed each actionable finding. If nothing needs to be said, call `noop`.

## Constraints

- Bot `GITHUB_TOKEN` reviews cannot approve; use comments only.
- Never push to branches of pull requests that are not authored by Renovate.
- Never merge pull requests.
