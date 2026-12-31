# Changelog

All notable changes to the Spartan skill package will be documented in this file.

## 1.4.0 (2026-12-14)


### Features

* **protocol:** count legacy reviews and allow manual phase changes


### Bug Fixes

* **protocol:** arbitrate a review loop only at the configured cycle limit
* **protocol:** arbitrate only at the effective phase review limit
* **protocol:** arbitrate only at the effective phase review limit
* **protocol:** freeze effective review limits and verify arbitration eligibility
* **protocol:** protect frozen review policy and preserve manual reviews
* **protocol:** protect phase records and verify human overrides

## 1.3.3 (2026-11-27)


### Bug Fixes

* resolve the skill's references beside the loaded SKILL.md
* resolve the skill's references beside the loaded SKILL.md

## 1.3.2 (2026-11-26)


### Bug Fixes

* point the literal-prefix sentences at the canonical identifier form
* point the literal-prefix sentences at the canonical identifier form

## 1.3.1 (2026-11-26)


### Bug Fixes

* state that HX- is the literal handoff identifier prefix
* state that HX- is the literal handoff identifier prefix

## 1.3.0 (2026-11-25)


### Features

* **spartan:** add plan scope rules and a Notes for the human section
* **spartan:** standard review prompts and plan scope rules


### Bug Fixes

* **spartan:** keep review prompts to the shipped prompt

## 1.2.0 (2026-11-25)


### Features

* **spartan:** add arbiter role and review convergence rules
* **spartan:** add arbiter role and review convergence rules

## 1.1.1 (2026-09-01)


### Bug Fixes

* **spartan:** PENDING Review stays the placeholder; phase does not track task_type

## 1.1.0 (2026-08-23)


### Features

* **spartan:** split read-only review return from writable persistence

## 1.0.0 (2026-08-17)


### ⚠ BREAKING CHANGES

* **spartan:** the `APPROVE` and `CHANGES` review verdicts are renamed to `APPROVED` and `CHANGES_REQUESTED`. Consumers matching the old literals must accept both spellings.

### Features

* **spartan:** name review verdicts by resulting state

## 0.6.1 (2026-08-12)


### Bug Fixes

* **spartan:** correct Cursor invocation and generalize host admission

## 0.6.0 (2026-08-07)


### Features

* **plugin:** move the skill into skills/spartan and set the marketplace display name

## 0.5.0 (2026-08-05)


### Features

* **spartan:** add handoff envelope identifier (HX-NNN)

## 0.4.1 (2026-08-03)


### Bug Fixes

* **spartan:** bind invocation to host capability and add Cursor routing

## 0.4.0 (2026-07-31)


### Features

* **protocol:** reserve spartan directories and define design material

## 0.3.1 (2026-07-22)


### Bug Fixes

* **spartan:** bind invocation tokens to hosts

## 0.3.0 (2026-07-21)


### Features

* **distribution:** add public install path via marketplace and skills CLI

## 0.2.0 (2026-07-21)


### Features

* **release:** add automated release policy

## 0.1.0 (2026-07-20)

### Features

- Established the validated static protocol, portable skill, task template, routing guidance, and public task-artifact history.
