# Changelog

## [3.0.0](https://github.com/vazarkevych/growthbook-ruby/compare/v2.1.2...v3.0.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* conditions that negate an unsupported operator no longer match.

### Features

* add customFields to FeatureRule and InlineExperiment ([e2c23b0](https://github.com/vazarkevych/growthbook-ruby/commit/e2c23b089ae2928bb51e45a6f3b4268c0d740900))
* add remote saved groups (savedGroupReferencesRemote) ([#49](https://github.com/vazarkevych/growthbook-ruby/issues/49)) ([6ca8004](https://github.com/vazarkevych/growthbook-ruby/commit/6ca8004a5ccb5fcbf0083864a7f32901a709b7ab))
* add ruleId to FeatureResult ([b2ff458](https://github.com/vazarkevych/growthbook-ruby/commit/b2ff45885462ffda03ed7bc9cd463d05ee6560a8))
* align with spec 0.12.0 (strict types, condition edge cases, bucketing, payload reduction) ([#47](https://github.com/vazarkevych/growthbook-ruby/issues/47)) ([19e5015](https://github.com/vazarkevych/growthbook-ruby/commit/19e501514d5104e6a47b21500f065b3a00ca7762))
* parse saved groups from the feature repository ([4351828](https://github.com/vazarkevych/growthbook-ruby/commit/4351828d3b8ec732763c09948340b13b69d0a592))
* saved groups, case-insensitive operators, compound condition fix ([867a031](https://github.com/vazarkevych/growthbook-ruby/commit/867a031abc5e7402c81365b1e83fdab99d2bce94))


### Bug Fixes

* base fetch! errors on the current response ([#59](https://github.com/vazarkevych/growthbook-ruby/issues/59)) ([a1018a9](https://github.com/vazarkevych/growthbook-ruby/commit/a1018a91567585573a547bac7a11a3b71abc4d0f))
* coverage 0 rollout, prerequisite stack, boolean $eq/$ne ([2283988](https://github.com/vazarkevych/growthbook-ruby/commit/22839883a93d72ddc0a0ae72d326e08ca532dd4a))
* declare base64 as a runtime dependency ([fae8397](https://github.com/vazarkevych/growthbook-ruby/commit/fae8397d209f75ed5ed949845c7a196e71d43149))
* declare bigdecimal as a runtime dependency ([eb984c9](https://github.com/vazarkevych/growthbook-ruby/commit/eb984c92815b40c2cbcbe2a1bf166dba4fd663b8))
* decrypt encrypted_features when Context options use string keys ([#65](https://github.com/vazarkevych/growthbook-ruby/issues/65)) ([700be48](https://github.com/vazarkevych/growthbook-ruby/commit/700be480180c80af74231bfdeb47639824dcd861))
* don't raise on an unparseable url when checking querystring overrides ([#66](https://github.com/vazarkevych/growthbook-ruby/issues/66)) ([8907430](https://github.com/vazarkevych/growthbook-ruby/commit/89074303f611ba06f5d8920fbfac8bb7d6f25f3b))
* match Symbol attributes like the String they name in conditions ([#64](https://github.com/vazarkevych/growthbook-ruby/issues/64)) ([4049526](https://github.com/vazarkevych/growthbook-ruby/commit/404952650bc69d35b6661e6ccf212bd8b581a526))
* pin rbs for steep and resolve type-check errors ([886d327](https://github.com/vazarkevych/growthbook-ruby/commit/886d32796f20789b2a12bd6342248360ae9f7ff4))
* treat BigDecimal and Rational attributes as numbers in conditions ([#63](https://github.com/vazarkevych/growthbook-ruby/issues/63)) ([2ed46f4](https://github.com/vazarkevych/growthbook-ruby/commit/2ed46f46d766abe2aa5357c25fa9975d0f3b7bda))
* use casecmp? for case-insensitive equality (Performance/Casecmp) ([4903848](https://github.com/vazarkevych/growthbook-ruby/commit/490384896e65684bc050ef0b945dac86367a464c))

## [2.1.2](https://github.com/growthbook/growthbook-ruby/compare/v2.1.1...v2.1.2) (2026-12-17)


### Bug Fixes

* decrypt encrypted_features when Context options use string keys ([#65](https://github.com/growthbook/growthbook-ruby/issues/65)) ([700be48](https://github.com/growthbook/growthbook-ruby/commit/700be480180c80af74231bfdeb47639824dcd861))
* don't raise on an unparseable url when checking querystring overrides ([#66](https://github.com/growthbook/growthbook-ruby/issues/66)) ([8907430](https://github.com/growthbook/growthbook-ruby/commit/89074303f611ba06f5d8920fbfac8bb7d6f25f3b))
* match Symbol attributes like the String they name in conditions ([#64](https://github.com/growthbook/growthbook-ruby/issues/64)) ([4049526](https://github.com/growthbook/growthbook-ruby/commit/404952650bc69d35b6661e6ccf212bd8b581a526))
* treat BigDecimal and Rational attributes as numbers in conditions ([#63](https://github.com/growthbook/growthbook-ruby/issues/63)) ([2ed46f4](https://github.com/growthbook/growthbook-ruby/commit/2ed46f46d766abe2aa5357c25fa9975d0f3b7bda))

## [2.1.1](https://github.com/growthbook/growthbook-ruby/compare/v2.1.0...v2.1.1) (2026-12-02)


### Bug Fixes

* base fetch! errors on the current response ([#59](https://github.com/growthbook/growthbook-ruby/issues/59)) ([a1018a9](https://github.com/growthbook/growthbook-ruby/commit/a1018a91567585573a547bac7a11a3b71abc4d0f))

## [2.1.0](https://github.com/growthbook/growthbook-ruby/compare/v2.0.0...v2.1.0) (2026-11-30)


### Features

* add remote saved groups (savedGroupReferencesRemote) ([#49](https://github.com/growthbook/growthbook-ruby/issues/49)) ([6ca8004](https://github.com/growthbook/growthbook-ruby/commit/6ca8004a5ccb5fcbf0083864a7f32901a709b7ab))
