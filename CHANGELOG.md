# Changelog

All notable changes to `edi_x12_edifact` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-31

### Performance
- **Zero-Allocation Inline Simple Elements (`x12.blood`, `edifact.blood`, `json.blood`):**
  - Added inline scalar storage (`simple_value` / `has_simple`) to `X12Element` and `EdifactDataElement` (with backward-compatible defaults and logical `Eq`), eliminating nested `Vec<X12Composite>` and `Vec<str>` heap allocations on every simple element (~10× fewer heap allocations on real X12 workloads).
  - Eliminated redundant `.clone()` in `X12Segment.from_values`, `EdifactSegment.from_values`, and `ISA` parsing via owned-move constructors.
- **SIMD Delimiter Scanning & Single-Pass Validated UTF-8 (`x12.blood`, `edifact.blood`, `detect.blood`):**
  - Upgraded X12 parsing to validate UTF-8 once per interchange/stream (`std.bytes.to_str`) with lossless per-slice fallback on invalid UTF-8, avoiding per-field UTF-8 rescanning and `try/catch` overhead.
  - Added `u8x32` + `u8x16` SIMD bitmask-draining element splitter (`std.simd.u8x32` / `u8x16` + `trailing_zeros`) and interchange-level composite/repetition lookahead (`next_complex`) using `std.bytes.find_byte` / `find_byte2`.
  - Replaced scalar segment-ID / envelope-tag string comparisons with O(1) direct byte dispatch (`find_x12_id_end`, `classify_x12_tag`) and pre-sized segment/transaction/group `Vec` capacities.
  - Added SIMD `find_byte` / `find_byte2` fast-path without release character (`?`) in UN/EDIFACT segment/element scanning and unescaping.
- **Fail-Early Validators & Division-Free Integer Parsing (`x12.blood`, `edifact.blood`, `detect.blood`):**
  - Rewrote `validate_x12` and `validate_edifact` to fail early without allocating `Vec<ValidationIssue>` or formatting error strings on valid interchanges.
  - Replaced per-digit 64-bit division overflow checks in `parse_u64_ascii_slice` with constant-bound fast path (`<= 19` digits).

## [0.1.0] - 2026-12-30

### Added
- **Auto-Detection & Zero-Allocation Envelope Peek (`detect.blood`, `error.blood`):**
  - `EdiFormat` (`X12`, `Edifact`, `Unknown`) and `detect_edi_format` / `detect_edi_format_str` with UTF-8 BOM & leading whitespace handling.
  - `peek_x12_delimiters` reading the exact 106-byte fixed `ISA` segment (`bytes[3]` element sep, `bytes[82]` ISA11 / 5010 repetition sep, `bytes[104]` component sep, `bytes[105]` segment terminator) and verifying all 16 separator positions.
  - `peek_edifact_una` reading the exact 9-byte `UNA` Service String Advice or falling back to ISO 9735 defaults (`:+.? '`) on `UNB+`.
  - `@budget(max_heap_allocs: 0)` proofs covering happy and error paths of all three functions.
- **ASC X12 Parser, Validator, 997 Generator & Writer (`x12.blood`):**
  - Full interchange hierarchy (`X12Interchange`, `X12FunctionalGroup`, `X12Transaction`, `X12Segment`, `X12Element`, `X12Composite`) supporting simple, composite (`:`), and repeated (`^`) elements and custom delimiters (including `|`, `>`, `\n`).
  - `parse_x12`, `parse_x12_str`, `parse_x12_stream`, and `parse_and_validate_x12`.
  - `validate_x12` and `collect_x12_issues` checking 16 fixed-width `ISA01..ISA16` fields, date/time/version/ack/usage values, control-number parity (`ISA13 == IEA02`, `GS06 == GE02`, `ST02 == SE02`), and exact counts (`SE01`, `GE01`, `IEA01`).
  - `build_x12_997` generating valid `997` Functional Acknowledgements (`AK1`/`AK2`/`AK5`/`AK9`) with `A`/`P`/`R` status and syntax error codes.
  - `format_x12` and `format_x12_with` supporting compact wire, LF, and CRLF output.
- **UN/EDIFACT (ISO 9735) Parser, Release Codec, Validator & Writer (`edifact.blood`):**
  - ISO 9735 §7.2 release-character codec (`edifact_escape`, `edifact_unescape`) with exact parity handling (`?:`, `?+`, `?'`, `??`, `??'`, `???'`, `????'`) and dangling release character rejection.
  - Full interchange hierarchy (`EdifactInterchange`, `EdifactGroup`, `EdifactMessage`, `EdifactSegment`, `EdifactDataElement`) supporting both direct `UNH..UNT` messages and `UNG..UNE` functional groups.
  - `parse_edifact`, `parse_edifact_str`, `parse_edifact_stream`, `parse_and_validate_edifact`.
  - `validate_edifact` and `collect_edifact_issues` verifying `UNB.0020 == UNZ.0020`, `UNG.0048 == UNE.0048`, `UNH.0062 == UNT.0062`, `UNT.0074`, `UNE.0060`, `UNZ.0036`, and rejecting mixed grouped/ungrouped interchanges.
  - `format_edifact` and `format_edifact_with` with automatic `?` escaping and configurable `UNA` / line-ending emission.
- **Fluent Auto-Counting Builders & JSON Bridge (`builder.blood`, `json.blood`):**
  - `X12Builder`, `X12GroupBuilder`, `X12TransactionBuilder`, `EdifactBuilder`, `EdifactGroupBuilder`, `EdifactMessageBuilder` automatically computing all fixed-width `ISA` padding, control counts, and matching control references.
  - `x12_to_json`, `edifact_to_json`, `edi_to_json`, and `edi_to_json_str` built on `std.json.Writer`.
- **Verification Suite (`detect_x12_tests.blood`, `edifact_json_tests.blood`, `property_budget_tests.blood`):**
  - Production fixtures (X12 `850`, `837P`, `810`, `835`, `856`, `997`; UN/EDIFACT `ORDERS`, `INVOIC`, `DESADV`, `UNG`/`UNE`), negative integrity tests, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property & arbitrary-byte fuzz tests.
