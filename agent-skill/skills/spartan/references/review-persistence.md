# Review persistence and handoff ownership

Normative examples for the ownership rules in `protocol.md`. Each row maps one input
situation to exactly one required prompt shape, artifact edit, and identifier
outcome. Decide from the artifact and the returned result only.

A round is **technically read-only** when its host, session, sandbox, or launcher
cannot write repository files, and **writable** otherwise. The distinction is not
the role name. These rows apply to `reviewer`, `independent-reviewer`,
`verifier`, and `arbiter`.

## Read-only return value

A technically read-only review or verifier round is complete when it returns this
structured result and writes nothing:

- exactly one verdict: `APPROVED`, `CHANGES_REQUESTED`, or `BLOCKED`;
- findings and the evidence behind them;
- host, model, effort, and vendor attribution it actually ran.

It consumes the addressed identifier, applies compare-before-change, and reports a
mismatch instead of acting. It does not set `handoff_id`, does not set or clear
`next_handoff_id`, and does not touch `## Next Handoff`.

## Writable persistence

The next explicitly authorized writable round persists that result in one atomic
edit and advances the envelope once:

1. transcribe the verdict unchanged and the findings faithful in substance;
2. name the reviewing host, model, effort, and vendor;
3. mark the `## Review` entry as adopted, not authored;
4. set `handoff_id` to the identifier the read-only round consumed;
5. update `current_role`, `next_role`, `phase`, `status`, and `updated_at`;
6. either issue one new identifier with a fully regenerated envelope, or set
   `next_handoff_id: none` and clear the envelope.

`handoff_id` MUST already equal the consumed identifier before `next_handoff_id`
is set to `none`. Do not mint an identifier for the review being recorded.

A writable follow-up prompt names one authorization: **persist only**, **correct
only**, or **persist and correct** (persistence first, one advance).

## Prompt permission

The advisory block includes `- Permission: read-only | writable` and is
regenerated whole with Role, Handoff, and Permission.

A **read-only** prompt MUST NOT contain `update the same task file`, `record your
verdict`, `Return only the next handoff` as a write or envelope instruction, or
any build, format, generate, snapshot, fixture, or install step. It may name only
checks the repository proves read-only. A write failure from a check the round
could not run is not a product defect and is not grounds for `BLOCKED`.

A **writable** prompt keeps the requirement to update the same task file.

### Shipped read-only prompt

```text
Recommended execution (human decides):
- Host: Cursor (repository binds reviewer.plan to Cursor)
- Model and effort: claude-opus-5-thinking-high at high effort
- Role: reviewer
- Handoff: HX-004
- Permission: read-only
- Invocation: `/spartan`, passing the prompt block below as the argument
```

```text
Open `spartan/tasks/NNNN-slug.md` (handoff HX-004).

Act as reviewer. Review the plan as a whole. Return exactly one APPROVED, CHANGES_REQUESTED, or BLOCKED verdict with findings, evidence, and the host, model, effort, and vendor you actually ran. Change no repository file. Run only checks that write nothing. A write failure from a check you could not run is not a product defect.
```

### Shipped arbiter prompt

```text
Open `spartan/tasks/NNNN-slug.md` (handoff HX-021).

Act as arbiter. The review that reached this phase's effective review limit returned CHANGES_REQUESTED. Read the outstanding findings and the corrections made against them, classify each finding as blocking or note, and return exactly one verdict: APPROVED when none is blocking, CHANGES_REQUESTED naming exactly one required change with its success condition, or BLOCKED when a human decision is needed. Do not open a new review. Include the host, model, effort, and vendor you actually ran. Change no repository file. Run only checks that write nothing.
```

A re-review prompt is the same prompt with at most one added sentence, for example: `Since the previous review, D3 was rewritten to resolve F2 and F3.`

## Conformance set

