# Third-Party Notices and Attribution

This package (`node_semver`) is an independent implementation of the npm / Node.js
Semantic Versioning 2.0.0 and Range specification written in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with
native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `felipesere/node-semver-rs` (`node-semver` crate)
- **Repository:** <https://github.com/felipesere/node-semver-rs>
- **Release studied:** `node-semver 2.2.0` (crates.io)
- **Original License:** `Apache-2.0`
- **Original Authors / Copyright:**
  - Copyright 2021 Felipe Seré (`<felipesere@gmail.com>`) and Kat Marchán (`<kzm@zkat.tech>`) and contributors

Version parsing (`MAX_SAFE_INTEGER`, `MAX_LENGTH`, loose `v`/`V`/space/pre-release rules),
`Identifier` and `Version` SemVer 2.0.0 ordering, `BoundSet` interval normalization,
npm range grammar (`||`, hyphens, caret `^`, tilde `~`/`~>`, X-ranges, primitives, loose
garbage skipping), set operations (`allows_all`, `allows_any`, `intersect`, `difference`),
`min_version`, diagnostic error messages, and unit test suites were studied directly from
`node-semver 2.2.0` and re-implemented idiomatically in pure Blood.

### 2. `npm/node-semver` & Semantic Versioning 2.0.0
- **Specification:** Semantic Versioning 2.0.0 (<https://semver.org/spec/v2.0.0.html>)
- **npm Range Specification & Test Vectors:** <https://github.com/npm/node-semver> (`ISC` License, Copyright (c) Isaac Z. Schlueter and Contributors), including `range-parse.js` and `min-version.js` fixtures referenced by `node-semver-rs`.
