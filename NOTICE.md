# NOTICE

`unicode_bidi` (`Blood-Libs/unicode-bidi`) is an independent, clean-room pure Blood
implementation of the Unicode Bidirectional Algorithm (UAX #9, Unicode 16.0.0).

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `servo/unicode-bidi` (`unicode-bidi` `0.3.18`, 679M+ downloads on crates.io)
  - **Repository:** <https://github.com/servo/unicode-bidi>
  - **Crates.io `unicode-bidi 0.3.18` VCS SHA (`.cargo_vcs_info.json`):** `580b9c6c68fdb689916017e61d5052be3ed349b5`
  - **Original Authors / Copyright:** The Servo Project Developers — Matt Brubeck (`<mbrubeck@limpet.net>`), Behnam Esfahbod (`<behnam@zwnj.org>`), and contributors (Copyright 2015 The Servo Project Developers; UTF-16 module Copyright 2023 The Mozilla Foundation)
  - **Original License:** Dual-licensed under Apache License 2.0 or MIT License (`MIT OR Apache-2.0`)
- **Unicode Standard Specification:** Unicode Standard Annex #9 (UAX #9) — Unicode Bidirectional Algorithm, Unicode `16.0.0` (`DerivedBidiClass.txt` and `BidiBrackets.txt`).

## Semantics Implemented

- **Unicode 16.0.0 `Bidi_Class` & `Bidi_Brackets` Tables (`tables.blood`):**
  All 23 UAX #9 `BidiClass` values (`AL`, `AN`, `B`, `BN`, `CS`, `EN`, `ES`, `ET`,
  `FSI`, `L`, `LRE`, `LRI`, `LRO`, `NSM`, `ON`, `PDF`, `PDI`, `R`, `RLE`, `RLI`,
  `RLO`, `S`, `WS`) stored in a compact 14.2 KiB O(1) split BMP/SMP 2-stage
  block-deduplicated table (exhaustively verified across all 1,114,112 Unicode scalar
  values `U+0000..=U+10FFFF`), plus all 64 `BidiBrackets.txt` pairs with canonical
  equivalence normalization (`U+2329`/`U+232A` -> `U+3008`) and the `BidiDataSource`
  trait (`HardcodedBidiData` default).
- **Embedding Levels & Core Types (`level.blood`):** `Level` (`0..=126`,
  `MAX_EXPLICIT_DEPTH = 125`, `MAX_IMPLICIT_DEPTH = 126`, `LTR_LEVEL`, `RTL_LEVEL`),
  `Direction`, `LevelRun`, `ParagraphInfo`, `BidiError`, `has_rtl`, and `para_direction`.
- **Full UAX #9 Engine (`algorithm.blood`):** Rules P1–P3 (paragraph splitting &
  auto base direction), X1–X8 (explicit embeddings, overrides, isolates, overflow
  counters), X9–X10 / BD7 / BD13 (level runs & isolating run sequences with zero-alloc
  flat run storage), W1–W7 (weak types with span-based terminator/BN resolution),
  N0–N2 / BD16 (paired brackets with 63-slot stack cap & NSM/BN propagation), I1–I2
  (implicit levels), L1–L2 (whitespace/isolate reset & visual run reversal), SIMD
  `u8x32`/`u8x16` pure-ASCII fast paths, zero-allocation stack-buffer APIs (`<= 256`B),
  and reusable `BidiScratch` buffers.
- **High-Level UTF-8 & UTF-16 APIs (`bidi.blood`, `utf16.blood`):** `InitialInfo`,
  `BidiInfo`, `ParagraphBidiInfo`, `Paragraph`, `VisualRuns`, `get_base_direction`,
  `get_base_direction_full`, `reorder_visual`, and complete UTF-16 counterparts
  (`InitialInfoU16`, `BidiInfoU16`, `ParagraphBidiInfoU16`, `utf16_char_at`, `to_utf16`).

This repository contains no source code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the Apache License, Version 2.0 (see `LICENSE`).
