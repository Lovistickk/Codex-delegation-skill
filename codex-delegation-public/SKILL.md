---
name: codex-delegation-public
description: Controller-side workflow for delegating tasks from the current Codex session to a separate Codex CLI worker. Use when one visible conversation should manage a hidden worker that handles investigation, implementation, review, or verification. Trigger for requests like "delegate this", "ask the dev", "run this in a fresh worker", or "resume the same worker".
---

# Codex Delegation Public

Use this skill in the controlling Codex session only.

Do not tell the delegated worker to use this skill.
Do not ask the delegated worker to read this skill.
Do not mention `$codex-delegation-public` in the worker prompt.

This skill is a controller protocol for:
- deciding whether to use a fresh or resumed worker
- crafting the worker prompt
- running `codex exec` or `codex exec resume`
- waiting for completion
- verifying the result externally

## Delegation Mechanism

This skill assumes the controlling agent has access to Codex CLI and can invoke worker sessions through terminal commands.

Concrete delegation commands:

- Fresh worker session:
  - `codex exec -m <model> --json -C <repo_or_target_dir> --dangerously-bypass-approvals-and-sandbox "<prompt>"`
- Resumed worker session:
  - `codex exec resume -m <model> --json --dangerously-bypass-approvals-and-sandbox <thread_id> "<follow_up_prompt>"`

Useful flags:
- `-m <model>`: force a specific worker model
- `--json`: emit machine-readable events, including the worker thread id
- `-C <dir>`: set the worker root directory for fresh sessions
- `--dangerously-bypass-approvals-and-sandbox`: let the worker run without interactive approval prompts in an already controlled environment

Important behavior:
- `codex exec` starts a new worker session
- `codex exec resume` continues an existing worker session
- `codex exec resume` does not take `-C`; use the controller shell working directory appropriately

If the environment uses the npm-installed Codex wrapper on Windows, the effective command may be:
- `& "$env:APPDATA\\npm\\codex.cmd" exec ...`
- `& "$env:APPDATA\\npm\\codex.cmd" exec resume ...`

## Required Environment Assumptions

Before using this skill, the controlling agent should verify:
- Codex CLI is installed and callable
- the CLI is authenticated
- a trivial `codex exec` run works
- `codex exec resume --help` works if follow-ups are needed

If model choice matters, either:
- pass `-m <model>` explicitly on every delegation, or
- ensure the CLI config already points to the intended default model

## What Future Agents Should Remember

This skill is not just policy. It is a reminder that the controlling agent can delegate through Codex CLI right now.

When a user asks to delegate, the controller can:
- start a new worker with `codex exec`
- resume an old worker with `codex exec resume`
- wait for completion
- inspect the JSON/thread id output
- verify the produced artifact afterward

## Session Strategy

- New task: use a fresh worker session.
- Same task follow-up: resume the same worker thread id.
- If the worker drifted or polluted scope, abandon that session and start a fresh one.

## Core Controller Rules

- Always pass the model explicitly when model choice matters.
- Prefer fresh sessions by default to avoid context pollution.
- Give the worker explicit authority:
  - `Read-only only. Do not implement.`
  - `You are authorized to implement now.`
  - `Review only. Do not edit.`
- Give the worker exact scope:
  - files
  - functions/areas
  - allowed outputs
- Require one concrete artifact whenever possible:
  - result note path
  - changed file list
  - exact verification commands
- Never trust the worker's final message alone. Verify the artifact, diff, or test result from the controlling session.

## Worker Prompt Rules

The worker prompt should be direct and execution-first.

It should contain:
- task type
- authority line
- objective
- exact file scope
- exact artifact path
- hard constraints
- completion requirements

It should not contain:
- menu choices
- meta discussion about delegation
- requests to choose a task type if one is already specified
- references to this skill

## Prompt Pattern: Read-Only Investigation

```text
You are authorized to complete this read-only investigation now. Do not ask for permission to proceed. Complete the task in this single run.

Task type: read-only investigation.

Objective:
- <one sentence objective>

Inspect only these files:
- <file A>
- <file B>

Inspect only these functions/areas:
- <function/area 1>
- <function/area 2>

Hard constraints:
- Do not modify production code.
- Do not modify tests.
- Do not modify docs except the single result note below.
- Only create or update this one result note file: <result note path>
- Communicate only in English.
- Do not implement a fix.
- Do not propose speculative fixes.

Required content for the result note:
- task type
- files inspected
- exact functions/areas inspected
- exact branch or branches found
- concise explanation of why those branches can cause the observed behavior
- owning layer/file conclusion
- open unknowns, if any

Completion requirements:
- Inspect the code files listed above before writing the note.
- Write the result note.
- Read the result note back to verify it exists.
- In your final message, explicitly state one of:
  - found one exact branch
  - found multiple exact branches
  - no exact branch found yet
```

## Prompt Pattern: Implementation

```text
You are authorized to implement now. Complete the task in this single run unless you hit a real blocker.

Task type: implementation.

Objective:
- <one sentence objective>

Files allowed to change:
- <file A>
- <file B>

Files to read before editing:
- <context file A>
- <context file B>

Hard constraints:
- Stay within the owning layer already identified by the controller/task brief.
- Do not broaden scope.
- Do not edit files outside the allowed list unless a true blocker makes it necessary.
- If blocked, do not continue with workaround edits outside scope.
- Write only in English.

Required output:
- one result note at <result note path>

The result note must include:
- what changed
- files changed
- verification run
- result
- open risks or blockers

Completion requirements:
- make the scoped changes
- run the required verification commands
- write the result note
- read the result note back to verify it exists
- in the final message, state whether the task is ready for review or blocked
```

## Prompt Pattern: Review

```text
You are authorized to perform a read-only code review now. Do not edit files.

Task type: review.

Review focus:
- bugs
- regressions
- architecture violations
- missing tests

Files in scope:
- <file A>
- <file B>

Required output:
- one review note at <result note path>

The review note must include:
- findings first, ordered by severity
- file references
- open questions or assumptions
- change summary only after findings

Completion requirements:
- inspect the scoped files
- write the review note
- read the review note back to verify it exists
- if there are no findings, say so explicitly
```

## Verification Checklist

After every delegation, verify from the controlling session:

- expected result note exists
- result note content matches the prompt contract
- expected changed files are the only changed files for scoped tasks
- expected tests actually ran if required
- worker thread id is recorded if follow-up may be needed

If any of those fail, treat the delegation as incomplete even if the worker claims success.
