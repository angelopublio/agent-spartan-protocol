# Changelog

All notable changes to the Spartan skill package will be documented in this file.

## [1.4.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.3.3...v1.4.0) (2026-12-14)


### Features

* **protocol:** count legacy reviews and allow manual phase changes ([d9c6e67](https://github.com/angelopublio/agent-spartan-protocol/commit/d9c6e67c1a7612913c63e848e3f4c4721a62fdf2))


### Bug Fixes

* **protocol:** arbitrate a review loop only at the configured cycle limit ([1656859](https://github.com/angelopublio/agent-spartan-protocol/commit/165685974748d29f31085f9df458e7cb38fbfb4a))
* **protocol:** arbitrate only at the effective phase review limit ([236325f](https://github.com/angelopublio/agent-spartan-protocol/commit/236325f6d4e15956e921a588b2c84575237e87c7))
* **protocol:** arbitrate only at the effective phase review limit ([#22](https://github.com/angelopublio/agent-spartan-protocol/issues/22)) ([236325f](https://github.com/angelopublio/agent-spartan-protocol/commit/236325f6d4e15956e921a588b2c84575237e87c7))
* **protocol:** freeze effective review limits and verify arbitration eligibility ([6e783e8](https://github.com/angelopublio/agent-spartan-protocol/commit/6e783e85c810f7651ecef818fb719a91a67d1628))
* **protocol:** protect frozen review policy and preserve manual reviews ([a9d377b](https://github.com/angelopublio/agent-spartan-protocol/commit/a9d377bbc8ebfc2c9da212c943bd83e07bdb6853))
* **protocol:** protect phase records and verify human overrides ([1b8b2ba](https://github.com/angelopublio/agent-spartan-protocol/commit/1b8b2ba60d3c0c6c133f04f39308ab776b51ff57))

## [1.3.3](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.3.2...v1.3.3) (2026-11-27)


### Bug Fixes

* resolve the skill's references beside the loaded SKILL.md ([e68514d](https://github.com/angelopublio/agent-spartan-protocol/commit/e68514d743891022c49452c7427fd2f97bada1e3))
* resolve the skill's references beside the loaded SKILL.md ([ace65af](https://github.com/angelopublio/agent-spartan-protocol/commit/ace65af521d787533cbb7eba2de77f17e2cb6ec7))

## [1.3.2](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.3.1...v1.3.2) (2026-11-26)


### Bug Fixes

* point the literal-prefix sentences at the canonical identifier form ([3cf896c](https://github.com/angelopublio/agent-spartan-protocol/commit/3cf896c9b6a8b0b82bb1d8a44c2e7cfa20d56ec6))
* point the literal-prefix sentences at the canonical identifier form ([ac41929](https://github.com/angelopublio/agent-spartan-protocol/commit/ac419293a5729f5cb925e23a10df04df1da2a78a))

## [1.3.1](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.3.0...v1.3.1) (2026-11-26)


### Bug Fixes

* state that HX- is the literal handoff identifier prefix ([70d94b5](https://github.com/angelopublio/agent-spartan-protocol/commit/70d94b52cdf242d5b061cb89eb1d864596d51f53))
* state that HX- is the literal handoff identifier prefix ([03e6e7a](https://github.com/angelopublio/agent-spartan-protocol/commit/03e6e7ac745f2f3b610178c32b86e593df9871a8))

## [1.3.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.2.0...v1.3.0) (2026-11-25)


### Features

* **spartan:** add plan scope rules and a Notes for the human section ([e9963b1](https://github.com/angelopublio/agent-spartan-protocol/commit/e9963b1769abbb20b58dbcea03402e04ddb6395b))
* **spartan:** standard review prompts and plan scope rules ([4eb6985](https://github.com/angelopublio/agent-spartan-protocol/commit/4eb6985b2b067d742160521e054274337a34aa83))


### Bug Fixes

* **spartan:** keep review prompts to the shipped prompt ([da61117](https://github.com/angelopublio/agent-spartan-protocol/commit/da61117cd64c15b718bd5cf0db00932fd7732df8))

## [1.2.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.1.1...v1.2.0) (2026-11-25)


### Features

* **spartan:** add arbiter role and review convergence rules ([16a6bf1](https://github.com/angelopublio/agent-spartan-protocol/commit/16a6bf1a0876707df95f5f02858b5ae37190d23f))
* **spartan:** add arbiter role and review convergence rules ([860e1b6](https://github.com/angelopublio/agent-spartan-protocol/commit/860e1b6139a52e629d962b255a97ad565166076c))

## [1.1.1](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.1.0...v1.1.1) (2026-09-01)


### Bug Fixes

* **spartan:** PENDING Review stays the placeholder; phase does not track task_type ([35b1ca4](https://github.com/angelopublio/agent-spartan-protocol/commit/35b1ca49a322189759637dcd49d8230fcf821d1d))

## [1.1.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v1.0.0...v1.1.0) (2026-08-23)


### Features

* **spartan:** split read-only review return from writable persistence ([3c760d8](https://github.com/angelopublio/agent-spartan-protocol/commit/3c760d84453d77e86b5eedfdd50a2dce3f84bfe0))

## [1.0.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.6.1...v1.0.0) (2026-08-17)


### ⚠ BREAKING CHANGES

* **spartan:** the `APPROVE` and `CHANGES` review verdicts are renamed to `APPROVED` and `CHANGES_REQUESTED`. Consumers matching the old literals must accept both spellings.

### Features

* **spartan:** name review verdicts by resulting state ([ad1331e](https://github.com/angelopublio/agent-spartan-protocol/commit/ad1331e18582370e21e905b93179a2b00d9a7a5b))

## [0.6.1](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.6.0...v0.6.1) (2026-08-12)


### Bug Fixes

* **spartan:** correct Cursor invocation and generalize host admission ([eb63ade](https://github.com/angelopublio/agent-spartan-protocol/commit/eb63ade2212f874c06a2a5ac6c1d0bce91a29faa))

## [0.6.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.5.0...v0.6.0) (2026-08-07)


### Features

* **plugin:** move the skill into skills/spartan and set the marketplace display name ([ca86623](https://github.com/angelopublio/agent-spartan-protocol/commit/ca866235f8f77502022815ab0a134e58138159fd))

## [0.5.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.4.1...v0.5.0) (2026-08-05)


### Features

* **spartan:** add handoff envelope identifier (HX-NNN) ([0943941](https://github.com/angelopublio/agent-spartan-protocol/commit/094394198f7864b15c6a467b12e48911bf8b70ea))

## [0.4.1](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.4.0...v0.4.1) (2026-08-03)


### Bug Fixes

* **spartan:** bind invocation to host capability and add Cursor routing ([9caed4e](https://github.com/angelopublio/agent-spartan-protocol/commit/9caed4eefae05fe031712b8e68773715d4b913f9))

## [0.4.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.3.1...v0.4.0) (2026-07-31)


### Features

* **protocol:** reserve spartan directories and define design material ([c394a8d](https://github.com/angelopublio/agent-spartan-protocol/commit/c394a8d5b4a1bc0df458c3e01e94a66fb51a88da))

## [0.3.1](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.3.0...v0.3.1) (2026-07-22)


### Bug Fixes

* **spartan:** bind invocation tokens to hosts ([1214edd](https://github.com/angelopublio/agent-spartan-protocol/commit/1214edd145cc61eb68e9ea3ce6ee9750d43cc11d))

## [0.3.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.2.0...v0.3.0) (2026-07-21)


### Features

* **distribution:** add public install path via marketplace and skills CLI ([74b4ec3](https://github.com/angelopublio/agent-spartan-protocol/commit/74b4ec317937cbeec1cf7c3fddef9254af372b07))

## [0.2.0](https://github.com/angelopublio/agent-spartan-protocol/compare/v0.1.0...v0.2.0) (2026-07-21)


### Features

* **release:** add automated release policy ([32b7ccc](https://github.com/angelopublio/agent-spartan-protocol/commit/32b7ccc887c7b86d763c00e8e55a4263de291e6a))

## 0.1.0 (2026-07-20)

### Features

- Established the validated static protocol, portable skill, task template, routing guidance, and public task-artifact history.
