## 0.11.1
### Changed
- fixproj.toml: Depends on minilib-common@0.16.0, minilib-binary@0.9.0,
  minilib-monad@0.14.0, minilib-random@0.10.0.

## 0.11.0
### Added
- Added Minilib.Math.Montgomery.
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.15.2,
  math@2.0.2.
- Minilib.Math.BigInt: Changed `BigInt::i64` to `ToI64::i64`.
- Minilib.Math.BigFloat: Changed `BigFloat::f64` to `ToF64::f64`.
- Updated document comments and added some doctests.

## 0.10.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0,
  minilib-binary@0.8.0, minilib-monad@0.13.0, minilib-random@0.9.0, random@1.1.3,
  math@2.0.1.
- Reorganized imports using `fix edit explicit-import`.

## 0.9.2
### Changed
- Updated a testcase to reflect the specification changes in Fix v1.5.0.
  - The result of `1.0.to_string` is now "1.0" instead of "1.000000".  See https://github.com/tttmmmyyyy/fixlang/pull/670

## 0.9.1
### Changed
- Added indirect dependencies.
- Upgraded to minilib-binary@0.7.2, minilib-random@0.8.1.

## 0.9.0
### Changed
- Merged PR#3 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
  - Upgraded to math@2.0.0.
- Upgraded to minilib-binary@0.7.0, minilib-random@0.8.0.

## 0.8.0
### ** BREAKING CHANGES **
- fix: avoid ambiguity with Std::One in newer Fix (thanks to tttmmmyyyy san)

## 0.7.5
### Changed
- Upgraded to minilib-binary@0.6.4, minilib-random@0.7.4, math@1.2.1.
- Modified some code to remove the deprecation warnings.

## 0.7.3
### Changed
- Removed indirect dependencies.

## 0.7.1
### Changed
- Utilized minilib-common@0.12.3.
- Also depends on minilib-binary@0.6.1.

## 0.7.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0. Depends on minilib-common@0.12.0, minilib-binary@0.6.0, minilib-random@0.7.0.
### Added
- Added CHANGELOG.md.
