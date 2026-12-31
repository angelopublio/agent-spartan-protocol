# Spartan Portable Handoff Protocol

## Table of contents

1. [Purpose](#purpose)
2. [Normative language](#normative-language)
3. [Actors and artifacts](#actors-and-artifacts)
4. [Fundamental invariants](#fundamental-invariants)
5. [Round lifecycle](#round-lifecycle)
6. [Task artifact contract](#task-artifact-contract)
7. [Repository layout](#repository-layout)
8. [Design material](#design-material)
9. [Review and completion](#review-and-completion)
10. [Handoff contract](#handoff-contract)
11. [Authorization and mutations](#authorization-and-mutations)
12. [Allowed and forbidden capabilities](#allowed-and-forbidden-capabilities)
13. [Failure and recovery](#failure-and-recovery)
14. [Scope admission test](#scope-admission-test)

## Purpose

Spartan is a host-neutral protocol for human-mediated continuity between coding-agent sessions. It coordinates information through a durable Markdown task artifact. It does not coordinate processes.

The protocol MAY recommend, record, and hand off the next step. It MUST NOT initiate, supervise, resume, retry, or guarantee execution by another agent.

## Normative language

`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` are normative requirements. Descriptive status and phase values do not create an executable state machine.

## Actors and artifacts

- **Human operator:** starts every round, chooses every host, and manually transfers every handoff.
- **Current host agent:** the one authenticated agent accountable for one bounded round.
- **Target repository:** the repository in which the requested work occurs.
- **Task artifact:** one Markdown file at `spartan/tasks/NNNN-<slug>.md` containing the current continuation state.
- **Round:** one foreground interaction in one current host.
- **Role:** the responsibility assigned to the current or next round.
- **Evidence:** concise, reproducible facts supporting a claim, such as a command and its outcome.
- **Handoff:** one short English prompt that references the task artifact and names the next bounded action.

## Fundamental invariants

1. Repository files, the current diff, and check results are implementation truth.
2. The task artifact is handoff truth.
3. Conversation history is ephemeral and MUST NOT be required for continuation.
4. The human operator MUST initiate every platform or model transfer.
5. A round MUST have one accountable current host agent.
6. Spartan MUST NOT create or depend on hidden operational state.
7. Persisted protocol content and generated handoffs MUST be English.

## Round lifecycle

The current host agent MUST:

1. Resolve the target repository and read its applicable instructions.
2. Locate an explicitly referenced task artifact, continue one unambiguous active task, or create a new task from the template.
3. Classify the task type, risk, current role, and recommended next role.
4. Perform one bounded, useful unit of work within the user's current authorization.
5. Run relevant checks already supplied by the target repository when practical.
6. If the round is writable, update the task artifact with the current continuation state. If the round is technically read-only, return the structured result defined in "Review and completion" and write nothing.
7. If the round is writable, return one handoff, ask one blocking human question, or issue a completion notice. A technically read-only review or verifier round is complete when it returns the structured result; it does not issue a persisted envelope.

The lifecycle describes expected behavior. No daemon, transition engine, event fold, scheduler, or background process enforces it.

## Task artifact contract

The task artifact MUST be readable without conversation history. It MUST use the template fields and sections or an equivalent superset that remains concise.

Controlled values:

- `status`: `active`, `blocked`, `completed`
- `phase`: `investigating`, `planning`, `implementing`, `reviewing`, `verifying`, `complete`
- `task_type`: `investigation`, `planning`, `implementation`, `review`, `verification`
- `risk`: `routine`, `material`, `high-impact`
- roles: `human-operator`, `investigator`, `planner`, `implementer`, `reviewer`, `independent-reviewer`, `verifier`, `arbiter`
- verdict: `PENDING`, `APPROVED`, `CHANGES_REQUESTED`, `BLOCKED`

Artifacts created before this version use the earlier `APPROVE` and `CHANGES` spellings. Those artifacts remain valid as historical record, and a reader MUST accept both spellings.

The artifact MUST contain the current objective, scope, constraints, acceptance criteria, decisions, work completed, evidence, review state, blockers, and next action. Its filename MUST use the immutable `NNNN-slug.md` creation-order convention, and its frontmatter MUST include `created_at` and `updated_at` dates.

The frontmatter `protocol` value is a passive Semantic Version birth-stamp copied from the package template when the task is created. It has no runtime behavior and MUST NOT trigger version negotiation, network checks, migration, or rewrites of existing tasks. Spartan MUST NOT use this metadata to version or otherwise modify an adopting repository.

The frontmatter `handoff_id` and `next_handoff_id` fields hold the task's handoff identifier state: `handoff_id` is the high-water mark of the highest identifier this task has ever accepted, and `next_handoff_id` is the identifier of the envelope currently proposed in `Next Handoff`, or `none` when no proposal is outstanding. Both default to `none` on task creation. A handoff identifier is `HX-` followed by a digit run that is either exactly three digits or four-or-more digits whose first digit is not `0`, with a numeric value of at least 1 - `HX-001` through `HX-999`, then the unpadded widened form from `HX-1000` onward. `HX-000` and any non-canonical padding or short form are not valid identifiers. A task created before this field existed has neither field present and is a legacy artifact under the handoff contract's migration rule.

The artifact MUST NOT become:

- a conversation transcript;
- a complete stdout capture;
- an append-only event history;
- an immutable ledger;
- a database or queue;
- a projection of another source of state;
- an executable state machine.

Except for the [frozen phase record](#effective-review-limit), stale detail SHOULD be compacted when it no longer helps the next round. Evidence SHOULD identify the command or observation and the outcome, not reproduce unbounded output.

The artifact MUST NOT contain credentials, tokens, private keys, session material, or unnecessary personal data. When evidence could expose sensitive content, record a safe description and the outcome instead.

### Plan scope

A plan describes the work; it does not do it.

- The Objective states the goal in one sentence, together with the smallest deliverable that meets it. Apart from the [frozen phase record](#effective-review-limit), Decisions cover only choices the implementer cannot make alone; everything else is left to the implementer.
- A plan MUST NOT pre-compute the work. Figures measured from data, such as counts, sizes, or totals, are produced during implementation by a committed script or a recorded command that the implementation review can re-run. Neither a decision nor an acceptance criterion asserts a measured figure. A figure the human supplies is an input and MAY appear in the decision that uses it.
- Observations outside the task's goal, such as design, navigation, content quality, or tooling, go to the `## Notes for the human` section. They never become decisions, criteria, or blocking findings.

## Repository layout

Spartan writes only under `spartan/` in the target repository, except for the one explicitly
authorized case in "Graduating a settled standard." Three names are reserved:

- `spartan/tasks/` MUST hold task artifacts and nothing else.
- `spartan/design/` MAY hold a task's design material, as defined below. It is optional; a
  repository whose rounds settle nothing about presentation never creates it.
- `spartan/docs/` MUST NOT be created. Documentation that the repository maintains and that must
  stay true as the code changes belongs to the repository's own documentation location, written in
  an explicitly authorized round.

Any other output too large for the task artifact is a round deliverable and lives at
`spartan/<kind>/<slug>.md`, where the producing task names `<kind>`. A round deliverable MUST be
named in the producing task's Scope and referenced from its Work Completed. It is never handoff
state: the task artifact remains handoff truth, and removing every deliverable MUST leave the task
files understandable.

## Design material

A round MAY produce design material: what the task raises or settles about how information is
presented - a brief for a screen, a layout or component choice, a state vocabulary, a question left
open for a designer. It lives at `spartan/design/<slug>.md`.

Design material is a round deliverable. Its producing task MUST name the design-material path in its
Scope and reference it from its Work Completed. The design-material file MUST name the task artifact
that produced it and MAY additionally cite decision tasks it draws on.

A presentation decision a round makes stays in that task's Decisions by default. It becomes a file
in `spartan/design/` only when it is too large for the task artifact to stay concise, or when it is
addressed to a reader outside the round, such as a designer or a later implementation round.

Design material is point-in-time. It is true as of the task that produced it and is not maintained
afterwards. `spartan/design/` MUST stay flat, and design material MUST NOT be edited after its
producing task completes; revised material is a new file with its own slug, produced by a new task.
The directory carries no version suffix, index, or currency marker, because design material is
reached from the task that produced or consumed it rather than by browsing.

Design material MUST be readable without conversation history, MUST state already-settled decisions
as settled and closed to reopening, MUST state what is out of scope, and MUST list the questions
deliberately left open. It MUST NOT contain credentials or unnecessary personal data.

`spartan/design/` is outbound only. What an external design host returns is product material
governed by the target repository's own conventions, so this protocol does not name a location for
it. Two rules apply instead: the returned design MUST NOT be stored anywhere under `spartan/`, and
the task that consumes it MUST record in its Evidence where it landed, or how to reach it when it
lives outside the repository.

### Graduating a settled standard

An interface standard that is settled and must stay true as the product changes - typography,
sizing, colour, markup and class conventions, base layout, component patterns - is maintained
documentation. It MUST NOT live under `spartan/`.

When a round settles such a standard, it belongs in the repository's own design documentation. The
round MUST write to the home the repository already uses, such as a component workshop, a
design-token file, a style configuration, or an existing design document, and MUST NOT create a
second home beside it. Only when the repository has no such home does the round propose creating
one. This protocol names no path for it.

Graduation is the only case in which a Spartan round writes outside `spartan/`, and it requires
explicit human authorization for that round. A round MUST NOT create or update the outside file on
its own initiative. It records the proposal in the task artifact and requests authorization through
the existing routes for a missing authority: a blocking human question, or a handoff naming
`human-operator` as next role.

The request MUST state:

- the proposed path outside `spartan/`;
- whether it is a creation or an update, and for an update, which existing home was found;
- what content graduates to it;
- what stays in `spartan/design/`.

The last two are the substance of the request: the human is approving a split between maintained
documentation and point-in-time material, and cannot judge it without seeing both sides.

Design material in `spartan/design/` SHOULD reference those standards rather than restate them, so
that a standard has one copy that can be corrected once.

## Review and completion

A review or verifier round MUST produce exactly one explicit verdict: `APPROVED`, `CHANGES_REQUESTED`, or `BLOCKED`. An absent or ambiguous verdict is not approval.

A round is **technically read-only** when its host, session, sandbox, or launcher cannot write repository files, and **writable** otherwise. The distinction is a property of the execution, not of the role name. `reviewer`, `independent-reviewer`, and `verifier` may run either way.

A technically read-only review or verifier round owns a return value, never a file. Its entire deliverable is a structured result in its final response: exactly one verdict from the vocabulary, its findings, the evidence behind them, and the host, model, effort, and vendor attribution it actually ran. Returning that result satisfies the round completely. It consumes its handoff, applies the compare-before-change test, and reports a mismatch instead of acting. It does not set `handoff_id`, does not set or clear `next_handoff_id`, and does not touch `## Next Handoff`.

The artifact MUST carry an explicit verdict before the task can complete. The next explicitly authorized writable round persists the returned result in one atomic edit: it transcribes the verdict unchanged and the findings faithful in substance, attributed to the reviewing execution and marked as adopted rather than authored; sets `handoff_id` to the identifier the read-only round consumed; updates `current_role`, `next_role`, `phase`, `status`, and `updated_at`; and either issues one new envelope or clears the proposal. Advancement happens once for the whole round. Persistence validates the result (one vocabulary verdict, identified execution, matching identifier) and MUST NOT silently rewrite a verdict. Worked examples live in [review-persistence.md](review-persistence.md).

A producer round MUST NOT write into a `## Review` section it is responsible for while that section shows `Verdict: PENDING`; the section is filled only by the explicitly authorized writable round that persists an adopted verdict, and until then its body stays the shipped placeholder — the three lines `Verdict: PENDING`, `Findings:`, and `- None recorded.` and nothing else. This requires no change to any pre-existing PENDING body. Relatedly, `phase` is descriptive and does not track `task_type`: a `task_type: planning` artifact keeps `phase: planning` until the writable round that persists the plan-review verdict, so `phase: reviewing` while `task_type` is still `planning` is malformed; an implementer MAY set `phase: reviewing` on a `task_type: implementation` artifact before its review.

A reviewer SHOULD remain read-only unless the human explicitly authorizes changes for that round. That sentence is review discipline, not a write prohibition that conflicts with persistence. A fresh-context or cross-vendor review is advisory independence, not a technically enforced guarantee.

An independent review SHOULD run in a different host - and preferably a different vendor - than the one that produced or last modified the work under review, because a host reviewing its own output shares its blind spots. The same preference applies to a re-review after fixes: prefer a host other than the one that applied them. This preference is advisory; the human chooses the host and MAY override it.

### Convergence and arbitration

A review loop exists to converge on work that meets its goal, not to exhaust every observation.

- A finding is **blocking** when it would change what the producer builds or would leave an acceptance criterion unverifiable. Every other finding is a **note**. A reviewer labels each finding as one or the other. Notes are persisted with the adopted review and shown to the human; notes alone MUST NOT withhold `APPROVED`.
- From the second review of the same phase on, a reviewer checks whether each earlier blocking finding is resolved and whether its correction broke anything else. A new finding in text or code the correction did not touch is reported only when it is blocking.
- A correction round fixes a finding by deleting or tightening the text or code the finding names before adding any. When a fix must add a decision, criterion, or mechanism, the round says why.

Plan and implementation reviews have independent limits and counts. Each phase starts at zero. Count each distinct adopted reviewer handoff for that phase once. During migration also count [eligible legacy reviews](#legacy-review-counting). Corrections, arbitration, incomplete results and `BLOCKED` do not spend a cycle. A `BLOCKED` verdict stops for the `human-operator`.

#### Effective review limit

Resolve each phase independently before its first review, in this order:

1. Use the project's explicit positive integer for the phase. Only a confirmed unset value permits inheritance of a positive integer default declared by a tool the project authorizes to run the loop.
2. If the project leaves the limit unset and no authorized default exists, record **manual mode**. A human may continue reviews without a numeric limit. No review count triggers arbitration.
3. An invalid value or an unverifiable source needed for resolution MUST stop the task for the human. A missing required schema, failed read or denied permission never establishes absence. A manual project that declares no configuration mechanism needs no runtime or schema.

The authorized writer MUST freeze an initial record for each phase in `## Decisions` no later than persistence of its first review. Record the phase, limit (or manual mode), source and policy version (a stable identifier for the resolution rules). Examples:

- `Plan review limit: 3 (source: runtime default, policy: review-v1)`
- `Implementation review limit: manual (source: none, policy: review-v1)`

The initial record and any [manual changes](#manual-phase-changes) are protected task state. No round may edit, move, compact, remove or replace any of these records. Manual changes MUST be appended as separate entries in `## Decisions`. Project configuration changes apply only to new review phases. Restarts and runtime installation leave an open phase's recorded policy intact.

#### Legacy review counting

**Phases already in progress.** Only a phase that predates policy freezing and lacks a frozen record may adopt it at the next authorized persistence. Verify the phase history and freeze the resolved policy with the prior count and the references counted below. Count any newly adopted review once, separately. Preserve earlier outcomes and authorizations. If `BLOCKED` remains the current outcome, stop for the human. Do not stop again for a historical `BLOCKED` whose resolution the phase history confirms. Never reset the count or issue a retroactive arbitration. If history is uncertain, a required record is missing or the prior count already exhausts the new limit, stop for the human before further review.

During migration, count a review recorded directly by an authorized legacy reviewer exactly once under the same cycle rules as an adopted review. Verify the reviewer's identity and authority, the task and phase, the verdict and the supporting evidence. Preserve the original authorship and wording. Do not relabel the entry as adopted or change how new read-only reviews are persisted.

Use the task, phase and handoff ID to identify the review. If a legacy entry predates IDs, cite a unique, stable reference to the original evidence without inventing an ID. Count copies, later adoptions and migration retries only once. If identity, evidence or conflicting accounts prevent a reliable count, stop for the human.

#### Manual phase changes

Only the human operator may change the effective policy of an open phase. Record the change explicitly in that task's `## Decisions` as a separate entry. Include the phase, operator, reason, previous and new settings, policy version, consumed count and the review boundary where the change takes effect. Use `human override` as the new source. Preserve the original record, every earlier change and all review and decision history.

Before applying a change, verify both its origin and the operator's authority. The evidence MUST establish that the identified human approved this specific change and had authority over this task and phase. The entry's own fields, including the operator name and `human override` source, cannot establish provenance or authority on their own. If either cannot be verified, retain the previous policy and stop for human reconciliation.

Apply the latest valid entry only to future reviews. Finish and persist any review in flight under its existing policy before applying the change. Never revise a prior outcome, reopen a closed phase, undo a pending or completed arbitration, reset counts or extend an independent authorization. A change alone issues no handoff.

A new setting must be manual mode or a positive integer. If a new numeric limit is at or below the consumed count, stop for the human without arbitration. If the change is invalid or ambiguous, retain the previous policy and stop for the human. Only a subsequent review under the new limit can trigger arbitration.

#### Review outcome

An approval advances the phase. An experiment budget or limited human grant cannot change the policy. If authorization for a correction or arbitration is exhausted, stop for the `human-operator`. For `CHANGES_REQUESTED`:

- In manual mode, the human decides whether to authorize another correction. Never issue or accept an arbitration handoff in this mode.
- Below the effective limit, return the work to its producer if authorized. Repeated findings on the same decision never trigger arbitration.
- Only the review that reaches the effective limit can send the phase to its bound `arbiter`. Without a binding or authority to proceed, stop for the `human-operator`.

Before issuing or accepting an arbitration handoff, verify the phase binding, the effective limit for that review, and the phase history, including migrated reviews. The count must equal the limit and the final review must have requested changes. Reject a premature, repeated or unverifiable arbitration. On a stop, the authorized writer records `status: blocked`, `next_role: human-operator`, clears the proposal and sets `next_handoff_id: none`.

An `arbiter` round settles that loop from fresh context. It reads the artifact, the outstanding findings, and the corrections made against them; it classifies every outstanding finding as blocking or note; and it returns exactly one verdict:

- `APPROVED`: no outstanding finding is blocking. The phase advances as it would after a reviewer's `APPROVED`, with the notes persisted.
- `CHANGES_REQUESTED`: exactly one required change, stated with its success condition. The persisting round applies that change, runs the relevant checks, and the phase then advances without another review of that phase. If the change cannot be applied or a check fails, the task becomes `blocked` with `human-operator` next.
- `BLOCKED`: the outstanding findings need a human decision. The task becomes `blocked` with `human-operator` next.

An arbiter rules on the outstanding findings; it does not open a new review. It MAY add a finding only when that finding is blocking and lies in work the loop already covered. An arbiter round follows the same read-only return-value and persistence rules as a review round. Its execution SHOULD come from a vendor independent of both the producer and the reviewer of that phase; when it cannot, the round records why.

A task MAY become `completed` only when:

- every acceptance criterion is satisfied or explicitly waived by the human;
- relevant checks have recorded outcomes;
- every required review is `APPROVED`;
- no blocker remains;
- there is no required next action.

Otherwise the task remains `active` or `blocked`.

A task MAY also be closed as `completed` when its remaining work has been fully absorbed by another task; record which task absorbed it and treat the folded acceptance criteria as satisfied under that task.

## Handoff contract

An incomplete, unblocked **writable** round MUST return exactly one short human-transferable prompt. It MUST:

- reference the current task's own `spartan/tasks/NNNN-<slug>.md`, never another task's file;
- name one next role;
- state one bounded action and its success condition;
- require the same task file to be updated;
- request one next handoff or a completion notice;
- avoid repeating architecture, history, or requirements stored in the task artifact;
- be written in English;
- be delivered as two separate text blocks: first a "Recommended execution" block for the human, then the prompt block to pass to the next host.

A technically read-only review or verifier round MUST NOT return a persisted handoff. It returns the structured result instead. The writable successor in "Review and completion" issues the next envelope.

The "Recommended execution" block is advisory. The human MAY override any part of it. It MUST state the recommended host with a one-phrase reason, one concrete model and one concrete effort or reasoning level (for example "GPT-5 Codex, reasoning effort high" or "Claude Opus, extended thinking"), and the invocation style. Generic phrases such as "the best available model" do not satisfy the contract; when the exact model on the human's plan is unknown, name the most likely model and add one fallback phrase.

The prompt block contains only the prompt itself, with no execution metadata, so the human can paste it unchanged: as the skill argument when invoking the host's skill token, or directly when the target host has no skill support.

The invocation style MUST match what the recommended host supports, determined by capability rather than by host name. A host that exposes a skill token receives that token: `$spartan` for Codex, `/spartan` for Cursor, and `/spartan` for Claude Code (`/spartan:spartan` when installed under a plugin namespace). A host that discovers skills from `SKILL.md` but exposes no invocation token receives the prompt with the skill named in it. Only a host without skill support receives the direct prompt. A handoff MUST NOT pair a recommended host with another host's invocation token, and MUST NOT route a skill-capable host to the direct prompt merely because it is not named here.

The advisory block MUST include `- Permission: read-only | writable` so a reader can tell which shape the prompt assumes. Inferring permission from the role name is not allowed.

A prompt addressed to a read-only round MUST NOT contain `update the same task file`, `record your verdict`, `Return only the next handoff` as a write or envelope instruction, or any build, formatting, code-generation, snapshot, fixture, or install step. It states that the round returns the structured result and changes nothing. It may name only checks the repository proves read-only. A write failure from a check the round could not run is not a product defect and is not grounds for `BLOCKED`.

A prompt for a review, verifier, or arbiter round is the shipped prompt for that role (see [review-persistence.md](review-persistence.md)). The producer MAY add at most one sentence naming what changed since the previous review of the same phase and which findings that change addresses. It MUST NOT add tests to run, checklists, figures to re-run, questions to answer, or other instructions on what to look for: the reviewer decides how to review, and every added instruction is a new place to find fault.

A writable follow-up prompt names one of persist only, correct only, or persist and correct, and never leaves the reader to infer it.

Recommended writable shape:

```text
Recommended execution (human decides):
- Host: <Codex | Claude Code | other authenticated host, with a one-phrase reason>
- Model and effort: <one concrete model, one concrete effort level, optional fallback phrase>
- Role: <next-role>
- Handoff: HX-NNN
- Permission: writable
- Invocation: <the recommended host's own convention: `$spartan` for Codex, `/spartan` for Claude Code, the skill named in the prompt for a host that discovers skills without exposing a token, direct prompt otherwise>, passing the prompt block below as the argument
```

```text
Open `spartan/tasks/NNNN-<slug>.md` (handoff HX-NNN).

Act as <next-role>. <Perform one bounded action and state its success condition>.
Run the relevant repository checks and update the same task file.

Return only the next handoff, or a completion notice if no work remains.
```

The shipped read-only prompt shape is in [review-persistence.md](review-persistence.md).

The next role is encoded in three places that MUST agree: the frontmatter `next_role`, the role and its reason in the "Recommended execution" block, and the `Act as <role>` line in the prompt block. When the next step changes, regenerate the whole handoff as a unit; never edit one part and leave the others stale.

### Handoff identifier

An identified task (both `handoff_id` and `next_handoff_id` present, see "Task artifact contract") carries a compact monotonic handoff identifier so a stale envelope or a stale pasted prompt is detectable rather than silently applied. The prefix `HX-` is literal and only the number varies, in the canonical form "Task artifact contract" defines, starting at `HX-001`; tools and readers find the identifier in all three places by that form. A round never invents another prefix or numbering scheme. A legacy task (neither field present) is unaffected and keeps its old envelope shape exactly as written; only the pre-existing three-place role agreement above applies to it.

**Canonical envelope, scoped to an outstanding proposal.** A task has an outstanding proposal exactly when `next_handoff_id` is not `none`. While a proposal is outstanding, `## Next Handoff` MUST be the single canonical current envelope: exactly one such section, holding exactly two fenced blocks (advisory, then prompt), always regenerated whole. When there is no outstanding proposal (`next_handoff_id: none`), the section MUST NOT carry a handoff envelope: the round that clears the proposal MUST remove both fenced blocks in the same edit, and no `HX-NNN` occurrence MUST remain anywhere in the section. The section MAY still be omitted, reduced to a status line, or retained as a completion-notice suggestion (a "Recommended execution" and prompt pair introduced by a line beginning `Non-binding suggestion`, carrying no identifier and not opening the completed artifact).

**Placement.** The identifier is encoded in three places that MUST agree with `next_handoff_id`, alongside the existing role agreement:

| Value | Where it is written | Agreement test |
|---|---|---|
| Next role | frontmatter `next_role`; advisory `- Role:`; prompt `Act as <role>` | the three strings are equal |
| Proposed handoff id | frontmatter `next_handoff_id`; advisory `- Handoff:`; prompt `(handoff <id>)` on the `Open` line | the three strings are equal |
| Permission | advisory `- Permission:` | `read-only` or `writable`; regenerated with the whole block |
| Task file | the artifact's own filename; prompt `Open spartan/tasks/NNNN-slug.md` | the prompt path resolves to this artifact |

**Increment semantics.** On task creation both fields are `none`. A newly issued handoff sets `next_handoff_id` to one more than the higher of `handoff_id` and the previous `next_handoff_id`; identifiers increase monotonically within a task and are never reused, decremented, or renumbered. The identifier names the pasteable prompt text: regenerating an outstanding proposal keeps `next_handoff_id` only while the prompt block stays textually identical to the persisted one; any change inside the prompt block (its `Open` path, its `Act as <role>` line, its bounded action or success condition, or any other wording) MUST issue a higher identifier. A correction confined to the advisory block keeps the identifier, because the human pastes only the prompt block. A **writable** receiving round that accepts a matching (or absent, see below) identifier sets `handoff_id` to it before doing anything else; if it then issues another handoff it advances `next_handoff_id`, and if it leaves no outstanding proposal it sets `next_handoff_id: none` and clears the envelope. A technically read-only receiving round consumes the identifier and writes nothing; its writable successor adopts. Clearing a proposal MUST NOT lower the high-water mark: `handoff_id` MUST already equal the identifier being accepted before `next_handoff_id` is set to `none`.

**Compare before change.** A round started from a pasted prompt that carries an identifier MUST compare it with the artifact's `next_handoff_id` before making any change. If they match, proceed. If they differ, stop: make no change to the repository or the artifact, report the pasted identifier, the artifact's current `next_handoff_id`, and the artifact's current `Next Action`, and recommend re-running from the artifact's own current envelope. If the pasted prompt carries no identifier while the artifact proposes one, do not hard-stop: proceed under the artifact's current envelope. A writable round sets `handoff_id` to the artifact's `next_handoff_id` and records in Work Completed that the pasted prompt carried no identifier. A technically read-only round consumes that envelope and writes nothing. If both are absent, proceed as before this field existed.

**Write, then copy.** A **writable** round MUST write the envelope into the artifact first, then reproduce that persisted envelope verbatim in its final response, so the response is always a copy of the artifact rather than an independently authored text. A technically read-only round has no envelope to write. Whether the human's chat actually matches the artifact at the moment of pasting, and which of several past responses they pasted, are not deterministically checkable; the receiving round's compare-before-change step is the practical detector, applied at the point where a stale paste would otherwise be silently applied.

**Legacy migration.** A legacy task (neither field present) is valid as it stands and needs no retrofit; a round that only reads, completes, or blocks it without issuing a handoff adds nothing. The first round that issues a newly generated handoff on a legacy task upgrades it in one atomic edit: it adds both frontmatter fields (`handoff_id: none`, `next_handoff_id: HX-001`) and regenerates the whole `Next Handoff` section under these rules in the same edit. An edit that adds one field but leaves the old envelope lines standing, or the reverse, is a partial upgrade and MUST be finished, not left half-done.

A handoff MUST point at the current task's own continuation and MUST NOT hand off to work that a different active task already tracks. When a task's remaining work is fully absorbed by another task, close it as `completed` and note which task absorbed it, rather than leaving it `active` with a handoff that points at another task's file.

Spartan MUST NOT transmit or execute the handoff. The human chooses the next host and starts the next round.

A handoff MAY be executed by an external, human-installed tool; such a tool is outside this protocol and the protocol MUST NOT depend on it.

The recommended host is only a suggestion. A writable round SHOULD record, in its own outcome note (Work Completed or the review line), the host and model it actually used - even when they differ from the recommendation. A technically read-only round includes that attribution in its structured result and writes nothing. This keeps both the recommended and the executed host visible and lets the different-host review preference be audited. It is a single current-snapshot note per round, not a per-round execution log.

A completion notice MUST NOT leave the human without direction. It MUST state what was completed and its verdict or outcome, and then either:

- suggest the next step in the same two-block shape (a "Recommended execution" block and a prompt block), when follow-up work is identifiable from repository state, the roadmap, or explicit owner direction; or
- state explicitly that no follow-up work is identifiable.

A suggested next step is a recommendation for a possible new round or task, not a continuation of the completed task. The human still initiates it, and the suggestion MUST NOT invent scope the owner has not indicated.

When the completed work changed durable behavior or decisions, the completion notice SHOULD suggest a documentation round when one is identifiable. It SHOULD NOT make a documentation round a ritual for every completion.

When a round creates a repository's first Spartan task and the repository root contains neither `AGENTS.md` nor `CLAUDE.md`, the round's final response SHOULD include one advisory recommendation that the human create an `AGENTS.md` covering stack, dev/build/lint/test commands, and conventions plus a minimal `CLAUDE.md` that points to it, without creating those files or tracking suppression state.

For a completion notice, "the same two-block shape" reuses only the advisory "Recommended execution" block and the pasteable prompt block. It does not reuse the incomplete-task requirement to open and update the same task file. The prompt block MUST instead do one of the following:

- For a suggested new task, direct the human-started next round to create a uniquely numbered artifact from `assets/task-template.md` in `spartan/tasks/`. It MUST NOT open, reopen, or update the completed artifact.
- For an explicitly named existing `active` task, reference that active artifact and require that the next round update that active artifact. It MUST NOT update the completed artifact.

The completion suggestion remains advisory: the human MAY decline it, choose another host or model, or start no further round.

## Authorization and mutations

The current host agent MAY inspect files, inspect Git state, edit code, and run relevant existing checks when those actions are within the user's request and the host's normal authorization.

Commit, push, pull-request creation, merge, deployment, destructive changes, and other material external actions MUST occur only when explicitly requested for the current round. Spartan MUST NOT make them automatic consequences of protocol progression.

## Allowed and forbidden capabilities

| Area | Allowed | Forbidden |
|---|---|---|
| State | One readable task Markdown | Databases, `events.jsonl`, projections, ledgers, queues |
| Execution | Foreground work by the current host | Nested LLM APIs, CLIs, subprocesses, or cross-host calls |
| Continuity | Human starts the next round | Daemons, auto-resume, background workers |
| Failure | Record a blocker and safe evidence | Automatic retry, watchdog, polling, kill/resume |
| Concurrency | Human sequences rounds | Locks, leases, worker pools, concurrency coordination |
| Authentication | Existing host session | Credential, token, account, or login management |
| Models | Advisory role or host recommendation | API routing or quota-aware model selection |
| Security | Existing repository checks and guidance | Custom sandbox, policy engine, or secret scanner |
| Git | Inspect and edit in the authorized round | Automatic patch adoption, merge, push, or deployment |
| Review | Explicit human-readable verdict | Implicit approval or automatic adoption |
| Scheduling | Recommend a native host option | Spartan scheduler, loop, watcher, or timer |
| Logs | Concise command and outcome | Full stdout capture or conversation transcript |

Native host capabilities MAY be recommended as optional human choices. Spartan MUST NOT invoke, monitor, resume, normalize, or depend on them. Internal host behavior is outside the protocol; Spartan does not treat it as portable functionality.

## Failure and recovery

Recovery is manual by design:

1. The interrupted host stops.
2. The human opens a host and invokes Spartan again.
3. The new current host reads the task artifact, repository state, and applicable instructions.
4. The new round records any uncertainty rather than inventing missing history.

Spartan does not guarantee exactly-once work, patch identity, crash recovery, or replay. Requirements for those guarantees belong in a separate runtime or workbench.

## Scope admission test

A proposed feature belongs in the portable protocol only when every answer is yes:

1. Can it be expressed using Markdown instructions or templates?
2. Does it finish in the current foreground session?
3. Does a human still initiate every platform transfer?
4. Is the task Markdown the only durable protocol state?
5. Is manual continuation from that Markdown sufficient after failure?
6. Does it work without API keys, daemons, locks, queues, or subprocesses?
7. Does it guide behavior without claiming technical enforcement?

The deletion test is decisive:

> If the skill is removed, do the task files remain understandable, and can the work continue manually?

If not, the feature belongs in a runtime or workbench, not in Spartan Portable Handoff Protocol.
