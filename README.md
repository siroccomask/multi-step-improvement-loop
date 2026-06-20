# Multi-Step Improvement Loop

A standalone Codex skill for coordinating multi-PR improvement work across worker and reviewer threads.

The skill describes an orchestration pattern where one Codex orchestrator session:

- breaks an initiative into focused PR nodes
- spawns worker threads to implement scoped changes
- spawns reviewer threads to inspect PRs
- listens for PR comments, review threads, CI failures, and new commits
- routes focused fix prompts back to the owning worker thread
- repeats review after fixes
- merges approved PRs into the configured target branch when gates pass

## Contents

- `multi-step-improvement-loop/` - the Codex skill folder
- `multi-step-improvement-loop.excalidraw` - a simple teaching diagram for the loop

## Install

Copy the `multi-step-improvement-loop` folder into your Codex skills directory.

For example:

```bash
cp -R multi-step-improvement-loop ~/.codex/skills/
```

Then use it in Codex by asking for the `multi-step-improvement-loop` skill.

## Diagram

Open `multi-step-improvement-loop.excalidraw` in Excalidraw to edit or present the workflow.