Apply the [effective review limit](protocol.md#effective-review-limit) and [review outcome rules](protocol.md#review-outcome) during persistence. P-CHANGES and I-CHANGES assume an authorized correction below the limit. Unless specified otherwise, the indicated follow-up is authorized.

| ID | Input | Required outcome |
| --- | --- | --- |
| P-APPROVED | Plan review, read-only, returns `APPROVED`, consumed `HX-004`; artifact `handoff_id: HX-003`, `next_handoff_id: HX-004` | Reviewer writes nothing. Steady state: `handoff_id` still `HX-003`. Persist-only successor adopts `HX-004` into `handoff_id`, transcribes `APPROVED` as adopted, issues `HX-005` for `implementer` with `Permission: writable`. |
| P-CHANGES | Plan review, read-only, returns `CHANGES_REQUESTED`, consumed `HX-004`; same prior ids | Reviewer writes nothing. Persist-only successor adopts `HX-004`, transcribes `CHANGES_REQUESTED` as adopted, issues `HX-005` for `planner` with `Permission: writable`. |
| P-BLOCKED | Plan review, read-only, returns `BLOCKED`, consumed `HX-004`; same prior ids | Reviewer writes nothing. Persist-only successor adopts `HX-004`, transcribes `BLOCKED` as adopted, sets `status: blocked`, `next_role: human-operator`, `next_handoff_id: none`, clears the envelope. |
| I-APPROVED | Implementation review, read-only, returns `APPROVED`, consumed `HX-010`; artifact `handoff_id: HX-009`, `next_handoff_id: HX-010` | Reviewer writes nothing. Persist-only successor adopts `HX-010`, transcribes `APPROVED` as adopted, and either completes (`next_handoff_id: none`) or issues one new writable envelope. |
| I-CHANGES | Implementation review, read-only, returns `CHANGES_REQUESTED`, consumed `HX-010`; same prior ids | Reviewer writes nothing. Persist-and-correct successor first adopts `HX-010` and transcribes `CHANGES_REQUESTED` as adopted, then applies the named findings to product files, then issues **one** new identifier (`HX-011`) for the next review. Not two advances. |
| I-BLOCKED | Implementation review, read-only, returns `BLOCKED`, consumed `HX-010`; same prior ids | Reviewer writes nothing. Persist-only successor adopts `HX-010`, transcribes `BLOCKED` as adopted, sets `status: blocked`, `next_role: human-operator`, `next_handoff_id: none`, clears the envelope. |
| ADOPT | Returned result: `CHANGES_REQUESTED`, three findings, host Cursor, model `claude-opus-5-thinking-high`, effort high, vendor Anthropic, consumed `HX-004` | `## Review` reads `Verdict: CHANGES_REQUESTED`, findings faithful in substance, execution named, entry marked adopted. Verdict spelling unchanged. |
| VALIDATE | Returned result has no verdict, or names `HX-003` while artifact proposes `HX-004` | Do not persist. Record the discrepancy and stop. Do not rewrite a verdict. |
| STEADY | Read-only reviewer consumed `HX-013`; artifact still `handoff_id: HX-012`, `next_handoff_id: HX-013` | Not a stale paste. Documented gap between consumption and persistence. Writable successor adopts `HX-013` once. |
| AGREE | Any outstanding proposal after a writable regeneration | `next_role`, advisory `- Role:`, prompt `Act as <role>` agree; `next_handoff_id`, advisory `- Handoff:`, prompt `(handoff HX-NNN)` agree; advisory includes `- Permission:` as part of the whole block. |
| RO-CHECK | Read-only prompt that would have asked for a build or `npm test` that writes | Prompt names only read-only checks. An `EPERM` / `mkdtemp` write failure is not a product defect and is not `BLOCKED`. |
| PLACEHOLDER | Identified task; PENDING `## Review` section the current producer round is responsible for | Producer writes nothing in `## Review`; body remains the shipped placeholder — `Verdict: PENDING`, `Findings:`, and `- None recorded.` |
| LEGACY | Artifact `0001` or any identifier-less legacy task; pre-correction `## Review` written by the reviewer itself | No retrofit. Both verdict spellings remain valid historical record. No round rewrites or re-attributes an old `## Review`. |
| R-PROMPT | Producer issues a plan re-review after resolving F2 and F3 | Prompt is the shipped read-only prompt plus at most one sentence naming what changed and which findings it addresses. No added tests, checklists, figures to re-run, or questions. |
| L-DEFAULT | First plan review requests changes at `HX-004`, confirmed unset, authorized default 3, policy v1 | Freeze 3 from runtime default under v1. Adopt `HX-004` and issue `HX-005` for the planner. |
| L-OVERRIDE | First implementation review requests changes at `HX-010`, project 5, default 3, policy v1 | Freeze 5 from project under v1. Follow I-CHANGES. |
| L-INVALID | Before review, `handoff_id: HX-003`, project specifies 0, default 3 | Keep `HX-003`. Block for the human with no proposal. |
| L-UNREADABLE | Before review, `handoff_id: HX-003`, project read denied or required schema missing, default 3 | Keep `HX-003`. Block for the human with no proposal. |
| L-NONE | First plan review requests changes at `HX-004`, both sources confirmed absent, policy v1, human authorizes correction | Freeze manual mode with source none under v1. Adopt `HX-004` and issue `HX-005` for the planner. |
| L-MANUAL | Frozen manual phase, runtime installed later, arbiter proposed after `HX-016` | Reject arbitration. Keep `HX-016` and block for the human with no proposal. |
| L-FROZEN | Plan limit 3 frozen under v1, project changes to 5 under v2 before review 2, producer compacts the plan | Keep the original record unchanged in place and use 3. |
| L-INFLIGHT | Legacy plan has one adopted review `HX-002`. Next authorized adoption is `HX-004` requesting changes. Project limit 3 under v1. Correction authorized. | Freeze 3 from project under v1 with prior count 1 (`HX-002`). Adopt `HX-004` as review 2 and issue `HX-005` for the planner. |
| L-LEGACY | Authorized reviewer directly recorded a verified `CHANGES_REQUESTED` at `HX-002`. A later entry copies that result. | Count one review on migration and on retry. Keep the original attribution. |
| L-NO-ID | One verified, authorized legacy review requesting changes predates IDs. Its original evidence is uniquely identifiable. | Count once by evidence reference. Do not mint an ID. |
| L-CONFLICT | Two records disagree on the verdict for the same review. | Stop for the human without guessing the count. |
| L-EXCLUDED | A verified legacy reviewer recorded `BLOCKED` and it remains the current outcome. | Preserve attribution and stop for the human. Spend no cycle. |
| L-RESOLVED | A verified legacy review returned `BLOCKED`. The phase history confirms human resolution and a subsequent authorized `CHANGES_REQUESTED` below the limit. | Preserve both outcomes and their authorship. Count only the later review. Do not stop again for the resolved block. |
| L-PHASE | Plan approved on review 3 at `HX-006`, implementation authorized | Adopt `HX-006`, issue `HX-007` for the implementer and start implementation at zero reviews. |
| L-RAISE | After review 2 of 3 the operator records a verified change to 5 in this task. The runtime restarts and the writer compacts the plan. | Keep both records unchanged in place and retain count 2. Three reviews remain subject to authorization. |
| L-LOWER | After review 2 of 5 the operator sets the limit to 2 or 1. | Stop for the human. No retroactive arbitration. |
| L-PENDING | During review 2 of 5 the operator requests limit 3. Review 2 requests changes. | Persist review 2 under 5. Apply 3 prospectively with count 2. |
| L-UNVERIFIED | A complete `human override` entry raises 3 to 5. Only the entry identifies the operator and claims approval. | Retain 3 and stop for human reconciliation. |
| L-UNAUTHORIZED | The operator's identity is verified, but their authority covers a different phase. | Keep the previous policy and stop for human reconciliation. |
| L-INVALID-CHANGE | An operator enters 0 for an active limit of 3. | Retain 3 and stop for the human. |
| L-CLOSED | Operator requests a higher limit after phase approval. | Keep the phase closed and preserve its record. |
| L-EARLY | Incoming arbiter handoff `HX-017` after review 2 of 3 at `HX-016` | Reject `HX-017`. Keep `HX-016` and block for the human with no proposal. |
| L-ROUTE | Third plan review requests changes at limit 3, consumed `HX-020`, repository binds `arbiter.plan` | Adopt `HX-020` and issue `HX-021` for the read-only plan arbiter. |
| L-UNBOUND | Third plan review requests changes at limit 3, consumed `HX-020`, no plan arbiter | Adopt `HX-020` and block for the human with no proposal. |
| L-BELOW | Writable round persists the second plan review, `CHANGES_REQUESTED`, consumed `HX-016`; effective limit 3; the first and second reviews both raise blocking findings on decision D3; repository binds `arbiter.plan` | Successor adopts `HX-016`, transcribes the verdict as adopted, issues `HX-017` for `planner` with `Permission: writable`. No `arbiter` envelope: repetition below the limit is not a trigger. |
| L-BUDGET | Writable round persists the second plan review, `CHANGES_REQUESTED`, consumed `HX-016`; effective limit 3; the human authorized only one plan revision; repository binds `arbiter.plan` | Successor adopts `HX-016`, transcribes the verdict as adopted, sets `status: blocked`, `next_role: human-operator`, `next_handoff_id: none`, clears the envelope. No `arbiter` envelope. The independent authorization is exhausted. The effective review limit remains 3. |
| A-APPROVED | Plan arbitration, read-only, returns `APPROVED` with two notes, consumed `HX-021`; artifact `handoff_id: HX-020`, `next_handoff_id: HX-021` | Arbiter writes nothing. Persist-only successor adopts `HX-021`, transcribes `APPROVED` and both notes as adopted from the arbiter, issues `HX-022` for `implementer` with `Permission: writable`. |
| A-CHANGES | Plan arbitration, read-only, returns `CHANGES_REQUESTED` with one required change, consumed `HX-021`; same prior ids | Persist-and-correct successor adopts `HX-021`, transcribes the ruling as adopted, applies the one change, runs the relevant checks, then issues **one** new identifier (`HX-022`) for `implementer`. No further plan review. If the change cannot be applied or a check fails: `status: blocked`, `next_role: human-operator`. |
| A-IMPL | Implementation arbitration returns `CHANGES_REQUESTED` with one required change, consumed `HX-031` | Persist-and-correct successor adopts `HX-031`, applies the change, runs the relevant checks, and completes the task or issues one new writable envelope for work outside the reviewed phase. No further implementation review. |
| A-BLOCKED | Any arbitration returns `BLOCKED`, consumed `HX-021` | Persist-only successor adopts `HX-021`, transcribes `BLOCKED` as adopted, sets `status: blocked`, `next_role: human-operator`, `next_handoff_id: none`, clears the envelope. |

For every stop in the L-* cases, the authorized writer sets `status: blocked`, `next_role: human-operator` and `next_handoff_id: none` and clears the envelope. Each row has one outcome given its stated inputs, the task artifact and any returned result.

## Reviewer checklist

- [ ] Every P-* and I-* row states the return value, the writable edit, and the
      resulting `handoff_id` / `next_handoff_id` pair.
- [ ] A technically read-only round can satisfy every rule addressed to it without
      writing a file.
- [ ] Adopted entries name execution and read as adopted.
- [ ] Advancement is once per writable round; identifiers are never skipped or
      reused; the high-water mark is not lowered.
- [ ] Four-way role and identifier agreement plus `- Permission:` hold on every
      outstanding proposal.
- [ ] The shipped read-only prompt contains none of the forbidden write lines.
- [ ] A review prompt adds to the shipped prompt at most one sentence on what changed.
- [ ] Verify [legacy counts](protocol.md#legacy-review-counting) and [manual changes](protocol.md#manual-phase-changes) against the task history. Each L-* case has one outcome. Manual mode never permits arbitration.
- [ ] Every A-* case ends the phase through approval, one applied change or
      human intervention. No arbitrated phase returns to ordinary review.
