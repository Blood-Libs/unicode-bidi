# `unicode_bidi` — Pure Blood UAX #9 Unicode Bidirectional Algorithm

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/unicode-bidi/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/unicode-bidi/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/unicode-bidi@v0.1.0 --name unicode_bidi`
> **Docs & Benchmarks:** [blood-libs.github.io/unicode-bidi/](https://blood-libs.github.io/unicode-bidi/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.443 ms | 1.116 ms | **Blood 2.52× faster** |
| WASM32 `Oz` gz | 15.7 KiB | 33.1 KiB | -53% |
| Native ELF / RSS | 204.3 KiB / 1656 KiB | 351.4 KiB / 1936 KiB | -42% ELF |
| LLVM Tests | 43/43 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, high-performance **Unicode Bidirectional Algorithm (UAX #9, Unicode 16.0.0)**
implementation in pure **Blood `v0.0.26`** with 100% semantic parity against
[`servo/unicode-bidi`](https://github.com/servo/unicode-bidi) (`unicode-bidi 0.3.18`,
679M+ downloads, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **Compact O(1) Unicode 16.0.0 UCD Tables (`tables.blood`):**
  - All 23 UAX #9 `BidiClass` values (`AL`, `AN`, `B`, `BN`, `CS`, `EN`, `ES`, `ET`,
    `FSI`, `L`, `LRE`, `LRI`, `LRO`, `NSM`, `ON`, `PDF`, `PDI`, `R`, `RLE`, `RLI`,
    `RLO`, `S`, `WS`) across all 1,114,112 Unicode scalar values (`U+0000..=U+10FFFF`)
    in a 14.2 KiB L1-cache-resident split BMP/SMP 2-stage block-deduplicated table
    (0-indirection lookup for ASCII `U+0000..=U+007F`, branchless 2-load O(1) for BMP
    and SMP, exact O(1) checks for Plane 14 tags/variation selectors).
  - All 64 `BidiBrackets.txt` bracket pairs with O(1) ASCII fast check, fast range
    reject, sorted binary search for BMP pairs, and canonical normalization
    (`U+2329`/`U+232A` -> `U+3008`).
  - `BidiDataSource` trait + `HardcodedBidiData` default, plus all 12 directional
    formatting character constants (`CHAR_ALM`, `CHAR_LRM`, `CHAR_RLM`, `CHAR_LRI`,
    `CHAR_RLI`, `CHAR_FSI`, `CHAR_PDI`, `CHAR_LRE`, `CHAR_RLE`, `CHAR_PDF`, `CHAR_LRO`,
    `CHAR_RLO`).
- **Full UAX #9 Engine (`algorithm.blood`, `level.blood`):**
  - Exact `Level` (`0..=126`, `MAX_EXPLICIT_DEPTH = 125`, `MAX_IMPLICIT_DEPTH = 126`,
    `LTR_LEVEL`, `RTL_LEVEL`, checked `raise`/`lower`/`new_explicit_next_*`), `Direction`,
    `LevelRun`, `ParagraphInfo`, `has_rtl`, and `para_direction`.
  - Complete rules **P1–P3** (paragraph splitting & auto base direction), **X1–X8**
    (explicit embeddings/overrides/isolates with 128-slot stack & overflow counters),
    **X9–X10 / BD7 / BD13** (level runs & flat zero-churn isolating run sequences),
    **W1–W7** (weak types with zero-alloc span-based ET/BN tracking), **N0–N2 / BD16**
    (paired brackets with 63-slot stack cap & NSM/BN propagation), **I1–I2** (implicit
    levels), and **L1–L2** (trailing whitespace/isolate reset, visual runs, line
    reordering, and `reorder_visual` index permutation).
  - **SIMD `u8x32`/`u8x16` ASCII fast paths** for pure LTR ASCII paragraphs, fast
    SIMD RTL level detection (`has_rtl_u8`), and zero-decode reverse UTF-8 character
    reordering.
  - **Zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `bidi_class`,
    `bidi_matched_opening_bracket`, `get_base_direction_bytes`,
    `get_base_direction_full_bytes`, `resolve_paragraph_into`, `visual_runs_into`, and
    `reorder_line_into` (for paragraphs `<= 256` bytes), plus reusable `BidiScratch`
    for zero-churn arbitrary-length multi-paragraph batches.
- **High-Level UTF-8 & UTF-16 APIs (`bidi.blood`, `utf16.blood`):**
  - `InitialInfo`, `BidiInfo`, `ParagraphBidiInfo`, `Paragraph`, `VisualRuns`,
    `get_base_direction`, `get_base_direction_full`, `reorder_visual`, and custom
    `BidiDataSource` generic constructors.
  - Full UTF-16 parity: `InitialInfoU16`, `BidiInfoU16`, `ParagraphBidiInfoU16`,
    `get_base_direction_u16`, `get_base_direction_full_u16`, `utf16_char_at` (with
    surrogate pair & unpaired-surrogate `U+FFFD` handling), and `to_utf16`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles directly to native x86_64/arm64 and
  freestanding `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 4 `@budget(max_heap_allocs: 0)` proofs verify
  zero heap allocations across table lookups, base direction queries, full UAX #9 stack
  resolution (`<= 256`B), and steady-state `BidiScratch` multi-paragraph reuse.
- **Verified & fuzz-hardened:** 43 VM tests across `unicode_bidi_tests.blood` (34 unit
  & conformance tests porting the complete upstream `unicode-bidi 0.3.18` test suite
  plus edge cases) and `budget_property_tests.blood` (4 `@budget(max_heap_allocs: 0)`
  proofs, 4 `std.Tape` property suites verifying partition/UTF-8/UTF-16/cross-API
  invariants, and 1 arbitrary-byte zero-trap fuzz suite).

