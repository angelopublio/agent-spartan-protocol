# Repository Instructions

## Language

- Write all repository documentation, skill instructions, templates, task artifacts, review verdicts, handoffs, configuration descriptions, and code comments in English.
- Conversation with the repository owner may occur in Portuguese, but persisted repository content remains English.
- This rule applies to `agent-spartan-protocol`. It does not force unrelated target-product user interfaces or localized content to use English.

Shared agent tooling and working conventions live in `~/Documents/DEV/agent-scripts`; read its `AGENTS.md` before anything (skip if missing).

## Product boundary

Spartan coordinates information, not processes. It may recommend, record, and hand off the next step. It must not initiate, supervise, resume, retry, or guarantee execution by another agent.

Keep the protocol static, host-neutral, human-mediated, and repository-local. Do not add runtime code, daemons, background workers, watchers, polling, schedulers, nested LLM execution, automatic cross-host calls, queues, locks, databases, event sourcing, authentication handling, credential projection, model-quota routing, custom sandboxing, automatic patch adoption, or automatic external actions.

## Sources of truth

- Repository files, the current diff, and check results are implementation truth.
- The task files of [Spartan tasks](#spartan-tasks) are handoff truth.
- Conversation history is ephemeral and must not be required for continuation.

## Agent hosts

| Binding | Host | Account profile | Model | Effort |
| --- | --- | --- | --- | --- |
| planner | Claude Code | personal | claude-fable-5-2 | high |
| reviewer.plan | Antigravity | personal | gemini-4-neon | high |
| arbiter.plan | Grok Build | personal | grok-4.7 | high |
| implementer | Claude Code | personal | claude-opus-5-6 | high |
| reviewer.implementation | Codex | personal | gpt-6.3-astra | high |
| arbiter.implementation | Grok Build | personal | grok-4.7 | high |

`personal` is an account profile alias resolved outside this repository. It is not an account or a credential.

This repository uses the workflows of [Agent Spartan Protocol for T3 Code](https://github.com/angelopublio/agent-spartan-protocol-t3code), an external tool that the human starts. The product boundary above is about the protocol and its skill, not about that tool.

## Spartan tasks

Review cycles: 3
Mid-task changes allowed: hosts
Implementation start: manual

Task files are written in English and live outside this repository, in the folder set by the local Git setting `spartan.opsRoot`. If it is not set, stop and ask the human.

In a task's `## Review`, each review and each arbitration of a plan is one heading, in exactly one of these forms, with its findings and execution below it:

```text
### <Plan|Implementation> review <n> of <limit>, HX-NNN: <APPROVED|CHANGES_REQUESTED>
### <Plan|Implementation> review not counted, HX-NNN: BLOCKED
### Plan arbitration, HX-NNN: <APPROVED|CHANGES_REQUESTED|BLOCKED>
```

`n` starts at 1 in each phase and has no gaps, and the section has no other `###` heading. When a review workflow started your round, it writes these entries itself. Edit the task file only if the round's prompt says so.

## Repository workflow

- Before starting work, agents SHOULD run `git pull --ff-only` when `git status --short` shows a clean working tree. If the tree is not clean, preserve the existing changes and do not pull.
- Every commit MUST follow Conventional Commits. Use the `feat`, `fix`, `docs`, or `chore` type, with an optional scope. Use `feat!:` or a `BREAKING CHANGE:` footer for a breaking change.

## Change discipline

- Prefer concise Markdown instructions, references, and templates.
- Keep the package root and the skill folder separate. `agent-skill/` holds packaging only (`.claude-plugin/plugin.json`, `CHANGELOG.md`, `version.txt`); everything the skill itself ships belongs under `agent-skill/skills/spartan/`. Do not add skill content at the package root: a plugin root reserves names such as `agents/`, `commands/`, `hooks/`, and `skills/`, and `skills/<name>/` is the layout every host discovers without a manifest hint.
- Keep `agent-skill/skills/spartan/SKILL.md` preferably below 200 lines.
- Do not add `src/`, a package manager manifest, runtime dependencies, or executable task tooling without an explicit decision to build a separate product.
- Host-specific notes, if later justified, must remain optional and documentation-only.
- A proposed feature belongs here only when it passes every scope test in `agent-skill/skills/spartan/references/protocol.md`.
