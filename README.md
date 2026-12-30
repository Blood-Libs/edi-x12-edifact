# `edi_x12_edifact` — Pure Blood ASC X12 & UN/EDIFACT (ISO 9735) EDI Library

[![CI](https://github.com/Blood-Libs/edi-x12-edifact/actions/workflows/ci.yml/badge.svg)](https://github.com/Blood-Libs/edi-x12-edifact/actions/workflows/ci.yml)

Pure Blood (`v0.0.26`) parser, zero-allocation envelope peeker, structural & control-count validator, `997` Functional Acknowledgement generator, release-character (`?`) codec, fluent auto-counting builders, canonical writers, and RFC 8259 JSON bridge for **ASC X12 (ANSI X12 4010 / 5010)** and **UN/EDIFACT (ISO 9735 Syntax v3 / v4)**.

- **`caps: []` & `0 unsafe`:** 100% pure in-memory implementation over `[u8]` / `str`, zero external dependencies (only Blood `std`), zero OS/network/clock/filesystem I/O.
- **Portable:** runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-allocation envelope peeks:** `detect_edi_format`, `peek_x12_delimiters`, and `peek_edifact_una` are proven under `@budget(max_heap_allocs: 0)` on both happy and error paths.

## Installation

Add `edi_x12_edifact` to your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "edi_x12_edifact"
            source: .Git { url: "https://github.com/Blood-Libs/edi-x12-edifact.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

Or via the Blood CLI:

```sh
blood pkg add github:Blood-Libs/edi-x12-edifact@v0.1.0 --caps ""
```

## Quick Start

### 1. Auto-Detect & Zero-Alloc Delimiter Peek

```blood
let fmt = edi_x12_edifact.detect_edi_format(raw_bytes)
match fmt {
    .X12 => {
        let delims = edi_x12_edifact.peek_x12_delimiters(raw_bytes)?
        // delims.element ('*'), delims.repetition (.Some('^') in 5010), delims.component (':'), delims.segment ('~')
    },
    .Edifact => {
        let una = edi_x12_edifact.peek_edifact_una(raw_bytes)?
        // una.has_una, una.delimiters (: + . ? ' or custom UNA)
    },
    .Unknown => {},
}
```

### 2. Parse, Validate, Generate 997 ACK & Convert ASC X12 to JSON

```blood
let ic = edi_x12_edifact.parse_and_validate_x12(x12_bytes)?
let tx = ic.groups[0u64].transactions[0u64]
let tx_id = tx.transaction_set_id() // e.g. "850", "837", "810", "856", "835"

// Generate a valid 997 Functional Acknowledgement (AK1/AK2/AK5/AK9)
let ack = edi_x12_edifact.build_x12_997(
    ic,
    edi_x12_edifact.X12AckOptions {
        interchange_control_number: "000000997",
        date_ccyymmdd: "20260115",
        time_hhmm: "1435",
    },
)?
let ack_wire = edi_x12_edifact.format_x12_with(
    ack,
    edi_x12_edifact.X12FormatOptions { line_ending: .CrLf },
)

// RFC 8259 JSON bridge via std.json.Writer
let json = edi_x12_edifact.x12_to_json(ic)
```

### 3. Parse & Build UN/EDIFACT (ISO 9735) with Automatic `?` Escaping

```blood
let msg = edi_x12_edifact.EdifactMessageBuilder.new(
    edi_x12_edifact.EdifactMessageHeader {
        reference_number: "1",
        message_type: "ORDERS",
        version: "D",
        release: "96A",
        agency: "UN",
    },
)
    .segment("BGM", ["220", "PO-2026-01", "9"])
    .segment("FTX", ["AAA", "", "", "PRICE 100+20: 'VIP'?"])
    .build()

let ic = edi_x12_edifact.EdifactBuilder.new("4012345000009", "4000004000002", "00000000000778")
    .sender_qualifier("14")
    .receiver_qualifier("14")
    .prepared_at("260115", "1430")
    .add_message(move msg)
    .build()

edi_x12_edifact.validate_edifact(ic)?
// Automatically emits UNA, UNT.0074/UNZ.0036 counts, and escapes `:+?'` -> `?+?:?'??`
let wire = edi_x12_edifact.format_edifact(ic)
let json = edi_x12_edifact.edifact_to_json(ic)
```

## Specification Coverage

| Area | Standard Reference | Status | Notes |
|---|---|---|---|
| Format Auto-Detection | ASC X12 `ISA` / ISO 9735 `UNA`/`UNB` | Supported | Zero-alloc (`@budget(max_heap_allocs: 0)`), UTF-8 BOM & leading whitespace tolerant |
| X12 Delimiter Peek | ASC X12 `ISA` (exact 106 bytes) | Supported | Extracts `bytes[3]` element, `bytes[82]` ISA11/repetition (`>= 00402`), `bytes[104]` component, `bytes[105]` segment terminator; verifies all 16 fixed separator offsets |
| X12 Envelope Hierarchy | `ISA..GS..ST..SE..GE..IEA` | Supported | Single (`parse_x12`) and concatenated multi-interchange streams (`parse_x12_stream`), custom delimiters incl. `\|`, `>`, `\n` |
| X12 Elements | Simple, Composite (`:`), Repeated (`^`) | Supported | Full 4010 (`ISA11='U'`, no rep split) and 5010 (`ISA11='^'`) semantics |
| X12 Integrity Validation | `validate_x12` & `collect_x12_issues` | Supported | Exact 16-element `ISA` widths (`ISA01..ISA16`), `ISA09`/`ISA10`/`ISA12`–`ISA16` syntax, `ISA13==IEA02`, `GS06==GE02`, `ST02==SE02`, `SE01`, `GE01`, `IEA01` |
| X12 `997` ACK Generator | ASC X12 `997` (`AK1`/`AK2`/`AK5`/`AK9`) | Supported | Swaps sender/receiver, emits `A`/`P`/`R` with `AK502`/`AK905` syntax error codes, auto-computes trailer counts |
| X12 Writer & Builders | `format_x12[_with]`, `X12Builder` | Supported | Compact wire, LF, or CRLF; automatic fixed-width ISA padding and `SE01`/`GE01`/`IEA01` counts |
| EDIFACT `UNA` Peek | ISO 9735 §7.1 (exact 9 bytes / defaults) | Supported | Zero-alloc (`@budget(max_heap_allocs: 0)`), custom delimiters, v4 repetition char (`*`), decimal `,`/`.` validation |
| EDIFACT Release Codec | ISO 9735 §7.2 (`?`) | Supported | Exact parity scanning (`?:`, `?+`, `?'`, `??`, `??'` terminates, `???'` literal, `????'` terminates, rejects dangling `?`) |
| EDIFACT Hierarchy | `[UNA] UNB (UNG..UNE \| UNH..UNT)* UNZ` | Supported | Both direct messages and `UNG..UNE` functional groups, single & multi-interchange streams |
| EDIFACT Validation | `validate_edifact` & `collect_edifact_issues` | Supported | `UNB.0020==UNZ.0020`, `UNG.0048==UNE.0048`, `UNH.0062==UNT.0062`, `UNT.0074`, `UNE.0060`, `UNZ.0036`, rejects mixed top-level grouping |
| EDIFACT Writer & Builders | `format_edifact[_with]`, `EdifactBuilder` | Supported | Automatic release-character escaping, configurable `UNA` emission & LF/CRLF line breaks, auto-computed `UNT`/`UNE`/`UNZ` |
| JSON Bridge | IETF RFC 8259 (`std.json.Writer`) | Supported | `x12_to_json`, `edifact_to_json`, and auto-dispatching `edi_to_json` |

## Scope & Known Limitations

- **Syntax & Envelope Layer Focus:** This package validates syntax, delimiters, fixed-width `ISA` fields, envelope nesting, control-number parity, and control counts across all transaction sets (`850`, `810`, `856`, `837`, `835`, `997`, `999`, `ORDERS`, `INVOIC`, `DESADV`, `IFTMIN`, `CONTRL`, etc.). Industry implementation-guide semantic loop/code-list validation (e.g. full HIPAA 5010 X222A1 SNIP Levels 3–7 or UN/EDIFACT D.96A/D.01B directory schemas) is outside v0.1.0 scope.
- **EDIFACT Binary `UNO` / `BIN` Segments:** Binary opaque segments (X12 `BIN` / EDIFACT `UNO`) are not specially length-framed in v0.1.0; payloads are expected to be valid UTF-8 text.
- **EDIFACT v4 Repetition Elements:** The `UNA` byte 7 repetition separator (`*`) is preserved, validated, and escaped automatically by `edifact_escape`; elements are modeled as composite component lists (`EdifactDataElement { components }`).

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `EdiError`, `ControlScope`, `ValidationIssue`, diagnostic formatting |
| `detect.blood` | `EdiFormat`, `X12Delimiters`, `EdifactDelimiters`, `EdifactUnaPeek`, zero-alloc `detect_edi_format` / `peek_x12_delimiters` / `peek_edifact_una` |
| `x12.blood` | ASC X12 AST, single/stream parser, validator (`validate_x12`, `collect_x12_issues`), `997` ACK generator (`build_x12_997`), canonical writer (`format_x12[_with]`) |
| `edifact.blood` | UN/EDIFACT AST, ISO 9735 §7.2 release-character codec, single/stream parser, validator (`validate_edifact`, `collect_edifact_issues`), canonical writer (`format_edifact[_with]`) |
| `builder.blood` | Fluent & in-place auto-counting builders (`X12Builder`, `X12GroupBuilder`, `X12TransactionBuilder`, `EdifactBuilder`, `EdifactGroupBuilder`, `EdifactMessageBuilder`) |
| `json.blood` | RFC 8259 JSON bridge (`x12_to_json`, `edifact_to_json`, `edi_to_json`) over `std.json.Writer` |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
