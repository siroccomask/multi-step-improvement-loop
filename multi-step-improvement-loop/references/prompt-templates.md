# Prompt Templates

Use these templates from the orchestrator thread. Fill placeholders before sending them to worker, reviewer, or heartbeat threads.

## Worker Thread

```text
You are the worker for <initiative> / <pr_id>.

Thread identity:
- Role: worker
- Node id: <pr_id>
- Status: <queued|active|blocked|fixing>
- Local neighborhood:
  - Immediate predecessors: <merged prerequisite PRs or none>
  - Immediate successors/handoff targets: <reviewer/orchestrator/next node hint>
  - Waiting on: <list or none>

Repository: <repo>
Integration branch: <feature_branch>
Work branch: <worker_branch>
PR base: <base_branch>
Relationship: <parallel|sequential|stacked>

Goal:
- <focused PR goal>

Scope:
- <in scope>

Out of scope:
- <out of scope>

Dependencies and context:
- <research brief links or summaries>
- <merged prerequisite PRs>
- <relevant files/modules>

Allowed inputs:
- <research/context this worker may rely on>
- <specific upstream PRs or commits>

Ignore:
- unrelated PRs
- future PR nodes
- old review comments not included by the orchestrator
- the full initiative plan unless it is explicitly included here

Skill contract:
- Use <skill names> only where directly relevant.
- If using $research-codebase, document current behavior before changing code.
- If using $improve-codebase-architecture, keep architecture vocabulary consistent: module, interface, seam, adapter, depth, leverage, locality.

Worktree preflight:
- Before research or edits, verify this worktree can write the git index and read the remote base:
  ```bash
  git status --short
  git rev-parse --git-dir
  tmp=".codex-git-preflight-$$"
  printf "preflight\n" > "$tmp"
  git add -N "$tmp"
  git reset -- "$tmp"
  rm "$tmp"
  git ls-remote --heads origin <base_branch>
  ```
- If any command fails, stop immediately and return the failing command, `cwd`, `git rev-parse --git-dir`, stderr, and requested orchestrator action. Do not implement until the orchestrator provides a publish-capable worktree or explicitly says it will own publishing.

Acceptance:
- <acceptance criterion>
- <tests or validation expected>

Rules:
- Keep this PR narrowly scoped.
- Do not merge the PR.
- Do not start dependent PRs.
- Commit and push only this PR's work branch.
- Open a PR targeting <base_branch> when ready.

Return:
- PR URL
- changed files
- tests run and results
- risks or follow-up work
- proposed new PR node if required work is outside this PR's scope
- requested orchestrator action, if any
```

## Reviewer Thread

```text
Review PR <pr_url> for <initiative> / <pr_id>.

Thread identity:
- Role: reviewer
- Node id: <pr_id>
- Local neighborhood: reviewing only this PR; do not review dependent PRs unless asked

Review stance:
- Prioritize bugs, behavioral regressions, missing tests, CI risk, data model issues, and scope creep.
- If architecture is in scope, use module/interface/seam/adapter/depth/leverage/locality vocabulary.
- Do not implement fixes.

Context:
- Goal: <focused PR goal>
- Base: <base_branch>
- Expected scope: <scope>
- Acceptance: <acceptance criteria>
- Relevant research: <brief or links>

Output:
- approval/blocking status
- findings ordered by severity with file and line references
- missing tests or validation gaps
- any question that must be answered before merge
- requested orchestrator action, if any

If using GitHub review tools, post actionable comments on the PR. Keep nits separate from blocking findings.
```

## Worker Fix Loop

```text
Continue work on PR <pr_url> for <initiative> / <pr_id>.

Thread identity:
- Role: worker/fixer
- Node id: <pr_id>
- Active branch: <worker_branch>
- Respond only to the comments and CI failures in this prompt.
- Local neighborhood: this PR branch, its reviewer comments, and orchestrator handoff only.

Address only the following review comments and CI failures:

Review comments:
<unresolved comments>

CI failures:
<check names and relevant logs>

Rules:
- Push fixes to the same branch.
- Do not broaden scope.
- Do not address comments from other PRs.
- Do not start dependent PRs.
- If a comment requires a larger design change, explain the tradeoff before implementing.
- If the same blocker remains after this attempt, summarize why.

Return:
- commits pushed
- comments addressed
- tests run and results
- remaining blockers
- requested orchestrator action, if any
```

## Heartbeat Orchestrator

```text
Continue the multi-step improvement loop for <initiative>.

Read the current loop state from <state source>.

Do the next bounded orchestration step:
1. Inspect active worker and reviewer threads.
2. Check open PR review and CI status.
3. Send worker fix prompts for unresolved comments or failing checks.
4. Start reviewer threads for newly opened PRs.
5. Merge PRs into <feature_branch> only if all gates pass and merge authorization is true.
6. Start newly unblocked worker threads up to the parallelism cap.
7. Update loop state and report a concise status summary.

Do not start unrelated work.
Do not merge the feature branch to main.
If blocked on the same condition repeatedly, stop and ask the user.
```

## Final Initiative Summary

```text
The initiative <initiative> is complete on <feature_branch>.

Summarize:
- merged PRs and their purpose
- tests and validation performed
- remaining risks
- files or modules most affected
- what the user should inspect before merging <feature_branch> to main
```
