# Codex Delegation Skill

This skill is a base workflow for controller-side delegation.

It is meant to help one main Codex session act as the planner/reviewer/controller while a separate Codex CLI worker handles scoped tasks like:
- read-only investigations
- implementations
- reviews
- verification passes

## Important

This skill is not a full orchestration system.

It does not magically make Codex Desktop natively multi-agent.  
What it does is give your planning/controller agent a reusable delegation structure so you do less “mailman” work between planner and coder sessions.

## This Skill Is Meant To Be Customized

This is intentionally a base version.

Different people have different preferences for:
- how much context the worker should receive
- when to use a fresh worker vs resume an old one
- how strict prompts should be
- result note formats
- testing requirements
- review expectations
- project-specific rules and boundaries

So you should treat this as a starting point, not a final universal setup.

If you want it to fit your workflow better, feel free to ask your planning agent to customize it for you.

Examples:
- “Customize this skill for my repo structure”
- “Make the worker always write result notes in `/handoffs`”
- “Make implementation prompts stricter”
- “Default to fresh workers only”
- “Add my project’s architecture boundaries”
- “Add my preferred review format”

## Controller-Side Only

This skill is for the controlling/planning Codex session.

Do not ask the delegated worker to use this skill directly.  
Do not put the skill name in the worker prompt.

The controller should use the skill to decide:
- what to delegate
- whether to use a fresh or resumed worker
- how to structure the worker prompt
- how to verify the result afterward

The worker should receive a direct execution prompt.

## Codex CLI Requirement

This workflow depends on Codex CLI.

In some setups, Codex CLI may already be installed by default.  
That was the case for me, but that may not be true for everyone.

So before using this skill, check that Codex CLI is actually available on your machine.

At minimum, verify that commands like these work:

`codex --help`  
`codex exec --help`  
`codex exec resume --help`

If they do not work, install and configure Codex CLI first.

## Model Selection

This skill does not force a model by default.

The delegated worker model depends on:
- the model passed explicitly in the CLI command, or
- your Codex CLI config

So if you care about always using a specific model, tell your planning agent that you want to use model X or Y by default so it can update the relevant config file or make sure delegation commands pass the model explicitly.

Examples:
- “Use `gpt-5.3-codex` by default”
- “Always pass the model explicitly”
- “Update my config so delegation uses model X unless overridden”

If model choice matters a lot in your workflow, explicit model passing is the safest option.

## Recommended First Checks

Before relying on this skill, make sure:
- Codex CLI is installed and callable
- Codex CLI is authenticated
- `codex exec` works with a trivial prompt
- `codex exec resume` works if you want same-worker follow-ups
- your planning/controller agent knows whether to use a fixed default model or explicit `-m ...`

## Final Note

This skill is most useful when treated as:
- a delegation protocol
- a reusable controller pattern
- a base that should be adapted to your own projects and habits

If something feels too rigid or not well suited to your repo, ask your planning agent to tailor it.
