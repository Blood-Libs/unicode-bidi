# Changelog

All notable changes to `unicode_bidi` (`Blood-Libs/unicode-bidi`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Unicode 16.0.0 UCD Tables (`tables.blood`):** All 23 UAX #9 `BidiClass` values
  in a compact 14.2 KiB O(1) split BMP/SMP 2-stage block-deduplicated table covering
  all 1,114,112 Unicode code points (`U+0000..=U+10FFFF`), plus all 64
  `BidiBrackets.txt` pairs with canonical normalization (`U+2329`/`U+232A` -> `U+3008`),
  `BidiDataSource` trait, `HardcodedBidiData`, and directional formatting constants.
- **Embedding Levels & Types (`level.blood`):** `Level` (`0..=126`,
  `MAX_EXPLICIT_DEPTH = 125`, `MAX_IMPLICIT_DEPTH = 126`, `LTR_LEVEL`, `RTL_LEVEL`,
  checked `raise`/`lower`/`new_explicit_next_*`), `Direction`, `LevelRun`,
  `ParagraphInfo`, `BidiError`, `has_rtl`, SIMD `has_rtl_u8`, and `para_direction`.
- **UAX #9 Engine (`algorithm.blood`):** Full rules P1–P3, X1–X10 (BD7/BD13),
  W1–W7 (zero-alloc span ET/BN tracking), N0–N2 (BD16 63-slot bracket stack &
  zero-alloc span NI resolution), I1–I2, and L1–L2 with SIMD `u8x32`/`u8x16` pure
  ASCII fast paths, zero-allocation stack APIs (`resolve_paragraph_into`,
  `visual_runs_into`, `reorder_line_into` for `<= 256` bytes), and reusable
  `BidiScratch` buffer pools.
- **High-Level UTF-8 & UTF-16 APIs (`bidi.blood`, `utf16.blood`):** `InitialInfo`,
  `BidiInfo`, `ParagraphBidiInfo`, `Paragraph`, `VisualRuns`, `get_base_direction`,
  `get_base_direction_full`, `reorder_visual`, and complete UTF-16 counterparts
  (`InitialInfoU16`, `BidiInfoU16`, `ParagraphBidiInfoU16`, `utf16_char_at`, `to_utf16`).
- **Verification Suite:** 43 VM tests across `unicode_bidi_tests.blood` (34 unit &
  conformance tests porting upstream `unicode-bidi 0.3.18` tests plus edge cases)
  and `budget_property_tests.blood` (4 `@budget(max_heap_allocs: 0)` proofs, 4
  `std.Tape` property tests, and 1 arbitrary-byte zero-trap fuzz test).
