# `node_semver`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/node-semver/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/node-semver/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/node-semver@v0.1.0 --name node_semver`
> **Docs & Benchmarks:** [blood-libs.github.io/node-semver/](https://blood-libs.github.io/node-semver/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.815 ms | 1.281 ms | **Blood 1.57× faster** |
| WASM32 `Oz` gz | 24.4 KiB | 31.5 KiB | -22% |
| Native ELF / RSS | 215.8 KiB / 1872 KiB | 373.8 KiB / 2272 KiB | -42% ELF |
| LLVM Tests | 27/27 passed (16.50s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of the **npm / Node.js SemVer 2.0.0 & Range** specification — parser, comparator-interval algebra, and version resolver with semantic parity against `node-semver 2.2.0`.

- **100% Pure Blood (`caps: []`, `0 unsafe`, `0` external dependencies):** relies solely on `std`, with zero host capabilities or FFI.
- **Portable:** runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-allocation compact intervals:** represents normalized comparator sets as inline `[lower, upper]` intervals (`BoundSet`) with compact inline pre-release storage (`-0` and single-tag pre-releases need zero heap allocations) plus a `@derive(Copy)` `SimpleVersion` fast path. Single-set `Range.parse`, `Range.satisfies`, `Range.allows_any`, `Range.allows_all`, `Range.intersect`, `parse_simple_version`, `is_valid_version`, and streaming `satisfies_str` (including multi-branch `||` unions) are all proven at `@budget(max_heap_allocs: 0)`.
- **Specification-faithful:** ports the complete `node-semver 2.2.0` test suite (`Version` parsing/precedence, 74 `range-parse.js` cases, 44 `min-version.js` cases, `allows_all`, `allows_any`, `intersection`, `difference`, and npm pre-release matching rules).

## Installation

Add `node_semver` to your Blood package:

```sh
blood pkg add github:Blood-Libs/node-semver@v0.1.0 --name node_semver
```

Because `node_semver` declares `caps: []` and uses no FFI, no extra capability grants are required.

## Quick Start

### Parsing & Comparing Versions

```blood
let v1: node_semver.Version = node_semver.Version.parse("1.2.3-rc.4+build.123")?
let v2: node_semver.Version = node_semver.Version.parse("1.2.3")?

assert v1.is_prerelease()
assert std.Ord.cmp(v1, v2) == .Less
assert v1.to_string() == "1.2.3-rc.4+build.123"

// Build metadata is ignored in Eq, Ord, and Hash per SemVer 2.0.0
assert node_semver.Version.parse("1.2.3+a")? == node_semver.Version.parse("1.2.3+b")?

// Strict SemVer 2.0.0 mode (rejects `v` prefix, leading zeros, omitted `-`)
let strict: node_semver.Version = node_semver.Version.parse_strict("1.2.3-alpha.1")?
assert strict.major == 1u64
```

### npm Range Parsing, Satisfaction & Resolution

```blood
let range: node_semver.Range = node_semver.Range.parse("^1.2.3 || ~2.4.0 || 3.0.0 - 3.2.0")?
assert range.satisfies(node_semver.Version.parse("1.9.0")?)
assert !range.satisfies(node_semver.Version.parse("2.0.0")?)

// Exact npm pre-release matching rule: a pre-release only matches a comparator set
// when at least one comparator in that set has a pre-release on the same (major, minor, patch).
let pre_range: node_semver.Range = node_semver.Range.parse("^1.2.3-rc.4")?
assert pre_range.satisfies(node_semver.Version.parse("1.2.3-rc.5")?)
assert !pre_range.satisfies(node_semver.Version.parse("1.2.4-rc.1")?)

// Set algebra & resolvers
let a: node_semver.Range = node_semver.Range.parse(">=1.2.0 <3.0.0")?
let b: node_semver.Range = node_semver.Range.parse("^2.1.0")?
assert a.allows_all(b)
assert a.allows_any(b)
let inter: Option<node_semver.Range> = a.intersect(b)
assert inter is .Some(r) && r.to_string() == ">=2.1.0 <3.0.0-0"

let min_v: Option<node_semver.Version> = b.min_version()
assert min_v is .Some(v) && v == node_semver.Version.new(2u64, 1u64, 0u64)

let candidates: Vec<node_semver.Version> = [
    node_semver.Version.new(1u64, 5u64, 0u64),
    node_semver.Version.new(2u64, 4u64, 1u64),
    node_semver.Version.new(3u64, 0u64, 0u64),
]
let best: Option<node_semver.Version> = b.max_satisfying(candidates.view_of())
assert best is .Some(v) && v == node_semver.Version.new(2u64, 4u64, 1u64)
```

### Zero-Allocation Fast Paths

```blood
// Streaming evaluator: 0 heap allocations even for multi-branch `||` ranges
assert node_semver.satisfies_str("^1.2.3 || ~2.4.0 || 4.0.0 - 5.0.0", "2.4.9")

// Stack-copy `SimpleVersion` fast path: 0 heap allocations
let sv: Option<node_semver.SimpleVersion> = node_semver.parse_simple_version("1.8.4")
let r: node_semver.Range = node_semver.Range.parse("^1.2.3")?
assert sv is .Some(v) && r.satisfies_simple(v)
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `MAX_SAFE_INTEGER`, `MAX_LENGTH`, `Location`, `SemverErrorKind`, `SemverError`, `location()`, branch-minimal ASCII & FNV-1a helpers |
| `version.blood` | `Identifier`, `@derive(Copy)` `SimpleVersion`, `Version`, `parse`, `parse_loose`, `parse_strict`, `parse_simple_version`, `is_valid_version`, `format_into`, SemVer 2.0.0 `Ord`/`Eq`/`Hash`/`Show` |
| `bound.blood` | Compact inline `PreCompact`, `BoundVersion`, total-preorder `Bound`, `BoundSet` interval evaluation, intersection, difference, and `min_version` |
| `range.blood` | `Range` (inline `first` + `rest`), recursive-descent byte scanner, `parse`, `any`, `satisfies`, `satisfies_simple`, `allows_all`, `allows_any`, `intersect`, `difference`, `min_version`, `max_satisfying`, `max_satisfying_index`, streaming zero-alloc `satisfies_str` |

## Feature Parity vs `node-semver 2.2.0`

| Feature | Status | Notes |
|---|---|---|
| `Version` parsing (`MAX_LENGTH=256`, `MAX_SAFE_INTEGER`, `v`/`V`/space, loose pre-release) | Full | Plus `Version.parse_strict` for strict SemVer 2.0.0 and zero-alloc `parse_simple_version` / `is_valid_version` |
| `Identifier` & `Version` `Eq`/`Hash`/`Ord`/`Show` | Full | Build metadata ignored in `Eq`/`Hash`/`Ord` and preserved in `Show`; `Numeric < AlphaNumeric`; release > pre-release |
| `Range` grammar (`||`, hyphens, `^`, `~`, `~>`, X-ranges, `<`/`<=`/`>`/`>=`/`=`, whitespace, loose garbage) | Full | All 74 upstream `range-parse.js` tests pass identically |
| npm pre-release matching rule | Full | Same `(major, minor, patch)` comparator pre-release check |
| `Range.allows_all`, `allows_any`, `intersect`, `difference` | Full | All upstream suites pass; additionally fixes two `Bound::cmp` asymmetry bugs in `node-semver 2.2.0` (`<=v` vs `<v` and `<v` vs `>v` at equal `v`) so `Bound` forms a true transitive total preorder |
| `Range.min_version` | Full | All 44 upstream `min-version.js` tests pass; also verifies candidate satisfaction so unsatisfiable gaps (e.g., `>1.0.0 <1.0.1`) return `.None` |
| `Range.max_satisfying` & `max_satisfying_index` | Full | Zero-alloc index resolver + cloning helper |
| Streaming zero-alloc `satisfies_str` | Full | Proven under `@budget(max_heap_allocs: 0)` including `||` unions |
| Wildcard edge cases (`=*`, `~*`, `^*`) | Improved | Handled safely without trapping (upstream `node-semver 2.2.0` panics via `unreachable!`) |
| `serde` / `miette` integration | N/A | Pure Blood `caps: []` library; structured `SemverError` exposes `input`, `offset`, `location()`, and `kind` directly |

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native   # on hosts with clang/libc
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `node-semver` 2.2.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2164584451683077093`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 317-node-semver Benchmark Workload (npm / Node.js SemVer 2.0 & Range Parsing, Satisfaction Matrix, Set Algebra & Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.815 ms/call | 1.281 ms/call | **Blood 1.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1872 KiB | 2272 KiB | -18% |
| **Native ELF binary** (stripped release) | 215.8 KiB | 373.8 KiB | -42% |
| **Release build time** (cold) | 2.1s | 15.6s | 7.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.445 ms/call | 2.007 ms/call | **Blood 1.39× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 95.4 KiB / **32.0 KiB** | 100.8 KiB / 36.7 KiB | -13% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 58.2 KiB / **24.4 KiB** | 74.5 KiB / 31.5 KiB | -22% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (16.50s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.57× faster natively** (`0.815 ms` vs `1.281 ms`) and **Blood is 1.39× faster in WASM32** (-22% `Oz` gz), with `0 unsafe`, `caps: []`, -42% native ELF, and -18% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to `felipesere/node-semver-rs` (`node-semver 2.2.0`) and `npm/node-semver`.
