# Change Log
All notable changes to this project will be documented in this file.

## v7.2.0 (2026-12-02)
### Changed
- [00b2d89](https://github.com/fabulator/eslint-config-fabulator/commit/00b2d89522eddc29e5886f82d320974c293f59cd) Disable unicorn rules prefer-logical-operator-over-ternary, prefer-simple-condition-first and prefer-includes-over-repeated-comparisons (#255)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v7.1.0 (2026-12-01)
### Changed
- [5a1a0fd](https://github.com/fabulator/eslint-config-fabulator/commit/5a1a0fd0485dd565560b3085f8e8a7100d4d0714) Relax eqeqeq, nullish coalescing, process exit and boundary types rules (#254)

* Changed: Relax eqeqeq, nullish coalescing, process exit and boundary types rules

- eqeqeq ignores comparisons with null (`== null` checks null and undefined)
- disable @typescript-eslint/prefer-nullish-coalescing
- disable unicorn/no-process-exit (servers exit on shutdown signals)
- disable @typescript-eslint/explicit-module-boundary-types
- disable no-unsafe-argument and no-unsafe-assignment in test files (expect matchers return any)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Changed: Use smart mode for eqeqeq

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v7.0.5 (2026-11-30)
### Fixed
- [26c9fa6](https://github.com/fabulator/eslint-config-fabulator/commit/26c9fa6781aa8449b906a1024260ab697b975448) Disable unicorn rules prefer-https and text-encoding-identifier-case (#253)

Autofix of prefer-https rewrites XML namespace URIs to https and breaks
output; text-encoding-identifier-case reports UTF-8 where it is correct
(XML, HTTP, HTML).


Claude-Session: https://claude.ai/code/session_01DQw8hyVyg6JjHvXph1RKBY

Co-authored-by: Claude <noreply@anthropic.com>

## v7.0.4 (2026-11-30)
### Fixed
- [cc00b39](https://github.com/fabulator/eslint-config-fabulator/commit/cc00b399a3254386461ed0d368b8c6ab8cc0643b) Disable unicorn rules (#252)

* Fixed: Disable unicorn rules prefer-module and no-incorrect-template-string-interpolation

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Fixed: Disable more opinionated unicorn rules

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v7.0.3 (2026-11-30)
### Fixed
- [38a49a3](https://github.com/fabulator/eslint-config-fabulator/commit/38a49a35a8cec1f40f77db33d89162b4824e48c1) Disable unicorn rules (#251)

## v7.0.2 (2026-11-30)
### Fixed
- [87d7b63](https://github.com/fabulator/eslint-config-fabulator/commit/87d7b63f4089706b0f96f2d66fc4f96ac8bc2342) Disable unicorn rules (#250)

## v7.0.1 (2026-11-30)
### Fixed
- [4c060d6](https://github.com/fabulator/eslint-config-fabulator/commit/4c060d6c0ba330008adc1b65d4337c7edea62220) Disable unicorn rule unicorn/no-await-expression (#249)

## v7.0.0 (2026-11-24)
### Changed
- [8bea450](https://github.com/fabulator/eslint-config-fabulator/commit/8bea450257b43d720a863cc94087c1f4d15bf818) BREAKING Stricter rules, unicorn instead of array-func, disable comments require description (#248)

- eslint-plugin-unicorn recommended (minus opinionated rules) replaces eslint-plugin-array-func
- @eslint-community/eslint-plugin-eslint-comments: disable comments need a description, key rules can't be disabled
- no-unused-vars in TS, no-non-null-assertion, prefer-nullish-coalescing, switch-exhaustiveness-check,
  consistent-type-imports/exports, explicit-module-boundary-types
- core: eqeqeq, curly, no-nested-ternary, no-param-reassign, prefer-const, prefer-template, object-shorthand
- size limits: max-lines, max-lines-per-function, complexity, max-depth
- import-x/no-cycle limited to maxDepth 10
- tests with fixtures (npm test), package.json files field

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v6.1.0 (2026-11-24)
### Fixed
- [2742a44](https://github.com/fabulator/eslint-config-fabulator/commit/2742a444067a61841fc50c7eea53a9c95446ce73) Apply Vitest rules only in projects that use Vitest (#247)

Projects testing with node:test got Vitest errors on *.test.js files and the autofix
rewrote node:test imports to vitest. Vitest rules are now enabled only when vitest
is resolvable from the project root.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v6.0.1 (2026-11-24)
### Fixed
- [3fd8792](https://github.com/fabulator/eslint-config-fabulator/commit/3fd8792ad28c313952e9e0d127fa1f5f655bee95) Publish to npm via trusted publishing (#245)

- semantic-release-config-fabulator 8 (semantic-release 26, npm trusted publishing via OIDC)
- workflow: id-token: write, persist-credentials: false so the release is pushed with GHUB_BOT_TOKEN
- workflow: actions/checkout v7, actions/setup-node v7, Node.js 26.13.1
- workflow: release only on master, concurrency, read-only default token, timeout, full git history
- normalize repository.url in package.json
- regenerate package-lock.json

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v6.0.0 (2026-11-24)
### Changed
- [453404c](https://github.com/fabulator/eslint-config-fabulator/commit/453404c29713bcdb41ea5cc4359ec5946f6363d4) Upgrade to ESLint 10 and strictest presets BREAKING (#244)

* Docs: Add CLAUDE.md with repository overview

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Changed: Upgrade to ESLint 10 and strictest presets BREAKING

- eslint and @eslint/js 10, peer dependency eslint ^10
- eslint-plugin-import -> eslint-plugin-import-x (rules import/* -> import-x/*)
- eslint-plugin-react -> @eslint-react/eslint-plugin strict / strict-type-checked (rules react/* -> @eslint-react/*)
- eslint-plugin-jsx-a11y -> eslint-plugin-jsx-a11y-x strict (rules jsx-a11y/* -> jsx-a11y-x/*)
- remove unused eslint-plugin-canonical
- array-func uses the "all" preset
- all warnings from presets are reported as errors
- import-x/no-unused-modules removed (no-op on ESLint 10)
- typescript 6.0, peer dependency typescript ^5 || ~6.0
- update remaining dependencies to latest versions

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [4da21cf](https://github.com/fabulator/eslint-config-fabulator/commit/4da21cfa926b20df37cc6d1daffb4827364e6551) Update Github Flow  dependency node to v24.14.1 (#227)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [7bce9cb](https://github.com/fabulator/eslint-config-fabulator/commit/7bce9cb20cbee9ecbd1d70fd88b3279bfa90a79b) Update Github Flow  dependency node to v24.14.0 (#225)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [02781a5](https://github.com/fabulator/eslint-config-fabulator/commit/02781a5645d9da2d08890c6cd4c9aaff7d1c3a92) Update Github Flow  dependency node to v24.13.1 (#224)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [7ff4594](https://github.com/fabulator/eslint-config-fabulator/commit/7ff4594e7e041bd64730546065e28159000fe61a) Update Github Flow  dependency node to v24.13.0 (#222)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [2f4b1ce](https://github.com/fabulator/eslint-config-fabulator/commit/2f4b1ced97fcae3769fb9fdbe07a1bf7a4457d13) Update Github Flow  dependency node to v24.12.0 (#220)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [84618e4](https://github.com/fabulator/eslint-config-fabulator/commit/84618e44eceabb49af609f90380866b969b4d120) Update Github Flow  dependency node to v24.11.1 (#216)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

### chore(deps)
- [28c1845](https://github.com/fabulator/eslint-config-fabulator/commit/28c18459063d013cce8d94779a67469d67035f16) changed: update github flow no_release dependency node to v24.22.3 (#243)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [31c41f8](https://github.com/fabulator/eslint-config-fabulator/commit/31c41f8e8a103fdb0c82830167d3047c9a815012) changed: update github flow no_release dependency node to v24.22.1 (#241)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [bd60a41](https://github.com/fabulator/eslint-config-fabulator/commit/bd60a41f2b188e829f5223371b01154b0a7c4c86) changed: update github flow no_release dependency node to v24.22.0 (#240)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [3e8a6cb](https://github.com/fabulator/eslint-config-fabulator/commit/3e8a6cb319d8c1ac9d9ac7af90de76d8fe3797af) changed: update github flow no_release dependency node to v24.21.0 (#239)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [b10ada7](https://github.com/fabulator/eslint-config-fabulator/commit/b10ada7c72252df15629e6c797ee24a34d4bb9dc) changed: update github flow no_release dependency node to v24.20.0 (#238)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [fbad67f](https://github.com/fabulator/eslint-config-fabulator/commit/fbad67f5729d7974ae600b54cb480e17859408f7) changed: update github flow no_release dependency node to v24.19.0 (#237)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [ebb9d98](https://github.com/fabulator/eslint-config-fabulator/commit/ebb9d984186733e8259d09d215760135e1e01ec1) changed: update github flow no_release dependency node to v24.18.1 (#236)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [46fe6f7](https://github.com/fabulator/eslint-config-fabulator/commit/46fe6f7a1d50ded9f8ef269713e85ddb4d3cea2a) changed: update github flow no_release dependency node to v24.18.0 (#233)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [7dcab4b](https://github.com/fabulator/eslint-config-fabulator/commit/7dcab4bbbb86c1ca9a6c6f7c6a2d3e25b9c28c77) changed: update github flow no_release dependency node to v24.17.0 (#232)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [176c7f9](https://github.com/fabulator/eslint-config-fabulator/commit/176c7f92295b1aea7f3d4782f74601a333c35eff) changed: update github flow no_release dependency node to v24.16.0 (#230)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [b23ae33](https://github.com/fabulator/eslint-config-fabulator/commit/b23ae336d2b29aae0254d731bf00f3a6a011e48c) changed: update github flow no_release dependency node to v24.15.0 (#228)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v5.3.2 (2025-10-31)
### Fixed
- [60b3217](https://github.com/fabulator/eslint-config-fabulator/commit/60b3217ce493c215bed58032fcc8a255e991cd17) Definition for react hook config

## v5.3.1 (2025-10-31)
### Fixed
- [b3fd9ad](https://github.com/fabulator/eslint-config-fabulator/commit/b3fd9ad4b7a8429cdd727a9a04b5fd4655d63fc7) Extension glob for typescript files

## v5.3.0 (2025-10-31)
### Changed
- [187757a](https://github.com/fabulator/eslint-config-fabulator/commit/187757ad8a6d1336ba5d2a5591e3ed06a8c315ed) Upgrade version of eslint-plugin-react-hooks
- [26beffc](https://github.com/fabulator/eslint-config-fabulator/commit/26beffce84d6a1740023ee58bbddff678f9cd9c9) Update Github Flow  dependency node to v22.21.0 (#213)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [cd1060e](https://github.com/fabulator/eslint-config-fabulator/commit/cd1060e4ea55540a8010caaa307d86b354848ae9) Update Github Flow  dependency node to v22.20.0 (#209)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [2e96dc1](https://github.com/fabulator/eslint-config-fabulator/commit/2e96dc1037d89c8d18f340aa37958a8f86f884ab) Update Github Flow  dependency node to v22.19.0 (#205)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [adf9e45](https://github.com/fabulator/eslint-config-fabulator/commit/adf9e45561b8143cc0026529af88de6f432b1991) Update Github Flow  dependency node to v22.18.0 (#202)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [8a56bca](https://github.com/fabulator/eslint-config-fabulator/commit/8a56bcab0ed8b2322a9923ee97a79939c038525d) Update Github Flow  dependency node to v22.17.1 (#200)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [52020bb](https://github.com/fabulator/eslint-config-fabulator/commit/52020bb29a6750794bd5c1872aadcaf0721e2df3) Update Github Flow  dependency node to v22.17.0 (#197)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [d48f3d0](https://github.com/fabulator/eslint-config-fabulator/commit/d48f3d0aaef338a025c972c6dc0dc209cc928676) Update Github Flow  dependency node to v22.16.0 (#193)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [d7cbab1](https://github.com/fabulator/eslint-config-fabulator/commit/d7cbab155655d167aa1bc8d0dd410080c67ed409) Update Github Flow  dependency node to v22.15.1 (#192)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [28af623](https://github.com/fabulator/eslint-config-fabulator/commit/28af6239e7c2afe48e10e16e87674c5ad3b66eaa) Update Github Flow  dependency node to v22.15.0 (#189)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v5.2.0 (2025-03-24)
### Added
- [98ba884](https://github.com/fabulator/eslint-config-fabulator/commit/98ba88411726cc2986152b42ea2feb2c03220cc4) no-console rule

### Changed
- [db52c4a](https://github.com/fabulator/eslint-config-fabulator/commit/db52c4a1fc4167a50a86e1a34476143cf19709ba) Update Github Flow  dependency node to v22 (#185)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v5.1.0 (2025-03-20)
### Added
- [ed6ada0](https://github.com/fabulator/eslint-config-fabulator/commit/ed6ada0cc4173e54ff2413f341bf48beb3fe24c2) Vitest rules

## v5.0.0 (2025-03-20)
### Changed
- [09dd656](https://github.com/fabulator/eslint-config-fabulator/commit/09dd656e7c1e57ee4c9f019bd898774f183dab05) Upgrade to eslint 9 BREAKING
- [74201a1](https://github.com/fabulator/eslint-config-fabulator/commit/74201a156a9826e2cb1c39bcb2b79ece3ce2ed93) Update Github Flow  dependency node to v20.19.0 (#186)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [6d90841](https://github.com/fabulator/eslint-config-fabulator/commit/6d9084148b1d22bf01339fee772c04b75bef1057) Update Github Flow  dependency node to v20.18.3 (#184)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v4.3.0 (2024-10-24)
### Changed
- [8b8aef0](https://github.com/fabulator/eslint-config-fabulator/commit/8b8aef01f3329c335951a1f1ec5ea49496bc9282) Remove sonarjs - too louzy

## v4.2.0 (2024-09-08)
### Changed
- [51c17cf](https://github.com/fabulator/eslint-config-fabulator/commit/51c17cf725d9b34d1a2158d7c9c3ba3f9e50e8b6) Bump dependencies

## v4.1.0 (2023-12-17)
### Changed
- [9fabc21](https://github.com/fabulator/eslint-config-fabulator/commit/9fabc217e4c7c166e963f078ecc725f57a8739b2) Update rules
- [5b3da45](https://github.com/fabulator/eslint-config-fabulator/commit/5b3da452de18f787e52c4c9fa2476a1010890bd9) Update rules

## v4.0.1 (2023-12-16)
### Fixed
- [24a5a9e](https://github.com/fabulator/eslint-config-fabulator/commit/24a5a9edcf9d3c48c241eb9ed63423b13cbdf743) Remove unsed dependency

## v4.0.0 (2023-12-16)
### Fixed
- [3b2fa3f](https://github.com/fabulator/eslint-config-fabulator/commit/3b2fa3fe3b1f694d677c786dcec30b7369833a00) formatting

### Changed
- [84e0c6f](https://github.com/fabulator/eslint-config-fabulator/commit/84e0c6fac7572bffda067eaae1e60d9ed32ce20d) Use recommended settings for plugins BREAKING

## v3.2.0 (2023-12-16)
### Changed
- [d54b311](https://github.com/fabulator/eslint-config-fabulator/commit/d54b311c2537244edd9b81d18193fda4ea1b2451) Bump dependencies
- [db40b4f](https://github.com/fabulator/eslint-config-fabulator/commit/db40b4ffe8643ba1b7e7e32696d5c93ff33cedf0) Bump dependencies

## v3.1.0 (2023-04-20)
### Changed
- [dff9d98](https://github.com/fabulator/eslint-config-fabulator/commit/dff9d984f7f07f9d06409c7a6f469befdfbb30f1) disable react/function-component-definition

## v3.0.0 (2023-03-23)
### Changed
- [6becf33](https://github.com/fabulator/eslint-config-fabulator/commit/6becf339dd07d75da4b09dc285e2eed91d5e5692) Make typescript a peer dependency BREAKING

## v2.3.0 (2023-02-28)
### Changed
- [532c6f6](https://github.com/fabulator/eslint-config-fabulator/commit/532c6f68aa54136f51824f58be0d9a8ffb9dee35) Update packages

## v2.2.1 (2022-10-29)
### Fixed
- [2694f76](https://github.com/fabulator/eslint-config-fabulator/commit/2694f76b1944bd0acdbb6305972970fc43eb97fc) Path for name exports

## v2.2.0 (2022-10-29)
### Changed
- [b9d0cf7](https://github.com/fabulator/eslint-config-fabulator/commit/b9d0cf7c25f61ddcdddc946a1db9f5506729c785) Use typed linter

### Fix
- [6d5c904](https://github.com/fabulator/eslint-config-fabulator/commit/6d5c904222918728781939851ccc160cb60b840f) max length attribute

## v2.1.0 (2022-10-29)
### Changed
- [4a4a675](https://github.com/fabulator/eslint-config-fabulator/commit/4a4a6751ab8153e6cb63bcbc93f978338846b86c) Remove solarjs

## v2.0.0 (2022-10-02)
### Changed
- [fc1573e](https://github.com/fabulator/eslint-config-fabulator/commit/fc1573e65e78889c1e9cb316df80b78b7b841cf4) Update dependency eslint-plugin-jest to v27 BREAKING (#58)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [65605a7](https://github.com/fabulator/eslint-config-fabulator/commit/65605a7c60797d793dd5ced79e5598fd0c54434f) Update dev dependency semantic-release-config-fabulator to v5  (#55)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [5911976](https://github.com/fabulator/eslint-config-fabulator/commit/591197622dab518712b60f54d4475d8d138d5894) Update dev dependency semantic-release-config-fabulator to v4  (#53)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [7446e14](https://github.com/fabulator/eslint-config-fabulator/commit/7446e147355ffa7c57cd4f4d9a74adda9daa33b7) Update dev dependency commitlint-config-fabulator to v5  (#52)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v1.6.0 (2022-08-13)
### Changed
- [2bf16cb](https://github.com/fabulator/eslint-config-fabulator/commit/2bf16cb105000f58b410b393074f81ec1e1e7e66) Remove compat plugin
- [5dc067b](https://github.com/fabulator/eslint-config-fabulator/commit/5dc067b186b5b1e4a08bac08daa15b5e15e29066) Update dev dependency jest to v28  (#33)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v1.5.0 (2022-04-02)
### Fixed
- [2dc3038](https://github.com/fabulator/eslint-config-fabulator/commit/2dc303872584f88f5f960611f54903196682d35c) Airbnb react rules

### Changed
- [f6f27cc](https://github.com/fabulator/eslint-config-fabulator/commit/f6f27ccfbd8c5272b4db02cd84528e416a500a3e) Update actions/checkout action to v3
- [31f5345](https://github.com/fabulator/eslint-config-fabulator/commit/31f534584e2d3d6372dfa91ea17701a1b81cffdb) Update actions/setup-node action to v3

## v1.4.0 (2022-04-02)
### Changed
- [7c9f666](https://github.com/fabulator/eslint-config-fabulator/commit/7c9f6668f229b14ffe6ed8aa74a0243ff95937e1) Remove unicorn plugin

## v1.3.9 (2022-03-28)
### Fixed
- [57ddffa](https://github.com/fabulator/eslint-config-fabulator/commit/57ddffa5bdc5f8f02da4ac81bb2754adacab7692) Update lock to make security bots happy.

## v1.3.8 (2022-03-27)
### Fixed
- [359e576](https://github.com/fabulator/eslint-config-fabulator/commit/359e5767bcb86e0d12b73a81d9ee69d2b1066894) Update lock to make security bots happy.

## v1.3.7 (2022-03-14)
### Fixed
- [8bf283a](https://github.com/fabulator/eslint-config-fabulator/commit/8bf283ad094a4b3fe829efbb053bcef7a72adbf4) Update lock to make security bots happy.

## v1.3.6 (2022-03-14)
### Fixed
- [28d17a7](https://github.com/fabulator/eslint-config-fabulator/commit/28d17a7bcfae7a1cc52911da28f9237c68685b69) Update lock to make security bots happy.

## v1.3.5 (2022-03-07)
### Fixed
- [39b2731](https://github.com/fabulator/eslint-config-fabulator/commit/39b273115bdfa1ab5da5df6657818c6baa5a1de1) Update lock to make security bots happy.

## v1.3.4 (2022-02-28)
### Fixed
- [608c6f1](https://github.com/fabulator/eslint-config-fabulator/commit/608c6f11f8bebd29d2d8de469bc50b2822dcdeed) Update lock to make security bots happy.

## v1.3.3 (2022-02-21)
### Fixed
- [8281095](https://github.com/fabulator/eslint-config-fabulator/commit/8281095b8229138e26c26f3d1db2fd20a84335a3) Update lock to make security bots happy.

## v1.3.2 (2022-02-14)
### Fixed
- [9255ec2](https://github.com/fabulator/eslint-config-fabulator/commit/9255ec2905a59779eb52ae5e5867097260191a00) Update lock to make security bots happy.

## v1.3.1 (2022-02-07)
### Fixed
- [0f54bfb](https://github.com/fabulator/eslint-config-fabulator/commit/0f54bfb5b86c2a529ab1027327285ee4fe53f8ec) Update lock to make security bots happy.

## v1.3.0 (2022-02-06)
### Changed
- [ab02ea9](https://github.com/fabulator/eslint-config-fabulator/commit/ab02ea9a561d4a66c7fcfc80c1c024d8bf5c2c48) Update dependencies

## v1.2.3 (2021-07-18)
### Fixed
- [9f3df0b](https://github.com/fabulator/eslint-config-fabulator/commit/9f3df0b8b8962667991e24bc623bd55128b0ad5d) Disabled unused rule

## v1.2.2 (2021-07-18)
### Fixed
- [b84b6d0](https://github.com/fabulator/eslint-config-fabulator/commit/b84b6d017855c0769310b61c462fc0ec71438b1e) audit

## v1.2.1 (2021-07-18)
### Fixed
- [a0e8b87](https://github.com/fabulator/eslint-config-fabulator/commit/a0e8b879d97d0af2bbaec6da1827e609f1a75735) Disable nested templates rule

## v1.2.0 (2021-07-18)
### Changed
- [f6e4ef7](https://github.com/fabulator/eslint-config-fabulator/commit/f6e4ef71534540ee209adf441ce093362b121f5c) Upraged dependencies

## v1.1.1 (2020-09-12)
### Fixed
- [9acd1f2](https://github.com/fabulator/eslint-config-fabulator/commit/9acd1f219a7f2309078b702a203d93477890530b) rules in conflict with typescript

## v1.1.0 (2020-09-10)
### Changed
- [f7a8d34](https://github.com/fabulator/eslint-config-fabulator/commit/f7a8d3401cc07ea0f7e83e2dcb4742747aa3c453) Disable some rules
- [f7a8d34](https://github.com/fabulator/eslint-config-fabulator/commit/f7a8d3401cc07ea0f7e83e2dcb4742747aa3c453) Update packages

## v1.0.2 (2020-07-18)
### Fixed
- [96d19cf](https://github.com/fabulator/eslint-config-fabulator/commit/96d19cf43b97f03e1a2803eb8a190a16754d91e0) Resolving typeescript files

## v1.0.1 (2020-07-18)
### Fixed
- [18679f3](https://github.com/fabulator/eslint-config-fabulator/commit/18679f3a907e261c2f6052fe0d0e26d220fe2282) Rule for dev dependency

## v1.0.0 (2020-07-18)
### Fixed
- [ae3eefa](https://github.com/fabulator/eslint-config-fabulator/commit/ae3eefa7cf3d897a63942a38cc475b406ea82f75) Project names

### Changed
- [b984c8c](https://github.com/fabulator/eslint-config-fabulator/commit/b984c8c50e8ecd844ab1fa28878399d7bc093f45) init project

## [0.1.0] 2020-07-18
- Initial commit