## Installation

Add `unicode_bidi` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "unicode_bidi", git: "https://github.com/Blood-Libs/unicode-bidi", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### High-Level Multi-Paragraph Reordering

```blood
let text: str = "\u{05D0}\u{05D1}\u{05D2} abc"
let info: unicode_bidi.BidiInfo = unicode_bidi.BidiInfo.new(text, .None)
assert info.paragraphs.len() == 1u64
let para: unicode_bidi.ParagraphInfo = info.paragraphs[0u64]
assert para.level.is_rtl()

let display: str = info.reorder_line(para, para.range)
assert display == "abc \u{05D2}\u{05D1}\u{05D0}"
```

### Zero-Allocation Stack Hot Path (`<= 256` Bytes)

```blood
let line: [u8] = "abc \u{05D0}\u{05D1}\u{05D2} 123"
let out: [u8; 256] = [0u8; 256]
let written: u64 = unicode_bidi.reorder_line_into(line, .None, mut out)?
assert written == line.len()
```

### Reusable Scratch Pool for High-Throughput Batches

```blood
let sc: unicode_bidi.BidiScratch = unicode_bidi.BidiScratch.with_capacity(512u64)
let bytes: [u8] = "Hello \u{2067}\u{05E9}\u{05DC}\u{05D5}\u{05DD}\u{2069}!"
sc.analyze(bytes, .None)
let p: unicode_bidi.ParagraphInfo = sc.paragraphs[0u64]
let runs: u64 = sc.visual_runs_line(bytes, 0u64, p.range.start, p.range.end)
let reord_len: u64 = sc.reorder_visual_runs_to_out(bytes, p.range.start, p.range.end)
```

## Parity & Coverage vs Upstream `unicode-bidi 0.3.18`

| Capability | Upstream `unicode-bidi 0.3.18` | `unicode_bidi` `v0.1.0` |
|---|---|---|
| Unicode 16.0.0 `BidiClass` (all 23 classes, all 1,114,112 code points) | Yes (binary search, 1,505 ranges) | Yes (O(1) 14.2 KiB 2-stage table, 100% parity) |
| `BidiBrackets.txt` N0 paired brackets & canonical `U+2329`/`U+232A` -> `U+3008` | Yes (64-entry linear scan) | Yes (O(1) ASCII + fast-reject binary search) |
| UAX #9 P1–P3, X1–X10, W1–W7, N0–N2, I1–I2, L1–L2 | Yes | Yes (100% bit-identical levels, runs & lines) |
| `BidiInfo`, `InitialInfo`, `ParagraphBidiInfo`, `Paragraph`, `Level` | Yes | Yes |
| `visual_runs`, `reorder_line`, `reorder_visual`, `reordered_levels[_per_char]` | Yes | Yes |
| `get_base_direction`, `get_base_direction_full`, `has_rtl` | Yes | Yes (zero-alloc) |
| Custom `BidiDataSource` trait & `HardcodedBidiData` | Yes | Yes |
| Full UTF-16 (`[u16]`) API with surrogate pair handling | Yes (`utf16` module) | Yes (`utf16.blood`) |
| SIMD `u8x32`/`u8x16` ASCII fast path & zero-alloc stack/scratch APIs | No (per-call `Vec` allocs) | Yes (`@budget(max_heap_allocs: 0)` proven) |
| Rules L3 (combining marks) & L4 (glyph mirroring) | Out of scope (renderer responsibility) | Out of scope (same as upstream) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`#![no_std]` + `alloc`) | Yes (`caps: []`, `0 unsafe`, `0` deps) |

## Known Limitations

- Matching upstream `unicode-bidi 0.3.18`, Rules **L3** (combining mark repositioning)
  and **L4** (glyph mirroring such as `(` <-> `)`) are intentionally left to the
  downstream shaping/rendering engine.
- Matching upstream `unicode-bidi 0.3.18`, `BidiInfo` splits paragraphs on every
  `BidiClass::B` character individually (including `\r` and `\n` separately in `\r\n`).
- Zero-allocation stack APIs (`resolve_paragraph_into`, `visual_runs_into`,
  `reorder_line_into`) cap paragraph length at `STACK_MAX_BYTES = 256` bytes; larger
  inputs should use reusable `BidiScratch` or `BidiInfo`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `unicode-bidi` 0.3.18 using identical fixtures, identical FNV-1a 64-bit output checksums (`9905557558766936048`), ABBA interleaving, and `5×` liveness gates. Full harness and all 300 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 299-unicode-bidi Benchmark Workload (UAX #9 Multilingual Bidirectional Text Layout)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.443 ms/call | 1.116 ms/call | **Blood 2.52× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1656 KiB | 1936 KiB | -14% |
| **Native ELF binary** (stripped release) | 204.3 KiB | 351.4 KiB | -42% |
| **Release build time** (cold) | 1.9s | 2.9s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.623 ms/call | 1.618 ms/call | **Blood 2.60× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 63.3 KiB / **20.8 KiB** | 78.8 KiB / 32.7 KiB | -36% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 40.8 KiB / **15.7 KiB** | 73.0 KiB / 33.1 KiB | -53% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=43 executed=43 passed=43 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.52× faster natively** (`0.443 ms` vs `1.116 ms`) and **Blood is 2.60× faster in WASM32** (-53% `Oz` gz), with `0 unsafe`, `caps: []`, -42% native ELF, and -14% Peak RSS.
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

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and UAX #9 notes are documented in [`NOTICE.md`](NOTICE.md).
