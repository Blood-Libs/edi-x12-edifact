# Third-Party Notices and Specification References

`edi_x12_edifact` (`github:Blood-Libs/edi-x12-edifact`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/network/clock I/O, zero external dependencies beyond `std`, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open International Standards Implemented

### 1. ASC X12 (ANSI X12 EDI — Versions 004010 / 005010 and Related Releases)
- **Standard Body:** Accredited Standards Committee X12 (ASC X12, chartered by ANSI)
- **Scope:**
  - Fixed 106-byte `ISA` Interchange Control Header (`ISA01..ISA16`), delimiter extraction (`bytes[3]` element separator, `bytes[82]` ISA11 / repetition separator in 00402+/00501, `bytes[104]` component/sub-element separator, `bytes[105]` segment terminator), and exact field-length / format validation.
  - Envelope hierarchy: Interchange (`ISA..IEA`), Functional Group (`GS..GE`), Transaction Set (`ST..SE`), segments, repeating data elements (`^`), and composite sub-elements (`:`).
  - Control-number parity (`ISA13 == IEA02`, `GS06 == GE02`, `ST02 == SE02`) and exact control-count validation (`SE01 == segments_in_tx`, `GE01 == transactions.len()`, `IEA01 == groups.len()`).
  - Transaction sets supported generically across supply-chain, finance, and healthcare (`850` Purchase Order, `810` Invoice, `856` Ship Notice/ASN, `837` Health Care Claim, `835` Remittance Advice, `997`/`999` Functional & Implementation Acknowledgements, etc.), including built-in `997` Functional Acknowledgement generation (`AK1`/`AK2`/`AK5`/`AK9`).

### 2. UN/EDIFACT (ISO 9735 — Electronic Data Interchange for Administration, Commerce and Transport)
- **Standard Body:** UN/CEFACT & ISO/TC 154 (ISO 9735 Syntax Version 3 & Version 4)
- **Scope:**
  - Optional 9-byte `UNA` Service String Advice (`UNA:+.? '` or custom delimiters) and ISO 9735 default advice (`:` component, `+` element, `.` decimal, `?` release, ` ` reserved / v4 repetition separator, `'` segment terminator).
  - ISO 9735 §7.2 Release-Character Codec (`?`): exact left-to-right parity handling for `?:`, `?+`, `?'`, `??`, `??'` (escaped `?` followed by literal segment terminator), `???'` (escaped `?` + escaped `'`), and rejection of dangling release characters.
  - Envelope hierarchy: Interchange (`[UNA] UNB..UNZ`), optional Functional Group (`UNG..UNE`), and Message (`UNH..UNT`) for standard directories (`ORDERS`, `INVOIC`, `DESADV`, `IFTMIN`, `CONTRL`, etc.).
  - Control-reference parity (`UNB.0020 == UNZ.0020`, `UNG.0048 == UNE.0048`, `UNH.0062 == UNT.0062`), exact control-count validation (`UNT.0074 == segments_in_msg`, `UNE.0060 == group_messages.len()`, `UNZ.0036 == top_level_count`), and rejection of mixed grouped/ungrouped top-level interchanges.

### 3. IETF RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format
- **Reference:** T. Bray, *The JavaScript Object Notation (JSON) Data Interchange Format*, IETF RFC 8259, December 2017 (<https://datatracker.ietf.org/doc/html/rfc8259>)
- **Scope:** Structured JSON bridge (`x12_to_json`, `edifact_to_json`, `edi_to_json`) serialized via Blood's `std.json.Writer`.

## Trademarks

ASC X12 and X12 are trademarks of the Accredited Standards Committee X12. UN/EDIFACT is maintained by the United Nations Centre for Trade Facilitation and Electronic Business (UN/CEFACT) and standardized under ISO 9735. This project is an independent clean-room implementation and is not affiliated with, sponsored by, or endorsed by ASC X12, ANSI, ISO, or UN/CEFACT.
