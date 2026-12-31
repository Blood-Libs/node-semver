# Changelog

All notable changes to `node_semver` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Diagnostics & Constants (`error.blood`):**
  - `MAX_SAFE_INTEGER` (`900_719_925_474_099`), `MAX_LENGTH` (`256`), `Location`, `SemverErrorKind`, and `SemverError` with `location()` and upstream-matching diagnostic messages.
- **Versions & Identifiers (`version.blood`):**
  - `Identifier` (`Numeric(u64)` / `AlphaNumeric(str)`), `@derive(Copy)` `SimpleVersion`, and `Version` (`major`, `minor`, `patch`, `pre_release`, `build`) with SemVer 2.0.0 `Eq`, `Hash`, `Ord` (ignoring `build`), and `Show`.
  - `Version.parse` / `Version.parse_loose` (exact `node-semver 2.2.0` parity), `Version.parse_strict` (strict SemVer 2.0.0), zero-allocation `parse_simple_version`, `is_valid_version`, and `format_into`.
- **Compact Interval Engine (`bound.blood`):**
  - Inline `PreCompact` storage eliminating heap allocations for release bounds, `-0` upper bounds, and single-segment pre-release tags.
  - Total-preorder `Bound` ordering and `BoundSet` interval satisfaction, `allows_all`, `allows_any`, `intersect`, `difference`, and `min_version`.
- **npm SemVer Ranges & Resolvers (`range.blood`):**
  - `Range` storing single-comparator-set intervals inline (`0` heap allocations) with full recursive-descent byte parsing for `||`, hyphen ranges (`A - B` and loose ` - B`), caret `^`, tilde `~`/`~>`, X-ranges (`*`/`x`/`X`), primitives (`<`, `<=`, `>`, `>=`, `=`), whitespace, leading `v`, and loose garbage skipping.
  - `Range.satisfies`, `Range.satisfies_simple`, `Range.allows_all`, `Range.allows_any`, `Range.intersect`, `Range.difference`, `Range.min_version`, `Range.max_satisfying`, `Range.max_satisfying_index`, and streaming zero-allocation `satisfies_str`.
- **Verification Suite:**
  - Complete port of all upstream `node-semver 2.2.0` `lib.rs` and `range.rs` unit tests (74 `range-parse.js`, 44 `min-version.js`, `allows_all`, `allows_any`, `intersection`, `difference`, and `satisfies` suites).
  - Three `@budget(max_heap_allocs: 0)` zero-allocation proofs and three `std.Tape` algebraic property & zero-trap fuzzing suites.
