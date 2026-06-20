# Loop State Schema

Use this schema for long-running initiatives. Keep it current after every thread action, PR status change, review, CI result, and merge.

```yaml
initiative: "<human-readable name>"
slug: "<initiative-slug>"
status: planning | active | blocked | complete
created_at: "<ISO timestamp>"
final_target_branch: main
integration_branch: "feature/<initiative-slug>"
merge_policy:
  orchestrator_may_merge_to_feature_branch: false
  user_merges_feature_branch_to_main: true
parallelism:
  max_active_workers: 2
  strategy: sequential-by-default

threads:
  orchestrator: "<current thread or omitted>"
  workers:
    pr1: "<thread id or pending worktree id>"
  reviewers:
    pr1: "<thread id or pending worktree id>"

prs:
  - id: pr1
    title: "<PR title>"
    type: implementation | research | test | stabilization | docs
    relation: sequential | parallel | stacked
    status: queued | active | pr_open | in_review | changes_requested | ci_failing | approved | merged | blocked
    branch: "codex/<initiative-slug>-01-<short-name>"
    base: "feature/<initiative-slug>"
    pr_url: null
    depends_on: []
    local_neighbors:
      predecessors:
        - "<immediate predecessor node id or merged PR URL>"
      successors:
        - "<immediate successor node id, if useful to mention>"
      handoff_targets:
        - "reviewer"
        - "orchestrator"
    waiting_on: []
    active_thread: null
    reviewer_thread: null
    git_preflight:
      status: not_run | passed | failed
      checked_at: null
      cwd: null
      git_dir: null
      remote_base_access: unknown | passed | failed
      failure: null
    next_action: "create worker thread"
    allowed_inputs:
      research:
        - "<research brief path or summary>"
      review_comments: []
      ci_failures: []
    skills:
      - research-codebase
    acceptance:
      - "<observable completion condition>"
    touched_modules:
      - "<module/path>"
    tests_expected:
      - "<test command or validation>"
    latest_state:
      worker_summary: null
      review_summary: null
      ci_summary: null
      blocker: null
    response_contract:
      worker_done_signal: "PR URL plus changed files, tests run, risks"
      reviewer_done_signal: "approval/blocking status plus findings"
      fixer_done_signal: "commits pushed, comments addressed, tests run, remaining blockers"
      requested_orchestrator_action: "optional local next action request, not authority to schedule"

events:
  - at: "<ISO timestamp>"
    actor: orchestrator
    event: "<what changed>"
```

## Status Rules

- `queued`: dependencies are not merged or the node has not started.
- `active`: worker thread exists and is implementing.
- `pr_open`: worker returned a PR URL.
- `in_review`: reviewer is active or GitHub review is pending.
- `changes_requested`: blocking review comments exist.
- `ci_failing`: at least one required check is failing.
- `approved`: review and CI gates pass but not merged.
- `merged`: PR has merged into its base.
- `blocked`: repeated blocker needs user input or external state.

## PR Graph Heuristics

- Mark a PR `parallel` only if it can merge in any order with sibling PRs.
- Mark a PR `sequential` when it should branch from the feature branch after dependencies merge.
- Mark a PR `stacked` when it must target another worker branch before that parent merges.
- Add a stabilization PR when the feature branch itself needs repair before more work can continue.

## Routing Rules

- `depends_on` defines structural order.
- `local_neighbors` is the only plan context a child thread normally receives.
- `local_neighbors.predecessors` contains immediate upstream work this node may rely on.
- `local_neighbors.successors` is optional and should include only immediate downstream work when it helps avoid scope creep or define handoff shape.
- `local_neighbors.handoff_targets` defines where this thread reports next: reviewer, worker, orchestrator, or user.
- `waiting_on` defines the current blocker for this node.
- `active_thread` is the only worker thread that should receive implementation or fix prompts for this PR node.
- `reviewer_thread` is the only reviewer thread expected to re-review unless the orchestrator explicitly starts a fresh review.
- `git_preflight` records whether the worker can write the git index and read its remote base before implementation. If it fails, do not let that worker edit files; recreate the worktree or make the orchestrator responsible for publishing before work continues.
- `allowed_inputs.review_comments` should contain only unresolved comments relevant to this node.
- `allowed_inputs.ci_failures` should contain only current failures from this PR branch.
- `next_action` is the orchestrator's instruction to itself; worker and reviewer threads should not choose it.
- Child threads may request an orchestrator action, but they do not schedule other threads directly unless the user explicitly wants a decentralized loop.
