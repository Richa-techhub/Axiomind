# Axiomind v0.1 Technical Specification

**Dataset Profiler, Detection Engine, and Evidence JSON Contract**

> **Status:** Approved v0.1 development baseline — configured starting heuristics recorded (not yet empirically validated); `max_file_size_bytes` remains `TBD` pending local benchmarking. Implementation has not started.  
> **Tagline:** Train. Reason. Verify.  
> **Repository note:** This document specifies normative contracts only. Statistical thresholds are configurable starting heuristics requiring sensitivity testing, not universal laws. Illustrative examples are explicitly labeled as non-normative.

---

## 1. Document Metadata, Scope, Assumptions & Non-Goals

### 1.1 Versions

| Identifier | Version | Purpose |
| --- | --- | --- |
| Specification Document | `0.1.0` | Consolidated baseline for Profiler, Detection, and Evidence contracts |
| `profile_schema_version` | `0.1.0` | JSON contract version of `profile.json` |
| `evidence_schema_version` | `0.1.0` | JSON contract version of `evidence.json` |
| `error_schema_version` | `0.1.0` | JSON contract version of `error.json` |
| `profiler_version` | `0.1.0` | Implementation version of Dataset Profiler (tracked independently of schema) |
| `detector_version` | `0.1.0` | Implementation version of Detection Engine (tracked independently of schema) |

### 1.2 Scope

- **Input scope:** General-purpose, single-file CSV datasets.
- **Primary research use case:** Machine learning (ML) dataset reliability.
- **Execution target:** Local CPU-first Python workflow respecting ~15 GB system RAM (no GPU required for v0.1).
- **Outputs:** Strict RFC 8259 JSON artifacts (`profile.json`, `evidence.json`, and `error.json` on fatal failure).

### 1.3 Assumptions

- Source CSV files are treated as immutable, potentially untrusted external inputs.
- Original datasets may contain sensitive or private values; shared reports must not expose absolute local filesystem paths or unbounded raw row dumps.
- Downstream Axiomind stages (Stage 3 structured evidence compaction, Stage 4 custom GPT trained from scratch, Stage 5 independent verification, Stage 6 reporting/web UI) depend on deterministic, auditable JSON outputs and strict separation of facts from heuristic findings.

### 1.4 Non-Goals for v0.1

- No automatic data correction, cleaning, or silent mutation of source files.
- No GPT or LLM integration.
- No web application or reporting UI.
- No PDF, image, audio, or multimodal input.
- No advanced cross-column analysis (correlations, functional dependencies, join keys).
- No datetime type inference or parsing (explicitly **deferred to v0.2**).
- No permissive CSV parsing (`strict_parse: false` is **deferred to v0.2**).
- No automatic treatment of numeric sentinel values (such as `-999`, `99999`, or `0`) as missing.
- No missing-value-equivalent duplicate merging (only exact raw decoded-field duplicates in v0.1).
- No locale-specific decimal parsing (e.g., `1.234,56`) or Unicode NFC/NFKC normalization.

---

## 2. Architecture & Component Connection

Axiomind separates **measurement**, **detection**, **interpretation**, and **verification**. In v0.1, Stages 1 and 2 are specified as two decoupled, deterministic components linked by tamper-evident JSON artifacts:

```text
[Original CSV (strictly read-only)]
   │
   ├──(SHA-256 before -> read -> SHA-256 after)──▶ [Dataset Profiler v0.1]
   │                                                       │
   │                                        (fatal error)  ├──▶ [error.json]
   │                                                       │
   │                                                       ▼
   │                                               [profile.json v0.1.0]
   │                                               (Objective facts only)
   │                                                       │
   └──(SHA-256 before & after EVERY row-level read)──▶ [Detection Engine v0.1]
                                                           │
                                            (fatal error)  ├──▶ [error.json]
                                                           │
                                                           ▼
                                                   [evidence.json v0.1.0]
                                                   (Checks, findings, caveats,
                                                    RFC 6901 evidence_refs)
                                                           │
                                                           ▼
                                                   [Future Stages 3–6:
                                                    Compact Evidence, Custom GPT,
                                                    Verifier, Reporting / Web UI]
```

### 2.1 Why Two Linked Artifacts (`profile.json` + `evidence.json`)

- **Facts vs. findings separation:** `profile.json` holds only objective, threshold-free measurements. `evidence.json` holds heuristic checks, candidate findings, applicability gates, caveats, and explicit pointers back to `profile.json`.
- **Re-runnable detection:** Detection thresholds (such as IQR multiplier or Z-score cutoff) can be re-evaluated against an existing `profile.json` without re-profiling the dataset or duplicating facts.
- **Row-level verification & sampling:** Summary statistics (`Q1`, `Q3`, `IQR`, `mean`, `std`, whitespace counts) cannot by themselves enumerate exact outlier row indices or categorical collision groups. Detection therefore anchors all statistical bounds in `profile.json` and targets a **single** SHA-256-verified read-only CSV pass where practical to count matching rows and collect up to 25 bounded examples per category.

---

## 3. Safety, Immutability, Privacy & Integrity Rules

### 3.1 Dataset Immutability & Overwrite Guards

1. The original CSV must **never** be modified, renamed, truncated, or locked for writing.
2. Output paths must not resolve to the input CSV path. Detection output must not resolve to either the input CSV path or the `profile.json` path. Violations abort immediately with `error.json` (`overwrite_forbidden`).
3. On any fatal failure, components must **not** write a partial or corrupt `profile.json` or `evidence.json`; only `error.json` is emitted.

### 3.2 Path Privacy

- Absolute local filesystem paths (including drive letters, user directories, or directory separators) must **not** appear anywhere in `profile.json`, `evidence.json`, or `error.json`.
- `file_label` values contain only the basename (or a user-supplied alias) with no `/`, `\`, or drive prefixes.
- Error messages in `error.json` must not echo raw private cell values or absolute paths.

### 3.3 Source SHA-256 Verification

- **Dataset Profiler v0.1:**
  1. Compute `sha256_before` over the exact raw bytes of the input CSV immediately before reading.
  2. Read the CSV strictly read-only.
  3. Compute `sha256_after` over the exact raw bytes of the input CSV immediately after reading.
  4. Require `sha256_before == sha256_after`. Any mismatch fails loudly with `error.json` (`integrity_violation`) and no `profile.json`.
  5. In every emitted `profile.json`, `source.unmodified_verified` is therefore an invariant (`true`).
- **Detection Engine v0.1:**
  1. **Profile digest recording vs. external verification:**
     - Always compute the SHA-256 of the exact raw bytes of `profile.json` and record it in `evidence.payload.profile_ref.profile_file_sha256`. Computing a digest from the file itself does **not** independently verify the file's authenticity.
     - Always perform an **internal consistency check**: recompute the RFC 8785 `content_sha256` of `profile.payload` and verify it equals `profile.run_metadata.content_sha256`. Any mismatch aborts with `error.json` (`profile_hash_mismatch`, `details.check: "content_sha256"`).
     - **External authenticity verification (optional in v0.1):** When the caller supplies an independently trusted `expected_profile_file_sha256` (outside `profile.json`), compare it against the computed raw-byte SHA-256 of `profile.json`. On mismatch, abort with `error.json` (`profile_hash_mismatch`, `details.check: "expected_file_sha256"`). On match, record `profile_ref.profile_file_hash_verified: true`. When no `expected_profile_file_sha256` is supplied, record `profile_ref.profile_file_hash_verified: null` (digest recorded only; external authenticity not verified).
  2. Immediately **before** and immediately **after** *every* row-level CSV read (each open/read/close cycle), compute the raw-byte SHA-256 of the source CSV.
  3. **Both** hashes must strictly equal `profile.payload.source.sha256_after` (which equals `profile.payload.source.sha256_before`).
  4. Any mismatch—before a read, after a read, or across multiple reads—must immediately abort with `error.json` (`error_code: "source_hash_mismatch"`, recording `details.phase: "before_read" | "after_read"`, `details.read_number`, `details.expected_sha256`, and `details.actual_sha256`) and emit **no** `evidence.json`.
  5. Detection targets a **single CSV pass** (`source_read_count: 1`) where practical. If multiple passes are ever executed, every pass must be wrapped in before/after SHA-256 checks and counted in `source_read_count`.
  6. Whenever **zero** row-level CSV reads are performed—whether in profile-only mode (no source CSV supplied) or when a source CSV is supplied but every row-level check is fast-pathed, `skipped`, or `not_applicable`—`source_read_count` is `0` and `source_sha256_verified_before_and_after` is `null` (no before/after read verification occurred).

### 3.4 Canonical JSON Hashing — RFC 8785 (JCS)

There is **no circular self-hash** inside `profile.json`. Deterministic hashes use **RFC 8785 (JSON Canonicalization Scheme, JCS)** exclusively:

| Hash Field | Stored In | Exact Input Hashed |
| --- | --- | --- |
| `run_metadata.content_sha256` | `profile.json` (mirrored in `evidence.json` → `profile_ref.profile_content_sha256`) | RFC 8785 canonical UTF-8 bytes of `profile.payload` |
| `run_metadata.content_sha256` | `evidence.json` | RFC 8785 canonical UTF-8 bytes of `evidence.payload` |
| `payload.config_hash` | Both `profile.json` and `evidence.json` | RFC 8785 canonical UTF-8 bytes of `payload.config` |
| `profile_ref.profile_file_sha256` | `evidence.json` **only** (never inside `profile.json`) | Exact raw bytes of `profile.json` on disk (not re-canonicalized) |

**Mandatory RFC 8785 rules:**
- Object member names sorted lexicographically by **UTF-16 code units** (RFC 8785 §3.2.3).
- Numbers serialized strictly per **RFC 8785 §3.2.2.3** (IEEE 754 shortest round-trip ECMAScript rules, including `-0` → `0`). Implementations must **not** invent a separate floating-point rounding or formatting convention.
- Strings escaped strictly per **RFC 8785 §3.2.2.2**; output is UTF-8 without BOM, without insignificant whitespace, and without a trailing newline.
- **Strict JSON / I-JSON prerequisite:** RFC 8785 operates strictly on JSON-compatible values (objects, arrays, strings, finite IEEE 754 numbers, booleans, and `null`) and does **not** define serialization for language-specific values such as `undefined`, `NaN`, `Infinity`, or `-Infinity`. Prior to RFC 8785 canonicalization, the application must enforce three distinct rules:
  1. **Statistically undefined or optional values** (e.g., `std` when `count < 2`, `skewness` when `count < 3` or `std == 0.0`, optional fields per §7.1): explicitly convert to JSON `null` before serialization.
  2. **Unexpected `NaN`, `Infinity`, or `-Infinity` computation results** (including floating-point overflow during statistical calculation): **never** convert silently to `null`; abort immediately with `error.json` (`error_code: "non_finite_computation"`).
  3. **Language-level `undefined` and unsupported non-JSON objects:** reject before invoking the RFC 8785 serializer. The JCS serializer must receive valid JSON-compatible data only.
- All SHA-256 digests are formatted as lowercase 64-character hexadecimal strings.

- **Selected JCS dependency (v0.1):** `rfc8785` (Trail of Bits, pure Python, zero transitive dependencies; **not yet installed** pending environment-setup approval). Implementations must still verify output against official RFC 8785 test vectors (§9.3). Note that `rfc8785` enforces the IEEE 754 safe-integer domain `±(2^53 - 1)` (raising an error outside that range); large CSV integer IDs remain strings in `profile.json`.
- **Verification procedure:**
- `content_sha256` / `config_hash`: parse JSON, extract `payload` (or `payload.config`), serialize using an RFC 8785-compliant JCS serializer, hash resulting UTF-8 bytes with SHA-256. This checks internal payload consistency (not external authenticity unless compared against an independently trusted digest).
- `profile_file_sha256`: hash the exact raw bytes of `profile.json` on disk. Reformatting whitespace in `profile.json` changes `profile_file_sha256` while leaving `content_sha256` unchanged. Independent verification of `profile_file_sha256` requires comparing it against a separately trusted `expected_profile_file_sha256` supplied by the caller.

---

## 4. Dataset Profiler v0.1 Specification

### 4.1 Responsibilities

Compute deterministic, objective, threshold-free facts about a single CSV file:
- File metadata, byte size, SHA-256 before/after, encoding/BOM, delimiter, and forward-compatible parse-error fields (`0`/empty in v0.1).
- Dataset dimensions (`rows`, `columns`, `total_cells`, `empty_rows_count`, `empty_columns_count`) and header-anomaly facts.
- Wire-level `raw_dtype` (always `"string"` in v0.1, independent of reader library) and objective type-inference counts (numeric parse success/failure counts, leading-zero numeric string count, narrow boolean token count).
- Mutually exclusive missing-value counts and percentages, plus separate `non_finite_count` (`Inf`, `-Inf`).
- Exact duplicate-row statistics under `exact_raw_token` semantics.
- Uniqueness statistics (`unique_raw_non_missing`, `unique_ratio_non_missing`, `is_constant`).
- Numerical statistics (`count`, `min`, `max`, `mean`, `median`, sample `std` with `ddof=1`, `q1`, `q3`, `iqr`, sample-adjusted Fisher–Pearson `skewness` `G1`, `zero_count`, `negative_count`) whenever at least one finite numeric value exists.
- Threshold-free categorical surface measurements (`top_values`, `mean_string_length`, whitespace counts, `unique_after_trim`, `unique_after_trim_and_casefold`) for every column with `non_missing_count >= 1`.

### 4.2 Non-Goals

- No outlier decisions (IQR or Z-score flags).
- No categorical inconsistency findings or collision-group recommendations.
- No semantic-type labels (e.g., `id_like`, `free_text`), severity scores, or data-quality verdicts.
- No datetime inference (deferred to v0.2).
- No permissive CSV parsing (`strict_parse: false` deferred to v0.2).
- No automatic sentinel detection (`-999`, `0`, `99999`).
- No CSV modification or row dropping.

### 4.3 Inputs, Outputs & Configuration

- **Inputs:** Path to one CSV file (read-only), Profiler config, output path for `profile.json` (must differ from input path).
- **Outputs:** `profile.json` (`profile_schema_version: "0.1.0"`) on success, or `error.json` (`error_schema_version: "0.1.0"`) on fatal failure.

| Config Field | Type | v0.1 Default / Value | Notes |
| --- | --- | --- | --- |
| `encoding` | `string` | `"utf-8"` | Strict decoding; explicit override allowed. |
| `delimiter` | `string` | `","` | Single-character delimiter; explicit override allowed. |
| `has_header` | `boolean` | `true` | If `false`, synthetic names `col_0`, `col_1`, ... are used; `raw_name: null`. |
| `strict_parse` | `boolean` | `true` | **Only `true` is supported in v0.1.** `false` must fail with `error.json`. |
| `implicit_missing_tokens` | `array<string>` | `["na", "n/a", "null", "none", "nan"]` | Stored lowercased/sorted; matched case-insensitively after trim. |
| `boolean_tokens` | `array<string>` | `["false", "true"]` | Narrow token set; stored lowercased/sorted; matched case-insensitively after trim. |
| `duplicate_rule` | `string` | `"exact_raw_decoded_field_no_trim_no_casefold_no_missing_equivalence"` | Fixed rule for v0.1. |
| `std_ddof` | `integer` | `1` | Sample standard deviation. |
| `quantile_method` | `string` | `"linear"` | Standard linear interpolation (`index = p * (n - 1)`). |
| `skewness_method` | `string` | `"adjusted_fisher_pearson_g1"` | Sample-adjusted Fisher–Pearson `G1`. |
| `sample_cap` | `integer` | `25` | Maximum items in every bounded sample/top-value list. |
| `max_file_size_bytes` | `integer` | **`TBD`** | Remains `TBD` pending local memory and runtime benchmarking (~15 GB RAM). |

### 4.4 CSV Parsing Rules

- **Selected CSV reader (v0.1):** Python standard-library `csv` module (zero external dependencies; preserves exact raw decoded strings, large integer IDs, and embedded newlines). Revisit `polars` or `duckdb` only if benchmarking shows throughput bottlenecks.
- **Required reader settings & strict validation:** Open CSV files strictly read-only with explicit `encoding` (default `"utf-8"`), `newline=""` (so embedded quoted `\n`, `\r`, and `\r\n` are preserved verbatim), and `csv.reader(..., strict=True)`. Because `csv.reader(strict=True)` **alone does not guarantee complete RFC 4180 validation**, implementations must also perform **independent row-width validation** on every record (comparing each row's field count against the header/column count) and explicitly validate empty/header/quoting edge cases, aborting with `error.json` (`malformed_csv`) on any violation.
- **Encoding & BOM:** Decode strictly as configured encoding (default UTF-8). If a UTF-8 BOM (`EF BB BF`) is present, strip it from the first field only and set `source.has_bom: true`. Non-decodable byte sequences fail with `error.json` (`encoding_error`).
- **Headers:**
  - When `has_header: true`: first CSV record defines headers. Both `column_name` and `raw_name` hold the exact decoded header string (no silent trimming or renaming). `header_anomalies` records `blank_header_indices`, `padded_header_indices`, and `duplicate_header_groups`.
  - When `has_header: false`: `header_anomalies` is `null`; every column has `raw_name: null` and deterministic synthetic `column_name: "col_<col_index>"`.
- **Strict parsing (`strict_parse: true` only):** Malformed quoting, unclosed quotes, or ragged rows (field count differing from column count) fail loudly with `error.json` (`malformed_csv`). Rows are **never** silently skipped. Consequently, any emitted v0.1 `profile.json` has `source.parse_error_count: 0` and `source.sample_parse_errors: { "items": [], "truncated": false }` (retained solely as forward-compatible placeholders for v0.2 permissive parsing).
- **Empty & headerless edge cases:**
  - A **0-byte file** (regardless of `has_header`) emits a valid `profile.json` with `rows: 0`, `columns: 0`, `total_cells: 0`, `columns: []`, `header_anomalies: null`, a deterministic warning `empty_file` in `warnings`, and `payload.status: "completed_with_warnings"`.
  - A **header-only file** (`has_header: true`, 0 data rows) emits `rows: 0`, `columns: <header_count>`, `total_cells: 0`, populated `header_anomalies`, and empty-column metrics with nullable percentages/stats per §7.1.
- **Wire-level `raw_dtype`:** Always `"string"` for all CSV columns in v0.1, independent of reader library (`csv`, `pandas`, `polars`, `duckdb`, etc.). Changing CSV engines must never alter `raw_dtype` or `content_sha256`.
- **Large integers:** Values exceeding IEEE 754 float64 exact integer range (>53 bits) must retain exact string representation for duplicate comparison, cardinality, and categorical measurements.

### 4.5 Missingness, Whitespace & Non-Finite Accounting

**Canonical whitespace set (`WS_CHARS`):** ASCII whitespace (`" "` U+0020, `"\t"`, `"\n"`, `"\r"`, `"\v"`, `"\f"`) plus all Unicode `White_Space` characters (including non-breaking space `"\u00a0"` and ideographic space `"\u3000"`). All `trim`/`strip` operations in both Profiler and Detection remove leading and trailing characters from `WS_CHARS`.

Each cell is evaluated against `total_missing_count` using three **mutually exclusive** buckets:

1. **`explicit_null_count`:** decoded raw field is exactly `""`.
2. **`implicit_missing_token_count`:** raw field is non-empty, trims to a non-empty string, and its trimmed lowercase form matches `config.implicit_missing_tokens` (e.g., `" NA "` counts **here**, not as whitespace-only). Per-token counts appear in `implicit_token_breakdown` keyed by lowercased matched token.
3. **`whitespace_only_count`:** raw field is non-empty and trims to `""` (e.g., `"   "`, `"\t"`, `"\u00a0"`, `"\u3000"`).

**Accounting invariants (for every column):**
- `total_missing_count = explicit_null_count + implicit_missing_token_count + whitespace_only_count`
- `non_missing_count = denominator_rows - total_missing_count`
- `total_missing_pct = (total_missing_count / denominator_rows) * 100` if `denominator_rows > 0`, else `null`
- `NaN` handling: Under the default configuration (`"nan"` in `config.implicit_missing_tokens`), `"nan"` / `"NaN"` / `" NAN "` is captured in `implicit_missing_token_count` (missing) and is **not** part of `non_missing_count`, `non_finite_count`, or `numeric_parse_failure_count`. If a caller explicitly removes `"nan"` from `config.implicit_missing_tokens`, it remains in `non_missing_count` and counts in `numeric_parse_failure_count` (it does not match the finite numeric grammar or explicit infinity tokens).
- `non_finite_count`: count of cells in `non_missing_count` classified as non-finite numeric values—the **disjoint union** of (a) explicit infinity tokens (`inf`, `+inf`, `-inf`, `infinity`, `+infinity`, `-infinity`, matched case-insensitively after trimming `WS_CHARS`) and (b) strings matching the finite numeric grammar (§4.6) whose IEEE 754 float64 conversion overflows to infinity. Each cell is counted at most once (no double-counting).
- **Numeric sentinels:** Values like `-999`, `0`, or `99999` are **never** classified as missing automatically.

### 4.6 Type Indicators

Computed over `non_missing_count` cells only. Numeric, non-finite, leading-zero, and boolean checks trim leading/trailing `WS_CHARS` before matching (matching the trimmed behavior of `implicit_missing_tokens`). Raw-token equality (`exact_duplicates`), `cardinality`, and `categorical_stats` **never** trim raw field values.

Every cell in `non_missing_count` is assigned to **exactly one** of three mutually exclusive numeric-classification buckets:
1. **`finite_numeric_count` (derived count):** trimmed value matches base-10 finite numeric grammar `^[+-]?(?:[0-9]+(?:\.[0-9]*)?|\.[0-9]+)(?:[eE][+-]?[0-9]+)?$` (rejects underscores, hex, octal, and binary literals) **and** converts to a **finite** IEEE 754 float64 value.
2. **`non_finite_count` (stored in `missingness.non_finite_count`):** either (a) trimmed lowercase value is an explicit infinity token (`inf`, `+inf`, `-inf`, `infinity`, `+infinity`, `-infinity`), **or** (b) trimmed value matches the finite numeric grammar above **and** its float64 conversion overflows to `+inf` or `-inf`. No cell is counted in both (a) and (b).
3. **`numeric_parse_failure_count` (stored in `type_indicators.numeric_parse_failure_count`):** any cell in `non_missing_count` matching neither bucket 1 nor bucket 2 (including `"nan"` only if `"nan"` was explicitly removed from `config.implicit_missing_tokens`).

- `numeric_parse_success_count` = `finite_numeric_count + non_finite_count` (cells recognised as finite numeric, explicit infinity, or overflowing numeric).
- **Invariant 1:** `numeric_parse_success_count + numeric_parse_failure_count == non_missing_count`.
- **Invariant 2:** `finite_numeric_count == numeric_parse_success_count - non_finite_count`.
- **Invariant 3:** `numeric_stats.count == finite_numeric_count` whenever `numeric_stats != null`; `numeric_stats == null` iff `finite_numeric_count == 0`.
- `sample_numeric_parse_failures`: bounded `{ "items": [{ "row_index", "raw_value" }], "truncated": boolean }` (max `sample_cap`), preserving untrimmed `raw_value`.
- `leading_zero_numeric_string_count`: non-missing cells whose trimmed form matches `^[+-]?0[0-9]+(?:\.[0-9]+)?$` (matches `"00412"`, `"-007"`, `"+007"`, `"00"`, `"00.5"`; excludes `"0"`, `"-0"`, `"+0"`, `"0.5"`, `"-0.5"`).
- `boolean_like_count`: non-missing cells whose trimmed lowercase value is in `config.boolean_tokens` (`["false", "true"]`).
- *Interaction note:* A whitespace-padded numeric string such as `" 10 "` counts in both `numeric_parse_success_count` (trimmed parse) and `categorical_stats.leading_or_trailing_ws_count` (raw measurement), keeping both facts auditable.
- *Note:* `datetime_like_count` is intentionally excluded from v0.1 (deferred to v0.2).

### 4.7 Exact Duplicate-Row Semantics

Two data rows are duplicates under `exact_raw_decoded_field_no_trim_no_casefold_no_missing_equivalence` if and only if they have the same field count and every column holds the **exact same raw decoded string token**, with:
- **No** whitespace trimming.
- **No** case-folding.
- **No** numeric coercion (`"1"` ≠ `"1.0"`).
- **No** missing-token equivalence (`""` ≠ `"NA"` ≠ `"null"`).
- **Record-ending newlines** (`\n` or `\r\n` outside quotes) are CSV delimiters and are **not** part of any field value.
- **Embedded newlines inside quoted fields** (`\n`, `\r`, or `\r\n` inside RFC 4180 quotes) **are preserved verbatim** and are never normalized, collapsed, or stripped.

| Row A decoded field | Row B decoded field | Exact duplicate? | Reason |
| --- | --- | --- | --- |
| `""` | `""` | **Yes** | Identical raw string `""`. |
| `"NA"` | `"NA"` | **Yes** | Identical raw string `"NA"`. |
| `""` | `"NA"` | **No** | Different raw tokens. |
| `"NA"` | `"null"` | **No** | Different raw tokens. |
| `"NA"` | `"na"` | **No** | Case differs. |
| `" NA "` | `"NA"` | **No** | Whitespace differs. |
| `"   "` | `""` | **No** | Whitespace-only ≠ empty string. |
| `"1"` | `"1.0"` | **No** | Different raw tokens. |
| `"cat"` | `"cat "` | **No** | Trailing whitespace differs. |
| `"line1\nline2"` (quoted) | `"line1\nline2"` (quoted) | **Yes** | Identical embedded LF sequence. |
| `"line1\nline2"` (quoted) | `"line1\r\nline2"` (quoted) | **No** | Embedded LF ≠ embedded CRLF. |
| `"line1\nline2"` (quoted) | `"line1 line2"` | **No** | Embedded newline ≠ space. |
| `"line1\n"` (quoted) | `"line1"` | **No** | Trailing embedded newline preserved. |
| Record ending `\r\n` | Record ending `\n` | **Yes** (if fields match) | Record delimiter is not field data. |

**Duplicate counter invariants** (example `[A, B, A, C, A, B]`, `rows = 6`, distinct = 3):
- `denominator_rows` = `6`
- `extra_duplicate_rows` = `rows - distinct_rows` = `3`
- `extra_duplicate_rows_pct` = `(3 / 6) * 100` = `50.0` (`null` if `denominator_rows == 0`)
- `rows_in_duplicate_groups` = `5` (all rows in groups with multiplicity ≥ 2)
- `distinct_duplicate_patterns` = `2` (`A`, `B`)
- `sample_extra_row_indices`: 0-based data row indices (header excluded) of *subsequent* (extra) occurrences only, sorted ascending, capped at `sample_cap`; `truncated` is `true` iff `extra_duplicate_rows > sample_cap`.

### 4.8 Cardinality, Numerical & Categorical Measurements

- **Cardinality (always populated):**
  - `unique_raw_non_missing`: distinct raw decoded strings among `non_missing_count` cells (includes non-finite tokens and parse-failure strings; `"1"` and `"1.0"` count as `2` distinct raw tokens).
  - `unique_ratio_non_missing`: `unique_raw_non_missing / non_missing_count`, or `null` if `non_missing_count == 0`.
  - `is_constant`: `unique_raw_non_missing == 1` if `non_missing_count >= 1`, else `null`.
- **`numeric_stats`:**
  - **Population rule:** Populated whenever **at least one finite numeric value exists** (`numeric_parse_success_count - non_finite_count >= 1`); otherwise `null` (e.g., empty dataset, all-null, all non-finite, or zero parseable numbers). Parse failures are reported separately in `type_indicators`.
  - Computed strictly over finite numeric values (`count >= 1`): `min`, `max`, `mean`, `median`, `q1`, `q3`, `iqr` (`q3 - q1`, linear interpolation), `zero_count`, `negative_count`.
  - `std`: sample standard deviation (`ddof=1`); `null` if `count < 2`.
  - `skewness`: sample-adjusted Fisher–Pearson `G1`:
    $$G_1 = \frac{n}{(n-1)(n-2)} \sum_{i=1}^{n} \left(\frac{x_i - \bar{x}}{s}\right)^3$$
    `null` **only** when statistically undefined (`count < 3` or `std == 0.0`). Any unexpected non-finite calculation result (`NaN`, `Infinity`, or `-Infinity`, including intermediate overflow) must **never** be converted to `null`; it must abort with `error.json` (`error_code: "non_finite_computation"`).
  - Mixed columns with parse failures populate `numeric_stats` over finite parsed values AND emit a deterministic warning `mixed_numeric_parse_failures` in `warnings`.
- **`categorical_stats`:**
  - **Population rule:** Populated for **every column with `non_missing_count >= 1`**; `null` only when `non_missing_count == 0`. Measurements are threshold-free raw string facts.
  - `top_values`: `{ "items": [{ "raw_value", "count" }], "truncated": boolean }`, sorted by `(-count, raw_value)` with `raw_value` in ascending **UTF-16 code-unit order** (§7.2).
  - `mean_string_length`: arithmetic mean length (in Unicode code points) of the **untrimmed raw decoded strings** across all `non_missing_count` cells. Enables Detection's `categorical_max_mean_length` gate to run deterministically from `profile.json` alone.
  - `leading_or_trailing_ws_count`: count of non-missing cells containing any leading or trailing character in `WS_CHARS`.
  - `internal_multi_ws_count`: count of non-missing cells whose `WS_CHARS`-stripped form contains two or more consecutive `WS_CHARS`.
  - `control_ws_count`: count of non-missing cells containing any character in `WS_CHARS` other than ASCII space `" "` (U+0020) — including `"\t"`, `"\n"`, `"\r"`, `"\v"`, `"\f"`, `"\u00a0"`, and `"\u3000"`. *(One cell may increment multiple whitespace counters simultaneously because they measure distinct properties.)*
  - `unique_after_trim`: distinct count of non-missing cells after stripping leading/trailing `WS_CHARS` (does **not** collapse internal whitespace runs).
  - `unique_after_trim_and_casefold`: distinct count of non-missing cells after stripping leading/trailing `WS_CHARS` and applying Unicode `.casefold()` (e.g., `"ß"` → `"ss"`; does **not** collapse internal whitespace runs).

### 4.9 Error Handling & Acceptance Criteria

- **Fatal errors (emit `error.json`, no invalid or partially written `profile.json`):** `file_not_found`, `unreadable_input`, `overwrite_forbidden`, `encoding_error`, `malformed_csv`, `unsupported_config` (including `strict_parse: false`), `resource_limit_exceeded` (once benchmarked), `integrity_violation` (`sha256_before != sha256_after`), `non_finite_computation`.
- **Acceptance criteria:**
  1. Produces deterministic, RFC 8259-valid `profile.json` matching `profile_schema_version: "0.1.0"`.
  2. Source CSV verified unchanged (`sha256_before == sha256_after`, `unmodified_verified: true`).
  3. Zero heuristic outlier decisions, inconsistency flags, or semantic verdicts inside `profile.json`.
  4. All required metrics, denominators, config values, and RFC 8785 hashes are accurate.
  5. No absolute paths and no silently discarded malformed rows.
  6. Every bounded list respects `sample_cap` and sets `truncated` accurately.

---

## 5. Detection Engine v0.1 Specification

### 5.1 Responsibilities

Consume `profile.json` (and read-only verified CSV where row-level extraction is required) to produce structured, evidence-grounded heuristic evaluations:
- **Deterministic type eligibility** derived separately from raw Profiler measurements.
- **`iqr_outliers`:** candidate outliers strictly outside `[Q1 - k * IQR, Q3 + k * IQR]`.
- **`zscore_outliers`:** candidate outliers with `|x - mean| / std > z_threshold`.
- **`outlier_overlap`:** composite comparison preserving `both_count`, `iqr_only_count`, and `zscore_only_count`.
- **`categorical_inconsistencies`:** casing collision groups and whitespace collision groups (excluding whitespace-only missing entries).
- **`structural_notice`:** profile-only candidate notices (`dataset:exact_duplicates`, `dataset:header_anomaly`, `col:<i>:non_finite_values`, `col:<i>:mixed_numeric_parse_failures`).
- Explicit status gating (`evaluated`, `skipped`, `not_applicable`), caveats, and RFC 6901 `evidence_refs` grounding every check and finding.

### 5.2 Non-Goals

- No recomputation or overriding of Profiler summary statistics (`mean`, `std`, `q1`, `q3`, `iqr`, `skewness`, missingness, duplicates).
- No natural-language explanations or LLM reasoning (Stage 4).
- No correction proposals or automatic edits (Stages 4–5).
- No cross-column or domain-specific business rules.
- No binary "clean / corrupted" verdicts—every finding is a **potential issue** backed by evidence.

### 5.3 Inputs, Outputs & Configuration

- **Inputs:** Validated `profile.json` (`profile_schema_version: "0.1.0"`), Detection config, optional `expected_profile_file_sha256` (independently trusted raw-byte digest for external authenticity verification of `profile.json`; **not** placed inside `payload.config`), optional/expected read-only CSV path (verified against `profile.payload.source.sha256_after`), output path for `evidence.json`.
- **Outputs:** `evidence.json` (`evidence_schema_version: "0.1.0"`) on success, or `error.json` on fatal failure.

| Config Field | Type | v0.1 Default / Value | Notes |
| --- | --- | --- | --- |
| `iqr_multiplier` | `number` | `1.5` | Strict outside fences (`< lower` or `> upper`). |
| `zscore_threshold` | `number` | `3.0` | Strict (`|z| > zscore_threshold`). |
| `min_samples_iqr` | `integer` | `20` | Configurable starting heuristic; sensitivity testing required. |
| `min_samples_zscore` | `integer` | `30` | Configurable starting heuristic (above Shiffler 1988's `n >= 11` mathematical floor for `\|Z\| > 3.0` with `ddof=1`); sensitivity testing required. |
| `skewness_warning_threshold` | `number` | `1.0` | Configurable starting heuristic (Bulmer 1979 high-skewness boundary on `\|G1\|`); sensitivity testing required. |
| `min_numeric_parse_ratio` | `number` | `0.80` | Configurable starting heuristic on `finite_numeric_count / non_missing_count` for mixed columns; sensitivity testing required. |
| `exclude_boolean_from_numeric` | `boolean` | `true` | Excludes columns where `boolean_like_count == non_missing_count`. |
| `exclude_boolean_from_categorical` | `boolean` | `true` | Excludes columns where `boolean_like_count == non_missing_count` from categorical collision checks. |
| `exclude_numeric_from_categorical` | `boolean` | `true` | Excludes pure-numeric columns from categorical collision checks. |
| `categorical_max_unique_count` | `integer` | `50` | Configurable starting heuristic (aligned with `ydata-profiling` default `cardinality_threshold = 50`); **AND** semantics. |
| `categorical_max_unique_ratio` | `number` | `0.50` | Configurable starting heuristic; **AND** semantics (small datasets with high unique-value ratios may be skipped). |
| `categorical_max_mean_length` | `number` | `50` | Configurable starting heuristic (Unicode code points); **AND** semantics; sensitivity testing required. |
| `max_examples_per_category` | `integer` | `25` | Caps example rows/collision groups per category. |

*Research caveat:* All seven v0.1 threshold defaults above (`min_samples_iqr`, `min_samples_zscore`, `skewness_warning_threshold`, `min_numeric_parse_ratio`, `categorical_max_unique_count`, `categorical_max_unique_ratio`, `categorical_max_mean_length`) are **configurable starting heuristics**, not universal statistical laws, and have **not yet been empirically validated** on Axiomind benchmark datasets. Sensitivity testing is required in subsequent experiments.

### 5.4 Deterministic Type Eligibility & Categorical Normalisation Rules

Detection derives column eligibility strictly from `profile.json` fields plus explicit config thresholds:

- **Boolean-like column:** `non_missing_count >= 1` AND `boolean_like_count == non_missing_count`.
- **Pure-numeric column:** `non_missing_count >= 1` AND `numeric_parse_failure_count == 0` AND `numeric_stats != null`.
- **Mixed-numeric candidate:** `numeric_stats != null` AND `numeric_parse_failure_count > 0`. Passes the numeric eligibility gate iff `(numeric_stats.count / non_missing_count) >= config.min_numeric_parse_ratio` (default `0.80`; configurable starting heuristic).
- **Categorical type-eligible column:** `categorical_stats != null` AND NOT (boolean-like AND `config.exclude_boolean_from_categorical == true`) AND NOT (pure-numeric AND `config.exclude_numeric_from_categorical == true`). Eligibility gate preserves **AND** semantics: `unique_raw_non_missing <= categorical_max_unique_count` **AND** `unique_ratio_non_missing <= categorical_max_unique_ratio` **AND** `mean_string_length <= categorical_max_mean_length` (defaults `50`, `0.50`, `50`; evaluated directly from `profile.json` prior to any CSV read). *Small-dataset note:* Because of **AND** semantics, small datasets where a valid categorical column happens to have a high unique-value ratio (e.g., `3 / 4 = 0.75 > 0.50`) will be `skipped` (`categorical_eligibility_gate_not_met`) unless `categorical_max_unique_ratio` is overridden.

**Categorical collision normalisation (`normalized_key`):**
- `ws_norm(raw)`: strip leading/trailing `WS_CHARS` and collapse every contiguous run of `WS_CHARS` to a single ASCII space `" "` (U+0020).
- `normalized_key(raw)`: apply Unicode `.casefold()` to `ws_norm(raw)`.
- For each `normalized_key` mapping to **≥ 2 distinct raw non-missing values** (`variants`):
  - `"whitespace_collision"`: all variants produce **1** distinct string under `ws_norm`.
  - `"case_collision"`: `ws_norm` yields **≥ 2** distinct strings (equal to the raw variant count—no whitespace differences between variants), which merge under `.casefold()`.
  - `"case_and_whitespace_collision"`: merging requires **both** `ws_norm` and `.casefold()`.
- Whitespace-only cells are excluded because they are already accounted for under `missingness.whitespace_only_count`.

**Fast-path soundness proof:** `ws_norm` performs only three kinds of transformation over `WS_CHARS`: (1) stripping leading or trailing `WS_CHARS`, (2) collapsing any contiguous run of two or more internal `WS_CHARS` to a single ASCII space `" "` (U+0020), and (3) replacing any single `WS_CHARS` character other than U+0020 (including control whitespace, `\u00a0`, `\u3000`, and all other Unicode `White_Space` characters) with U+0020. These are detected exhaustively by `leading_or_trailing_ws_count`, `internal_multi_ws_count`, and `control_ws_count`, respectively. Therefore, when all three counts equal `0`, **no** transformation applies to any non-missing cell and `ws_norm` is strictly the identity function (`ws_norm(raw) == raw`). Together with `unique_raw_non_missing == unique_after_trim_and_casefold` (meaning `.casefold()` is injective over distinct raw values), **zero** collision groups exist and no CSV read is required.

### 5.5 Check Status Semantics & Deterministic Precedence

**Definitions:**
- **`evaluated`** = the check ran (`0` or more findings).
- **`skipped`** = the check could run in principle, but a **configured gate or missing runtime input** prevented evaluation.
- **`not_applicable`** = the check does not apply to this dataset/column type, or a required statistic is mathematically undefined.

**Precedence rule:** Evaluate top-to-bottom; the **first** matching condition sets `(status, reason)`. Mathematical/structural inapplicability (`not_applicable`) always precedes configured gates (`skipped`). Any lower-precedence condition that also holds may be appended to `caveats` without changing `status` or `reason`.

#### `iqr_outliers`
1. `rows == 0` → `not_applicable` (`empty_dataset`)
2. `non_missing_count == 0` → `not_applicable` (`no_valid_numeric_values`)
3. `exclude_boolean_from_numeric == true` AND boolean-like → `not_applicable` (`column_is_boolean_like`) *(intentional reason specificity ahead of step 4, also protecting v0.2 `"0"`/`"1"` presets)*
4. `numeric_stats == null`:
   - (4a) If `non_finite_count == non_missing_count` → `not_applicable` (`all_values_non_finite`) *(includes explicit infinity tokens and float64 overflow values, with zero finite numeric values)*
   - (4b) Otherwise → `not_applicable` (`column_not_numeric`)
5. `q1 == null` or `q3 == null` or `iqr == null` → `not_applicable` (`required_statistic_undefined`)
6. `iqr == 0.0` → `not_applicable` (`iqr_is_zero`) *(precedes policy gates below because mathematical zero spread prevents fence-based outlier detection even on mixed columns)*
7. `numeric_parse_failure_count > 0` AND `(numeric_stats.count / non_missing_count) < config.min_numeric_parse_ratio` → `skipped` (`numeric_eligibility_gate_not_met`)
8. `numeric_stats.count < config.min_samples_iqr` → `skipped` (`insufficient_samples`)
9. No source CSV provided (profile-only mode) → `skipped` (`source_csv_not_provided`)
10. Otherwise → `evaluated` (`reason: null`)

#### `zscore_outliers`
1. `rows == 0` → `not_applicable` (`empty_dataset`)
2. `non_missing_count == 0` → `not_applicable` (`no_valid_numeric_values`)
3. `exclude_boolean_from_numeric == true` AND boolean-like → `not_applicable` (`column_is_boolean_like`) *(intentional reason specificity ahead of step 4)*
4. `numeric_stats == null`:
   - (4a) If `non_finite_count == non_missing_count` → `not_applicable` (`all_values_non_finite`) *(includes explicit infinity tokens and float64 overflow values, with zero finite numeric values)*
   - (4b) Otherwise → `not_applicable` (`column_not_numeric`)
5. `mean == null` or `std == null` → `not_applicable` (`required_statistic_undefined`)
6. `std == 0.0` → `not_applicable` (`std_is_zero`) *(precedes policy gates below because division by zero prevents Z-score calculation)*
7. `numeric_parse_failure_count > 0` AND `(numeric_stats.count / non_missing_count) < config.min_numeric_parse_ratio` → `skipped` (`numeric_eligibility_gate_not_met`)
8. `numeric_stats.count < config.min_samples_zscore` → `skipped` (`insufficient_samples`)
9. No source CSV provided (profile-only mode) → `skipped` (`source_csv_not_provided`)
10. Otherwise → `evaluated` (`reason: null`) — attach caveat `"high_skewness_may_reduce_zscore_reliability"` when `skewness != null` and `|skewness| >= config.skewness_warning_threshold` (default `1.0`).

#### `outlier_overlap` (Complete 3×3 Deterministic Matrix)
1. `rows == 0` → `not_applicable` (`empty_dataset`)
2. Else combine `(iqr_outliers.status, zscore_outliers.status)`:

| `iqr_outliers` \ `zscore_outliers` | `not_applicable` | `skipped` | `evaluated` |
| --- | --- | --- | --- |
| **`not_applicable`** | `not_applicable` (`source_check_not_applicable`) | `not_applicable` (`source_check_not_applicable`) | `not_applicable` (`source_check_not_applicable`) |
| **`skipped`** | `not_applicable` (`source_check_not_applicable`) | `skipped` (`source_check_skipped`) | `skipped` (`source_check_skipped`) |
| **`evaluated`** | `not_applicable` (`source_check_not_applicable`) | `skipped` (`source_check_skipped`) | `evaluated` (`null`) |

#### `categorical_inconsistencies`
1. `rows == 0` → `not_applicable` (`empty_dataset`)
2. `categorical_stats == null` (`non_missing_count == 0`) → `not_applicable` (`no_valid_categorical_values`)
3. `exclude_boolean_from_categorical == true` AND boolean-like → `not_applicable` (`column_is_boolean_like`)
4. `exclude_numeric_from_categorical == true` AND pure-numeric → `not_applicable` (`column_is_numeric`)
5. Fails configured categorical eligibility gate (`unique_raw_non_missing > categorical_max_unique_count`, `unique_ratio_non_missing > categorical_max_unique_ratio`, or `mean_string_length > categorical_max_mean_length`; defaults `50`, `0.50`, `50` with **AND** semantics) → `skipped` (`categorical_eligibility_gate_not_met`)
6. Fast path: `unique_raw_non_missing == unique_after_trim_and_casefold` AND `leading_or_trailing_ws_count == 0` AND `internal_multi_ws_count == 0` AND `control_ws_count == 0` → `evaluated` (`reason: null`, 0 findings; no CSV read needed). Because those three whitespace counts exhaustively detect leading/trailing `WS_CHARS`, multi-character internal `WS_CHARS` runs, and every non-U+0020 `WS_CHARS` character (including Unicode `White_Space` normalization), all three being `0` guarantees `ws_norm(raw) == raw` (strict identity) on every non-missing cell; equality of unique counts then guarantees `.casefold()` creates no collisions.
7. No source CSV provided (profile-only mode) → `skipped` (`source_csv_not_provided`)
8. Otherwise → `evaluated` (`reason: null`)

#### `structural_notice` (profile-only; no CSV read required)
- `dataset:header_anomaly`: `header_anomalies == null` (`has_header == false` or 0-byte file) → `not_applicable` (`no_header_row`); else → `evaluated` (`null`).
- `dataset:exact_duplicates`, `col:<i>:non_finite_values`: `rows == 0` → `not_applicable` (`empty_dataset`); else → `evaluated` (`null`).
- `col:<i>:mixed_numeric_parse_failures`: emitted **only** when `rows > 0`, `numeric_stats != null`, and `numeric_parse_failure_count > 0`, with `status: "evaluated"` (`reason: null`). Empty datasets (`rows == 0`), pure-numeric columns (`numeric_parse_failure_count == 0`), and completely non-numeric columns (`numeric_stats == null`, even when `numeric_parse_failure_count > 0`) do **not** emit this check. Profiler's `type_indicators.numeric_parse_failure_count` and `sample_numeric_parse_failures` remain unchanged.

### 5.6 Scenario Table (Precedence Applied Consistently)

*(For numeric-gate rows below, sample-size and parse-ratio gates are expressed symbolically so the table remains valid under any configured values; see §5.3 for v0.1 starting defaults.)*

| Column Scenario | Key `profile.json` Facts | `iqr_outliers` | `zscore_outliers` | `outlier_overlap` |
| --- | --- | --- | --- | --- |
| **Empty** (header-only, `rows = 0`) | `numeric_stats: null`, `categorical_stats: null` | `not_applicable` (`empty_dataset`) | `not_applicable` (`empty_dataset`) | `not_applicable` (`empty_dataset`) |
| **All-null** (`rows = 10`, all `""`/`"NA"`) | `non_missing_count: 0`, `numeric_stats: null`, `categorical_stats: null` | `not_applicable` (`no_valid_numeric_values`) | `not_applicable` (`no_valid_numeric_values`) | `not_applicable` (`source_check_not_applicable`) |
| **All-non-finite** (`["Inf", "-Inf"]`, `["inf", "1e500"]`) | `non_finite_count == non_missing_count`, `finite_numeric_count == 0`, `numeric_stats: null` | `not_applicable` (`all_values_non_finite`) | `not_applicable` (`all_values_non_finite`) | `not_applicable` (`source_check_not_applicable`) |
| **Boolean-like** (`["true", "false"]`) | `boolean_like_count == non_missing_count`, `numeric_stats: null` | `not_applicable` (`column_is_boolean_like`) | `not_applicable` (`column_is_boolean_like`) | `not_applicable` (`source_check_not_applicable`) |
| **Non-numeric** (`["New York", "Boston"]`) | `numeric_stats: null`, `categorical_stats` populated | `not_applicable` (`column_not_numeric`) | `not_applicable` (`column_not_numeric`) | `not_applicable` (`source_check_not_applicable`) |
| **Single-value** (`rows = 1`, `"42"`) | `count: 1`, `std: null`, `iqr: 0.0`, `skewness: null`, `categorical_stats` populated | `not_applicable` (`iqr_is_zero`) *(caveat if gate > 1: `insufficient_samples`)* | `not_applicable` (`required_statistic_undefined`) *(caveat if gate > 1: `insufficient_samples`)* | `not_applicable` (`source_check_not_applicable`) |
| **Constant** (`rows = 10`, all `"42"`) | `count: 10`, `std: 0.0`, `iqr: 0.0`, `skewness: null`, `categorical_stats` populated | `not_applicable` (`iqr_is_zero`) | `not_applicable` (`std_is_zero`) | `not_applicable` (`source_check_not_applicable`) |
| **Raw-different constant** (`["1", "1.0"]`) | `unique_raw_non_missing: 2`, `is_constant: false`, `std: 0.0`, `iqr: 0.0` | `not_applicable` (`iqr_is_zero`) | `not_applicable` (`std_is_zero`) | `not_applicable` (`source_check_not_applicable`) |
| **Mixed column, spread > 0, fails parse ratio** | `count / non_missing_count < min_numeric_parse_ratio`, `std > 0`, `iqr > 0` | `skipped` (`numeric_eligibility_gate_not_met`) | `skipped` (`numeric_eligibility_gate_not_met`) | `skipped` (`source_check_skipped`) |
| **Insufficient sample, spread > 0** (`[10, 20, 30]`, gates > 3) | `count: 3`, `std: 10.0`, `iqr: 10.0`, `skewness: 0.0` | `skipped` (`insufficient_samples`) | `skipped` (`insufficient_samples`) | `skipped` (`source_check_skipped`) |
| **Mixed gate** (`count >= min_samples_iqr` and `< min_samples_zscore`, `std > 0`, `iqr > 0`) | passes IQR gate, fails Z-score gate | `evaluated` (`null`) | `skipped` (`insufficient_samples`) | `skipped` (`source_check_skipped`) |

### 5.7 Error Handling & Acceptance Criteria

- **Fatal errors (emit `error.json`, no `evidence.json`):** `file_not_found`, `unreadable_input`, `encoding_error`, `malformed_csv`, `unsupported_config`, `invalid_profile`, `schema_version_unsupported`, `profile_hash_mismatch`, `source_hash_mismatch`, `missing_required_field`, `overwrite_forbidden`, `non_finite_computation`.
- **Acceptance criteria:**
  1. Every check and finding resolves valid RFC 6901 `evidence_refs` without cycles.
  2. Strict RFC 8259 JSON matching `evidence_schema_version: "0.1.0"`.
  3. SHA-256 verified before and after every row-level CSV read; zero drift tolerated.
  4. Precedence table followed identically across all checks and edge cases.
  5. Separate IQR, Z-score, and overlap counts preserved; disagreements never collapsed.
  6. Example lists capped at `max_examples_per_category` (25) with accurate `truncated` booleans.
  7. Zero absolute local file paths in `evidence.json` or `error.json`.

---

## 6. JSON Contracts (`profile.json`, `evidence.json`, `error.json`)

### 6.1 Top-Level Split

Both `profile.json` and `evidence.json` separate:
- **`run_metadata`** — volatile execution fields (`run_id`, `generated_at_utc`) plus derived `content_sha256`.
- **`payload`** — strictly deterministic content hashed via RFC 8785 (JCS).

Valid emitted `profile.json` and `evidence.json` artifacts satisfy the strict status invariant:
- `payload.status == "completed"` **iff** `len(payload.warnings) == 0`.
- `payload.status == "completed_with_warnings"` **iff** `len(payload.warnings) >= 1`.

Fatal failures never emit `profile.json` or `evidence.json`; they emit `error.json` only.

### 6.2 Bounded List Wrapper

Every capped array uses the uniform wrapper:
- `{ "items": [ ... ], "truncated": boolean }`
- Invariant: `len(items) <= sample_cap` (or `max_examples_per_category`); `truncated` is `true` iff the total underlying count exceeds the cap.

### 6.3 Illustrative Representative Example — `profile.json` (`0.1.0`, Non-Normative)

Derived from a 6-row UTF-8 CSV (`score,city`, LF `\n` line endings, trailing newline; exact raw length = **68 bytes**) where Row 0 = `("30", "New York")`, Row 1 = `("10", "new york ")`, Row 2 = `("20", "Boston")`, Row 3 = `("40", "NA")`, Row 4 = `("50", "")`, Row 5 = `("30", "New York")`. All numeric and string-length statistics below are exact hand-verified values. Cryptographic digests are explicit placeholders, and `"TBD"` appears only where §4.3 marks a parameter unresolved (concrete typed values are required for strict production schema validation).

```json
{
  "run_metadata": {
    "run_id": "<volatile-run-id>",
    "generated_at_utc": "<volatile-iso8601-utc>",
    "content_sha256": "<64-hex-sha256-of-rfc8785-payload>"
  },
  "payload": {
    "profile_schema_version": "0.1.0",
    "profiler_version": "0.1.0",
    "status": "completed",
    "config_hash": "<64-hex-sha256-of-rfc8785-config>",
    "config": {
      "encoding": "utf-8",
      "delimiter": ",",
      "has_header": true,
      "strict_parse": true,
      "implicit_missing_tokens": ["n/a", "na", "nan", "none", "null"],
      "boolean_tokens": ["false", "true"],
      "duplicate_rule": "exact_raw_decoded_field_no_trim_no_casefold_no_missing_equivalence",
      "std_ddof": 1,
      "quantile_method": "linear",
      "skewness_method": "adjusted_fisher_pearson_g1",
      "sample_cap": 25,
      "max_file_size_bytes": "TBD"
    },
    "source": {
      "file_label": "sample_dataset.csv",
      "size_bytes": 68,
      "sha256_before": "<64-hex-sha256-of-raw-csv-bytes>",
      "sha256_after": "<64-hex-sha256-of-raw-csv-bytes>",
      "unmodified_verified": true,
      "encoding_used": "utf-8",
      "has_bom": false,
      "delimiter_used": ",",
      "parse_error_count": 0,
      "sample_parse_errors": {
        "items": [],
        "truncated": false
      }
    },
    "dataset_summary": {
      "rows": 6,
      "columns": 2,
      "total_cells": 12,
      "empty_rows_count": 0,
      "empty_columns_count": 0,
      "header_anomalies": {
        "blank_header_indices": [],
        "padded_header_indices": [],
        "duplicate_header_groups": []
      },
      "exact_duplicates": {
        "denominator_rows": 6,
        "extra_duplicate_rows": 1,
        "extra_duplicate_rows_pct": 16.666666666666668,
        "rows_in_duplicate_groups": 2,
        "distinct_duplicate_patterns": 1,
        "sample_extra_row_indices": {
          "items": [5],
          "truncated": false
        }
      }
    },
    "columns": [
      {
        "col_index": 0,
        "column_name": "score",
        "raw_name": "score",
        "raw_dtype": "string",
        "type_indicators": {
          "non_missing_count": 6,
          "numeric_parse_success_count": 6,
          "numeric_parse_failure_count": 0,
          "sample_numeric_parse_failures": {
            "items": [],
            "truncated": false
          },
          "leading_zero_numeric_string_count": 0,
          "boolean_like_count": 0
        },
        "missingness": {
          "denominator_rows": 6,
          "explicit_null_count": 0,
          "implicit_missing_token_count": 0,
          "implicit_token_breakdown": {},
          "whitespace_only_count": 0,
          "total_missing_count": 0,
          "total_missing_pct": 0.0,
          "non_missing_count": 6,
          "non_finite_count": 0
        },
        "cardinality": {
          "unique_raw_non_missing": 5,
          "unique_ratio_non_missing": 0.8333333333333334,
          "is_constant": false
        },
        "numeric_stats": {
          "count": 6,
          "min": 10.0,
          "max": 50.0,
          "mean": 30.0,
          "median": 30.0,
          "std": 14.142135623730951,
          "q1": 22.5,
          "q3": 37.5,
          "iqr": 15.0,
          "skewness": 0.0,
          "zero_count": 0,
          "negative_count": 0
        },
        "categorical_stats": {
          "top_values": {
            "items": [
              { "raw_value": "30", "count": 2 },
              { "raw_value": "10", "count": 1 },
              { "raw_value": "20", "count": 1 },
              { "raw_value": "40", "count": 1 },
              { "raw_value": "50", "count": 1 }
            ],
            "truncated": false
          },
          "mean_string_length": 2.0,
          "leading_or_trailing_ws_count": 0,
          "internal_multi_ws_count": 0,
          "control_ws_count": 0,
          "unique_after_trim": 5,
          "unique_after_trim_and_casefold": 5
        }
      },
      {
        "col_index": 1,
        "column_name": "city",
        "raw_name": "city",
        "raw_dtype": "string",
        "type_indicators": {
          "non_missing_count": 4,
          "numeric_parse_success_count": 0,
          "numeric_parse_failure_count": 4,
          "sample_numeric_parse_failures": {
            "items": [
              { "row_index": 0, "raw_value": "New York" },
              { "row_index": 1, "raw_value": "new york " },
              { "row_index": 2, "raw_value": "Boston" },
              { "row_index": 5, "raw_value": "New York" }
            ],
            "truncated": false
          },
          "leading_zero_numeric_string_count": 0,
          "boolean_like_count": 0
        },
        "missingness": {
          "denominator_rows": 6,
          "explicit_null_count": 1,
          "implicit_missing_token_count": 1,
          "implicit_token_breakdown": {
            "na": 1
          },
          "whitespace_only_count": 0,
          "total_missing_count": 2,
          "total_missing_pct": 33.333333333333336,
          "non_missing_count": 4,
          "non_finite_count": 0
        },
        "cardinality": {
          "unique_raw_non_missing": 3,
          "unique_ratio_non_missing": 0.75,
          "is_constant": false
        },
        "numeric_stats": null,
        "categorical_stats": {
          "top_values": {
            "items": [
              { "raw_value": "New York", "count": 2 },
              { "raw_value": "Boston", "count": 1 },
              { "raw_value": "new york ", "count": 1 }
            ],
            "truncated": false
          },
          "mean_string_length": 7.75,
          "leading_or_trailing_ws_count": 1,
          "internal_multi_ws_count": 0,
          "control_ws_count": 0,
          "unique_after_trim": 3,
          "unique_after_trim_and_casefold": 2
        }
      }
    ],
    "warnings": []
  }
}
```

*(Note: `parse_error_count` and `sample_parse_errors` are fixed at `0` / empty in v0.1 because `strict_parse: true` is the only supported mode; they are retained as forward-compatible placeholders for v0.2 permissive parsing. When `has_header: false`, `columns[i].raw_name` is `null` and `columns[i].column_name` is `"col_0"`, `"col_1"`, etc.)*

### 6.4 Illustrative Representative Example — `evidence.json` (`0.1.0`, Non-Normative)

Paired with the 6-row `profile.json` example above, showing all applicable v0.1 checks for both columns in strict canonical order (§7.2). Neither `score` (`numeric_parse_failure_count == 0`) nor `city` (`numeric_stats == null`) emits `mixed_numeric_parse_failures` (§5.5). With the v0.1 starting defaults (`min_samples_iqr = 20`, `min_samples_zscore = 30`), `score` (`count = 6`) returns `skipped` (`insufficient_samples`). **Illustrative override note:** this non-normative example overrides `categorical_max_unique_ratio` to `1.0` (instead of the v0.1 default `0.50`) solely to demonstrate an `evaluated` categorical collision check and `source_read_count: 1` on a 6-row table. Under the actual v0.1 default (`0.50`, **AND** semantics), `city` (`unique_ratio_non_missing = 0.75 > 0.50`) returns `skipped` (`categorical_eligibility_gate_not_met`), resulting in `source_read_count: 0` and `source_sha256_verified_before_and_after: null`. All RFC 6901 pointers are exact and ordered by UTF-16 code units (note: `"evidence#/payload/checks/11"` precedes `"evidence#/payload/checks/8"` because `'1'` < `'8'`).

```json
{
  "run_metadata": {
    "run_id": "<volatile-run-id>",
    "generated_at_utc": "<volatile-iso8601-utc>",
    "content_sha256": "<64-hex-sha256-of-rfc8785-payload>"
  },
  "payload": {
    "evidence_schema_version": "0.1.0",
    "detector_version": "0.1.0",
    "status": "completed",
    "config_hash": "<64-hex-sha256-of-rfc8785-config>",
    "profile_ref": {
      "profile_file_label": "profile.json",
      "profile_schema_version": "0.1.0",
      "profile_file_sha256": "<64-hex-sha256-of-raw-profile-json-bytes>",
      "profile_file_hash_verified": null,
      "profile_content_sha256": "<64-hex-sha256-of-rfc8785-profile-payload>",
      "source_file_label": "sample_dataset.csv",
      "source_sha256": "<64-hex-sha256-of-raw-csv-bytes>",
      "source_read_count": 1,
      "source_sha256_verified_before_and_after": true
    },
    "config": {
      "iqr_multiplier": 1.5,
      "zscore_threshold": 3.0,
      "min_samples_iqr": 20,
      "min_samples_zscore": 30,
      "skewness_warning_threshold": 1.0,
      "min_numeric_parse_ratio": 0.80,
      "exclude_boolean_from_numeric": true,
      "exclude_boolean_from_categorical": true,
      "exclude_numeric_from_categorical": true,
      "categorical_max_unique_count": 50,
      "categorical_max_unique_ratio": 1.0,
      "categorical_max_mean_length": 50,
      "max_examples_per_category": 25
    },
    "checks": [
      {
        "check_id": "dataset:exact_duplicates",
        "check_type": "structural_notice",
        "scope": "dataset",
        "col_index": null,
        "status": "evaluated",
        "reason": null,
        "parameters": {},
        "metrics": {
          "extra_duplicate_rows": 1,
          "extra_duplicate_rows_pct": 16.666666666666668
        },
        "examples": {
          "items": [5],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/dataset_summary/exact_duplicates/denominator_rows",
          "profile#/payload/dataset_summary/exact_duplicates/extra_duplicate_rows"
        ],
        "caveats": []
      },
      {
        "check_id": "dataset:header_anomaly",
        "check_type": "structural_notice",
        "scope": "dataset",
        "col_index": null,
        "status": "evaluated",
        "reason": null,
        "parameters": {},
        "metrics": {
          "blank_header_count": 0,
          "padded_header_count": 0,
          "duplicate_header_group_count": 0
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/dataset_summary/header_anomalies/blank_header_indices",
          "profile#/payload/dataset_summary/header_anomalies/duplicate_header_groups",
          "profile#/payload/dataset_summary/header_anomalies/padded_header_indices"
        ],
        "caveats": []
      },
      {
        "check_id": "col:0:categorical_inconsistencies",
        "check_type": "categorical_inconsistencies",
        "scope": "column",
        "col_index": 0,
        "status": "not_applicable",
        "reason": "column_is_numeric",
        "parameters": {
          "exclude_boolean_from_categorical": true,
          "exclude_numeric_from_categorical": true
        },
        "metrics": {
          "collision_group_count": null,
          "case_collision_group_count": null,
          "whitespace_collision_group_count": null,
          "case_and_whitespace_collision_group_count": null,
          "whitespace_variant_count": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/0/missingness/non_missing_count",
          "profile#/payload/columns/0/numeric_stats",
          "profile#/payload/columns/0/type_indicators/numeric_parse_failure_count",
          "profile#/payload/columns/0/type_indicators/numeric_parse_success_count"
        ],
        "caveats": []
      },
      {
        "check_id": "col:0:iqr_outliers",
        "check_type": "iqr_outliers",
        "scope": "column",
        "col_index": 0,
        "status": "skipped",
        "reason": "insufficient_samples",
        "parameters": {
          "iqr_multiplier": 1.5,
          "min_samples_iqr": 20
        },
        "metrics": {
          "lower_bound": null,
          "upper_bound": null,
          "count": null,
          "pct_of_valid": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/0/numeric_stats/count",
          "profile#/payload/columns/0/numeric_stats/iqr"
        ],
        "caveats": []
      },
      {
        "check_id": "col:0:outlier_overlap",
        "check_type": "outlier_overlap",
        "scope": "column",
        "col_index": 0,
        "status": "skipped",
        "reason": "source_check_skipped",
        "parameters": {},
        "metrics": {
          "both_count": null,
          "iqr_only_count": null,
          "zscore_only_count": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "evidence#/payload/checks/3",
          "evidence#/payload/checks/6"
        ],
        "caveats": []
      },
      {
        "check_id": "col:0:non_finite_values",
        "check_type": "structural_notice",
        "scope": "column",
        "col_index": 0,
        "status": "evaluated",
        "reason": null,
        "parameters": {},
        "metrics": {
          "non_finite_count": 0
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/0/missingness/non_finite_count"
        ],
        "caveats": []
      },
      {
        "check_id": "col:0:zscore_outliers",
        "check_type": "zscore_outliers",
        "scope": "column",
        "col_index": 0,
        "status": "skipped",
        "reason": "insufficient_samples",
        "parameters": {
          "zscore_threshold": 3.0,
          "min_samples_zscore": 30
        },
        "metrics": {
          "lower_bound": null,
          "upper_bound": null,
          "count": null,
          "pct_of_valid": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/0/numeric_stats/count",
          "profile#/payload/columns/0/numeric_stats/mean",
          "profile#/payload/columns/0/numeric_stats/std"
        ],
        "caveats": []
      },
      {
        "check_id": "col:1:categorical_inconsistencies",
        "check_type": "categorical_inconsistencies",
        "scope": "column",
        "col_index": 1,
        "status": "evaluated",
        "reason": null,
        "parameters": {
          "categorical_max_mean_length": 50,
          "categorical_max_unique_count": 50,
          "categorical_max_unique_ratio": 1.0,
          "exclude_boolean_from_categorical": true,
          "exclude_numeric_from_categorical": true,
          "max_examples_per_category": 25
        },
        "metrics": {
          "collision_group_count": 1,
          "case_collision_group_count": 0,
          "whitespace_collision_group_count": 0,
          "case_and_whitespace_collision_group_count": 1,
          "whitespace_variant_count": 1
        },
        "examples": {
          "items": [
            {
              "kind": "case_and_whitespace_collision",
              "normalized_key": "new york",
              "total_count": 3,
              "variants": [
                { "raw_value": "New York", "count": 2 },
                { "raw_value": "new york ", "count": 1 }
              ]
            }
          ],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/1/cardinality/unique_raw_non_missing",
          "profile#/payload/columns/1/categorical_stats/control_ws_count",
          "profile#/payload/columns/1/categorical_stats/internal_multi_ws_count",
          "profile#/payload/columns/1/categorical_stats/leading_or_trailing_ws_count",
          "profile#/payload/columns/1/categorical_stats/mean_string_length",
          "profile#/payload/columns/1/categorical_stats/unique_after_trim",
          "profile#/payload/columns/1/categorical_stats/unique_after_trim_and_casefold"
        ],
        "caveats": [
          "potential_label_inconsistency_not_confirmed_error"
        ]
      },
      {
        "check_id": "col:1:iqr_outliers",
        "check_type": "iqr_outliers",
        "scope": "column",
        "col_index": 1,
        "status": "not_applicable",
        "reason": "column_not_numeric",
        "parameters": {},
        "metrics": {
          "lower_bound": null,
          "upper_bound": null,
          "count": null,
          "pct_of_valid": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/1/missingness/non_missing_count",
          "profile#/payload/columns/1/numeric_stats",
          "profile#/payload/columns/1/type_indicators/boolean_like_count"
        ],
        "caveats": []
      },
      {
        "check_id": "col:1:outlier_overlap",
        "check_type": "outlier_overlap",
        "scope": "column",
        "col_index": 1,
        "status": "not_applicable",
        "reason": "source_check_not_applicable",
        "parameters": {},
        "metrics": {
          "both_count": null,
          "iqr_only_count": null,
          "zscore_only_count": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "evidence#/payload/checks/11",
          "evidence#/payload/checks/8"
        ],
        "caveats": []
      },
      {
        "check_id": "col:1:non_finite_values",
        "check_type": "structural_notice",
        "scope": "column",
        "col_index": 1,
        "status": "evaluated",
        "reason": null,
        "parameters": {},
        "metrics": {
          "non_finite_count": 0
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/1/missingness/non_finite_count"
        ],
        "caveats": []
      },
      {
        "check_id": "col:1:zscore_outliers",
        "check_type": "zscore_outliers",
        "scope": "column",
        "col_index": 1,
        "status": "not_applicable",
        "reason": "column_not_numeric",
        "parameters": {},
        "metrics": {
          "lower_bound": null,
          "upper_bound": null,
          "count": null,
          "pct_of_valid": null
        },
        "examples": {
          "items": [],
          "truncated": false
        },
        "evidence_refs": [
          "profile#/payload/columns/1/missingness/non_missing_count",
          "profile#/payload/columns/1/numeric_stats",
          "profile#/payload/columns/1/type_indicators/boolean_like_count"
        ],
        "caveats": []
      }
    ],
    "findings": [
      {
        "finding_id": "dataset:exact_duplicates_present",
        "code": "exact_duplicates_present",
        "scope": "dataset",
        "col_index": null,
        "check_ref": "evidence#/payload/checks/0",
        "evidence_refs": [
          "profile#/payload/dataset_summary/exact_duplicates/denominator_rows",
          "profile#/payload/dataset_summary/exact_duplicates/extra_duplicate_rows"
        ],
        "caveats": []
      },
      {
        "finding_id": "col:1:categorical_inconsistency_candidate",
        "code": "categorical_inconsistency_candidate",
        "scope": "column",
        "col_index": 1,
        "check_ref": "evidence#/payload/checks/7",
        "evidence_refs": [
          "profile#/payload/columns/1/cardinality/unique_raw_non_missing",
          "profile#/payload/columns/1/categorical_stats/leading_or_trailing_ws_count",
          "profile#/payload/columns/1/categorical_stats/mean_string_length",
          "profile#/payload/columns/1/categorical_stats/unique_after_trim",
          "profile#/payload/columns/1/categorical_stats/unique_after_trim_and_casefold"
        ],
        "caveats": [
          "potential_label_inconsistency_not_confirmed_error"
        ]
      }
    ],
    "warnings": []
  }
}
```

### 6.5 Representative Example — `error.json` (`0.1.0`)

Emitted **instead of** `profile.json` or `evidence.json` on fatal failure:

```json
{
  "error_schema_version": "0.1.0",
  "component": "detector",
  "generated_at_utc": "<volatile-iso8601-utc>",
  "error_code": "source_hash_mismatch",
  "message": "Source CSV SHA-256 changed after profiling; evidence generation aborted.",
  "details": {
    "file_label": "sample_dataset.csv",
    "phase": "before_read",
    "read_number": 1,
    "expected_sha256": "<64-hex-expected-sha256>",
    "actual_sha256": "<64-hex-actual-sha256>"
  }
}
```

Supported `error_code` values: `file_not_found`, `unreadable_input`, `overwrite_forbidden`, `encoding_error`, `malformed_csv`, `unsupported_config`, `resource_limit_exceeded`, `integrity_violation`, `invalid_profile`, `schema_version_unsupported`, `profile_hash_mismatch`, `source_hash_mismatch`, `missing_required_field`, `non_finite_computation`.

### 6.6 Sub-Schema & Emission Trigger Definitions

#### Common `profile.json` Object Shapes

| Location | Item / Object Shape |
| --- | --- |
| `payload.warnings[]` / `evidence.payload.warnings[]` | `{ "code": string, "scope": "dataset" \| "column", "col_index": integer \| null, "message": string }` (no timestamps, paths, or private cell values). |
| `header_anomalies.duplicate_header_groups[]` | `{ "raw_name": string, "indices": array<integer> }` (`indices` ascending, length ≥ 2). |
| `sample_parse_errors.items[]` | `{ "row_index": integer, "reason": string }` (always empty in v0.1). |
| `sample_numeric_parse_failures.items[]` | `{ "row_index": integer, "raw_value": string }` (`raw_value` untrimmed). |
| `categorical_stats.top_values.items[]` | `{ "raw_value": string, "count": integer }` (`count >= 1`). |

#### Per-`check_type` Schemas (`evidence.json`)

| `check_type` | `parameters` | `metrics` (all nullable when status ≠ `evaluated`) | `examples.items[]` |
| --- | --- | --- | --- |
| `iqr_outliers` | `iqr_multiplier`, `min_samples_iqr` (plus `min_numeric_parse_ratio` if mixed) | `lower_bound`, `upper_bound`, `count`, `pct_of_valid` | `{ "row_index": int, "value": number }` |
| `zscore_outliers` | `zscore_threshold`, `min_samples_zscore` (plus `min_numeric_parse_ratio` if mixed) | `lower_bound` (`mean - z*std`), `upper_bound` (`mean + z*std`), `count`, `pct_of_valid` | `{ "row_index": int, "value": number, "z_score": number }` |
| `outlier_overlap` | `{}` | `both_count`, `iqr_only_count`, `zscore_only_count` | Always `[]` (`truncated: false`) |
| `categorical_inconsistencies` | `exclude_boolean_from_categorical`, `exclude_numeric_from_categorical`, `categorical_max_unique_count`, `categorical_max_unique_ratio`, `categorical_max_mean_length`, `max_examples_per_category` | `collision_group_count` (sum of the 3 group counts below), `case_collision_group_count`, `whitespace_collision_group_count`, `case_and_whitespace_collision_group_count`, `whitespace_variant_count` (count of distinct raw values containing leading/trailing, repeated internal, or non-`" "` whitespace) | `{ "kind": "case_collision" \| "whitespace_collision" \| "case_and_whitespace_collision", "normalized_key": string, "total_count": int, "variants": [{ "raw_value": string, "count": int }] }` |
| `structural_notice` (`dataset:exact_duplicates`) | `{}` | `extra_duplicate_rows`, `extra_duplicate_rows_pct` | `row_index` integers (copied from `sample_extra_row_indices`) |
| `structural_notice` (`dataset:header_anomaly`) | `{}` | `blank_header_count`, `padded_header_count`, `duplicate_header_group_count` | `{ "kind": "blank" \| "padded" \| "duplicate", "indices": array<int> }` |
| `structural_notice` (`col:<i>:non_finite_values`) | `{}` | `non_finite_count` | Always `[]` (`truncated: false`) |
| `structural_notice` (`col:<i>:mixed_numeric_parse_failures`) — *emitted only when `rows > 0`, `numeric_stats != null`, and `numeric_parse_failure_count > 0`* | `{}` | `numeric_parse_failure_count` | Always `[]` (`truncated: false`; samples live in `profile.json`) |

#### `findings[]` Emission Triggers

| `check_id` | Emits Finding Iff | `finding.code` |
| --- | --- | --- |
| `dataset:exact_duplicates` | `status == "evaluated"` AND `extra_duplicate_rows > 0` | `exact_duplicates_present` |
| `dataset:header_anomaly` | `status == "evaluated"` AND any anomaly count `> 0` | `header_anomaly_present` |
| `col:<i>:non_finite_values` | `status == "evaluated"` AND `non_finite_count > 0` | `non_finite_values_present` |
| `col:<i>:mixed_numeric_parse_failures` | Check is emitted (`rows > 0`, `numeric_stats != null`, `numeric_parse_failure_count > 0`) AND `status == "evaluated"` | `mixed_numeric_parse_failures_present` |
| `col:<i>:iqr_outliers` | `status == "evaluated"` AND `count > 0` | `iqr_outlier_candidate` |
| `col:<i>:zscore_outliers` | `status == "evaluated"` AND `count > 0` | `zscore_outlier_candidate` |
| `col:<i>:outlier_overlap` | **Never emits a finding** (comparison summary only) | *(none)* |
| `col:<i>:categorical_inconsistencies` | `status == "evaluated"` AND `collision_group_count > 0` | `categorical_inconsistency_candidate` |

#### `error.json` `details` Fields by `error_code`

| `error_code` | Expected `details` Keys (no absolute paths or private cell values) |
| --- | --- |
| `file_not_found`, `unreadable_input` | `file_label` |
| `overwrite_forbidden` | `file_label`, `conflicting_role` (`"source_csv" \| "profile_json"`) |
| `encoding_error` | `file_label`, `encoding`, `byte_offset` (optional) |
| `malformed_csv` | `file_label`, `line_number` (optional), `expected_columns`, `actual_columns` (optional) |
| `unsupported_config` | `field`, `reason` |
| `resource_limit_exceeded` | `file_label`, `size_bytes`, `max_file_size_bytes` |
| `integrity_violation` | `file_label`, `sha256_before`, `sha256_after` |
| `invalid_profile` | `profile_file_label`, `reason` |
| `schema_version_unsupported` | `artifact`, `expected_version`, `actual_version` |
| `profile_hash_mismatch` | `profile_file_label`, `check` (`"expected_file_sha256" \| "content_sha256"`), `expected_sha256`, `actual_sha256` |
| `source_hash_mismatch` | `file_label`, `phase` (`"before_read" \| "after_read"`), `read_number`, `expected_sha256`, `actual_sha256` |
| `missing_required_field` | `artifact`, `json_pointer` |
| `non_finite_computation` | `col_index`, `check_type`, `field` |

---

## 7. Nullability, Determinism & Canonical Ordering Rules

### 7.1 Nullability Matrix

Statistically undefined or inapplicable values must **always** be converted to JSON `null` before serialization and RFC 8785 canonicalization (never `0`, `0.0`, `""`, `NaN`, or language-level `undefined`).

| Artifact & Field | Nullable? | Condition for `null` |
| --- | --- | --- |
| `profile: dataset_summary.header_anomalies` | Yes | `config.has_header == false` **or** 0-byte file |
| `profile: exact_duplicates.extra_duplicate_rows_pct` | Yes | `denominator_rows == 0` |
| `profile: columns[].raw_name` | Yes | `config.has_header == false` |
| `profile: columns[].missingness.total_missing_pct` | Yes | `denominator_rows == 0` |
| `profile: columns[].cardinality.unique_ratio_non_missing` | Yes | `non_missing_count == 0` |
| `profile: columns[].cardinality.is_constant` | Yes | `non_missing_count == 0` |
| `profile: columns[].numeric_stats` | Yes | Zero finite numeric values exist (`numeric_parse_success_count - non_finite_count == 0`) |
| `profile: numeric_stats.std` | Yes | `numeric_stats.count < 2` (`ddof=1` undefined) |
| `profile: numeric_stats.skewness` | Yes | `numeric_stats.count < 3` **or** `std == 0.0` only *(unexpected non-finite calculation results abort with `error.json`, `error_code: "non_finite_computation"`, never `null`)* |
| `profile: columns[].categorical_stats` | Yes | `non_missing_count == 0` |
| `profile: categorical_stats.mean_string_length` | No (when object non-null) | Always defined when `non_missing_count >= 1` |
| `profile: all integer counts` | No | Always integer `>= 0` |
| `profile & evidence: payload.status` | No | `"completed"` iff `len(warnings) == 0`; `"completed_with_warnings"` iff `len(warnings) >= 1` |
| `evidence: profile_ref.profile_file_hash_verified` | Yes | `null` when no external `expected_profile_file_sha256` was supplied (digest recorded only); `true` when matched against caller-supplied `expected_profile_file_sha256` (mismatch aborts to `error.json`) |
| `evidence: profile_ref.source_sha256_verified_before_and_after` | Yes | `source_read_count == 0` (profile-only mode or zero reads needed); otherwise always `true` |
| `evidence: checks[].col_index`, `findings[].col_index` | Yes | `scope == "dataset"` |
| `evidence: checks[].reason` | Yes | `status == "evaluated"` (required string when `skipped` or `not_applicable`) |
| `evidence: checks[].metrics.*` | Yes | Check is not `evaluated` (e.g., `lower_bound`, `upper_bound`, `count`, `pct_of_valid`, `both_count`, `collision_group_count`) |

### 7.2 Determinism & Canonical Ordering

- **Volatile fields (excluded from `content_sha256`):** `run_metadata.run_id`, `run_metadata.generated_at_utc`.
- **Deterministic IDs (never random UUIDs):** `check_id` (`dataset:<name>` or `col:<idx>:<check_type>`) and `finding_id` (`dataset:<code>` or `col:<idx>:<code>`).
- **No timestamps, PIDs, memory addresses, or absolute paths** anywhere in `payload`.
- **Universal string sort order:** **All** string comparisons and map-key sorts inside `payload` use **ascending UTF-16 code-unit order**, matching RFC 8785 §3.2.3.
- **Array & map ordering inside `payload`:**
  - `columns`: ascending `col_index`.
  - `header_anomalies.duplicate_header_groups`: ascending UTF-16 `raw_name`; inner `indices` ascending.
  - `implicit_token_breakdown` keys: lowercased, ascending UTF-16 code-unit order.
  - `implicit_missing_tokens`, `boolean_tokens`: lowercased, deduplicated, ascending UTF-16 code-unit order.
  - `top_values.items`: `(-count, raw_value)` with `raw_value` ascending UTF-16 code-unit order.
  - `sample_extra_row_indices.items`, `sample_numeric_parse_failures.items`, numeric outlier `examples.items`: ascending `row_index`.
  - Categorical collision `examples.items`: `(-total_count, normalized_key)` ascending UTF-16; inner `variants`: `(-count, raw_value)` ascending UTF-16.
  - `checks`: dataset scope (`col_index == null`) first, then ascending `col_index`, then ascending UTF-16 `check_type`, then ascending UTF-16 `check_id`.
  - `findings`: dataset scope first, then ascending `col_index`, then ascending UTF-16 `code`, then ascending UTF-16 `finding_id`.
  - `evidence_refs`: deduplicated, ascending UTF-16 code-unit order (e.g., `checks/11` precedes `checks/8` because `'1'` < `'8'`).
  - `warnings`: `(code, scope, col_index nulls-first, message)` ascending UTF-16.
  - `caveats`: deduplicated, ascending UTF-16 code-unit order.

*(Note: because `file_label` is inside `payload`, two runs of the same file yield identical `content_sha256`. Two differently named copies of identical bytes differ only in `file_label`—compare by diffing canonical `payload` after noting the alias difference.)*

### 7.3 Run Comparison Procedure

1. Verify matching schema version, software version (`profiler_version` / `detector_version`), and `config_hash`.
2. Ignore `run_metadata.run_id` and `run_metadata.generated_at_utc`.
3. Compare `run_metadata.content_sha256` (match implies identical RFC 8785 canonical payloads).
4. If unequal, diff canonicalized `payload` recursively by JSON Pointer path.

---

## 8. Evidence Reference System (RFC 6901 JSON Pointer)

### 8.1 Syntax

Every pointer uses `<artifact>#<json-pointer>` strictly per **RFC 6901**:
- `profile#/payload/...` targets a value in `profile.json`.
- `evidence#/payload/...` targets a value in `evidence.json`.
- Special characters inside keys are escaped per RFC 6901 (`~` → `~0`, `/` → `~1`).
- No dot/bracket syntax, no wildcards, no relative pointers.

### 8.2 Acyclic Reference Direction Rules (DAG)

| Source Location | Allowed Targets | Forbidden Targets |
| --- | --- | --- |
| Anywhere in `profile.json` | *(none)* | All `evidence#` references |
| Primary `checks[]` (`iqr_outliers`, `zscore_outliers`, `categorical_inconsistencies`, `structural_notice`) | `profile#/payload/...` **only** | All `evidence#` references |
| Composite `checks[]` (`outlier_overlap`) | `evidence#/payload/checks/<idx>` pointing **only** to `iqr_outliers` and `zscore_outliers` of the same `col_index` (optional `profile#/payload/...`) | Self-references, `findings`, other composite checks |
| `findings[].check_ref` | Exactly **one** `evidence#/payload/checks/<idx>` | `profile#`, `findings` |
| `findings[].evidence_refs` | Non-empty list of `profile#/payload/...` | All `evidence#` references (findings ground directly in facts) |

### 8.3 Resolution Validity

- Every pointer must resolve to an existing key/index in its target artifact.
- Resolving to JSON `null` **is valid** when the check intentionally cites an undefined or absent statistic (e.g., `profile#/payload/columns/1/numeric_stats` resolving to `null` for `column_not_numeric`).
- Dangling pointers, cycles, or empty `evidence_refs` are contract violations.

---

## 9. Testing Requirements & Edge-Case Matrix

### 9.1 Dataset Profiler v0.1 Tests
- **Immutability & guards:** SHA-256 unchanged after profiling (including on error); read-only file succeeds; output-equals-input fails with `overwrite_forbidden`; no partial `profile.json` written on fatal error.
- **CSV parsing & strict mode:** 0-byte file (`rows: 0`, `columns: 0`, `header_anomalies: null`, `empty_file` warning, `status: "completed_with_warnings"`), header-only (`rows = 0`), single row, single column, UTF-8 with BOM (`has_bom: true`), non-UTF-8 (`encoding_error`), `strict_parse: false` rejected (`unsupported_config`), ragged/malformed rows fail (`malformed_csv`), embedded commas/quotes/multiline quoted fields, blank/padded/duplicate headers (`header_anomalies`), `has_header: false` (`raw_name: null`, synthetic `col_0`, `col_1`, `header_anomalies: null`), `raw_dtype: "string"`, >53-bit integer IDs preserved without float rounding.
- **Missingness & non-finite:** `""` (`explicit_null_count`), all 5 default tokens (`na`, `n/a`, `null`, `none`, `nan`) with varied case/whitespace (`" NA "` counted as implicit token, not whitespace-only; `"NaN"` missing under default config, and counted as `numeric_parse_failure_count` only if `"nan"` is explicitly removed from `implicit_missing_tokens`), whitespace-only (`"   "`, `"\t"`, `"\u00a0"`, `"\u3000"`), non-matching strings (`"banana"`, `"none_yet"`), numeric sentinel `-999` untouched; explicit infinity tokens (`inf`, `+inf`, `-inf`, `infinity`, `+infinity`, `-infinity`, case-insensitive trimmed) **and** overflowing numeric strings (e.g., `"1e500"`) both count in `non_finite_count` and `numeric_parse_success_count` with zero double-counting, excluded from `numeric_stats`.
- **Exact duplicates:** 0 duplicates; row repeated 2× and 3× verifying all 3 counters and `sample_extra_row_indices`; `""` vs `"NA"` vs `"null"` vs `"na"` vs `" NA "` not collapsed; `"1"` vs `"1.0"` not collapsed; record-ending `\r\n` vs `\n` treated as duplicates; embedded quoted `\n` vs `\r\n` vs space **not** collapsed; cap & `truncated` flag.
- **Type indicators:** Verify all three invariants (`numeric_parse_success_count + numeric_parse_failure_count == non_missing_count`, `finite_numeric_count == numeric_parse_success_count - non_finite_count`, and `numeric_stats.count == finite_numeric_count` whenever `numeric_stats != null`) on pure finite, mixed numeric + text, explicit infinity + finite, overflow + finite (`[10, 1e500]`), and all-non-finite (`["inf", "1e500"]`) fixtures; trimmed whitespace-padded `" 10 "` counts as numeric parse success AND `leading_or_trailing_ws_count`; mixed column populates `numeric_stats` over finite values while logging parse failures and `mixed_numeric_parse_failures` warning (`status: "completed_with_warnings"`); leading-zero regex (`"00412"`, `"-007"`, `"+007"`, `"00"`, `"00.5"` matched; `"0"`, `"-0"`, `"0.5"` excluded); narrow boolean tokens (`"true"`/`"false"` vs `"yes"`/`"no"`/`"0"`/`"1"`).
- **Numerical stats & nullability:** Hand-verified fixtures (`min`, `max`, `mean`, `median`, `std` `ddof=1`, linear `q1`/`q3`/`iqr`, Fisher–Pearson `G1` skewness on asymmetric and symmetric arrays, zeros, negatives); empty (`rows = 0`), all-null, all-non-finite (`numeric_stats: null`), `n = 1` (`std: null`, `skewness: null`), `n = 2` (`std` defined, `skewness: null`), constant (`std: 0.0`, `iqr: 0.0`, `skewness: null`). Verify that statistically undefined `std` and `skewness` produce `null`, whereas unexpected `NaN`, `Infinity`, and `-Infinity` computation results emit `error.json` (`non_finite_computation`) with no `profile.json` and are never silently converted to `null`.
- **Categorical stats:** Populated whenever `non_missing_count >= 1` (including numeric columns); `null` only when `non_missing_count == 0`; exact `mean_string_length` (untrimmed code points); `WS_CHARS` leading/trailing, repeated internal, and non-ASCII-space control whitespace counts; `unique_after_trim` and `unique_after_trim_and_casefold`; `top_values` UTF-16 tie-breaking and `truncated` flag.
- **Determinism & privacy:** Repeated runs match `content_sha256`; no absolute paths in `profile.json` or `error.json`; strict RFC 8259 check forbids `NaN`/`Infinity`.

### 9.2 Detection Engine v0.1 Tests
- **Integrity & version guards:** Rejects bad `profile_schema_version`; rejects tampered `profile.payload` via internal `content_sha256` mismatch (`profile_hash_mismatch`, `details.check: "content_sha256"`); when `expected_profile_file_sha256` is supplied, matching sets `profile_file_hash_verified: true` and mismatch aborts with `profile_hash_mismatch` (`details.check: "expected_file_sha256"`); when omitted, records `profile_file_sha256` with `profile_file_hash_verified: null`; rejects CSV mutation **before** read 1, **after** read 1, and before/after any subsequent read (`source_hash_mismatch` → `error.json`, no `evidence.json`); verifies `source_read_count: 1` for standard single-pass runs; verifies `source_read_count: 0` and `source_sha256_verified_before_and_after: null` both in profile-only mode **and** when all checks skip/fast-path without needing a CSV read.
- **IQR & Z-score accuracy:** Clean data (0 outliers), injected outliers caught accurately, exact boundary values (`== fence` / `|z| == threshold`) **not** flagged, `lower_bound`/`upper_bound` computed for both IQR and Z-score, skewed data where IQR & Z-score disagree verifying separate counts + overlap + skewness caveat.
- **Precedence branches:** Empty, all-null, all-non-finite (`all_values_non_finite`), boolean-like (`column_is_boolean_like`), pure non-numeric, single-value (`iqr_is_zero` & `required_statistic_undefined` beating `insufficient_samples`), constant (`iqr_is_zero` & `std_is_zero`), raw-different constant (`["1", "1.0"]`), insufficient-sample with non-zero spread (`skipped`), mixed gate (`iqr` evaluated & `zscore` skipped → `outlier_overlap` skipped), mixed-numeric column failing `min_numeric_parse_ratio` (parameterized over test config values).
- **Categorical inconsistencies:** Case collisions (`"Yes"`, `"yes"`, `"YES"`), whitespace collisions (leading/trailing, multiple-internal, control/NBSP/`\u3000`), combined `case_and_whitespace_collision`, `whitespace_variant_count` accuracy, whitespace-only excluded from collision groups, zero-variant fast path (`evaluated`, 0 findings, no CSV read needed), eligibility gate skipping (incl. `categorical_max_mean_length` from `profile.json`), pure-numeric & boolean exclusion (`exclude_boolean_from_categorical`), cap & `truncated` flag.
- **Emission triggers & determinism:** Verify `findings[]` matches the §6.6 trigger table (incl. `outlier_overlap` never emitting a finding); verify `col:<i>:mixed_numeric_parse_failures` check and finding are emitted **only** when `rows > 0`, `numeric_stats != null`, and `numeric_parse_failure_count > 0`, and omitted for both pure-numeric (`numeric_parse_failure_count == 0`) and completely non-numeric (`numeric_stats == null`, even when `numeric_parse_failure_count > 0`) columns while Profiler parse-failure counts remain unchanged; `payload.status` matches `len(warnings) == 0`; identical inputs yield identical `content_sha256`; no absolute paths; strict RFC 8259.

### 9.3 Contract & Hashing Tests
- Validate `profile.json`, `evidence.json`, and `error.json` using **`jsonschema` (Draft 2020-12 / `Draft202012Validator`)** against formal schema rules (types, required keys, enums, nullability), explicitly confirming that the literal string `"TBD"` is rejected wherever a concrete `integer` or `number` configuration value is required.
- Verify RFC 8785 (JCS) serializer against official RFC 8785 test vectors (UTF-16 key sorting, number formatting, `-0` → `0`, string escaping), and confirm distinct handling before canonicalization:
  - statistically undefined values are mapped to JSON `null` before JCS;
  - unexpected `NaN`, `Infinity`, and `-Infinity` computation results abort with `error.json` (`non_finite_computation`) and are never silently converted to `null`;
  - language-level `undefined` and unsupported non-JSON values are rejected prior to canonicalization.
- Verify pretty-printing `profile.json` changes `profile_file_sha256` while preserving `content_sha256`, and causes `profile_hash_mismatch` when a caller supplies the prior `expected_profile_file_sha256`.
- Verify every RFC 6901 pointer resolves (including valid `null` targets), zero cycles, zero `evidence#` inside `profile.json`, primary checks, or `findings[].evidence_refs`.

---

## 10. v0.1 Technical Decisions & Remaining Benchmarking Register

Seven of the eight items below are now resolved with v0.1 baseline decisions. All statistical thresholds are **configurable starting heuristics** (not universal statistical laws) and **require empirical sensitivity testing**. Only `max_file_size_bytes` remains **`TBD`** pending local memory and runtime benchmarking.

| # | Item | v0.1 Decision / Status | Rationale & Caveats |
| --- | --- | --- | --- |
| 1 | `min_samples_iqr` and `min_samples_zscore` | **`20` / `30`** (starting heuristics; sensitivity testing required) | Avoids extreme small-sample quartile volatility and Z-score masking. Respects **Shiffler (1988)** (`max \|Z\| = (n - 1) / sqrt(n)`): at `n <= 10`, `\|Z\| > 3.0` is mathematically impossible for `ddof=1`. Not yet empirically validated on Axiomind benchmarks. |
| 2 | `skewness_warning_threshold` | **`1.0`** (starting heuristic; sensitivity testing required) | Aligns with **Bulmer (1979)** substantial/high-skewness guideline on adjusted Fisher–Pearson `G1`. Flags strongly asymmetric columns without flooding mild skewness (`0.5`). Not yet empirically validated on Axiomind benchmarks. |
| 3 | `min_numeric_parse_ratio` | **`0.80`** (starting heuristic; sensitivity testing required) | Allows numeric columns with up to 20% corrupted entries to still receive outlier checks (paired with `mixed_numeric_parse_failures`), while blocking mostly-text columns. Engineering heuristic, not a universal statistical law. |
| 4 | `categorical_max_unique_count` & `categorical_max_unique_ratio` | **`50` / `0.50`** (starting heuristics; **AND** semantics; sensitivity testing required) | `50` matches `ydata-profiling`'s default `vars.cat.cardinality_threshold`; `0.50` rejects ID-like columns (`≈ 1.0`). Because **AND** semantics are preserved, small datasets with high unique-value ratios (e.g., `3 / 4 = 0.75`) may be skipped unless overridden. |
| 5 | `categorical_max_mean_length` | **`50`** (starting heuristic; **AND** semantics; sensitivity testing required) | Admits multi-word category labels while filtering prose/free-text columns using `profile.json`'s `mean_string_length`. Engineering heuristic; validate empirically in later experiments. |
| 6 | `max_file_size_bytes` & CSV reader library | Reader: **Python stdlib `csv`** (`encoding`, `newline=""`, `strict=True`, plus **independent row-width validation**); `max_file_size_bytes`: **`TBD`** (benchmarking) | Zero extra dependencies, exact raw decoded strings, and beginner-friendly transparency. `csv.reader(strict=True)` alone does **not** guarantee complete RFC 4180 validation, hence independent row-width checks. `max_file_size_bytes` remains `TBD` until local RAM (~15 GB) and runtime benchmarking are executed. |
| 7 | RFC 8785 (JCS) implementation / dependency | **`rfc8785`** (Trail of Bits; **not yet installed**) | Pure Python, zero transitive dependencies, UTF-16 code-unit key sorting, and strict `±(2^53 - 1)` domain enforcement. Requires installation approval during environment setup and verification against official RFC 8785 test vectors. |
| 8 | JSON Schema validation tooling | **`jsonschema` (Draft 2020-12 / `Draft202012Validator`)** (**not yet installed**) | Standard-track validator with zero silent coercion and clear `iter_errors()` diagnostics; supports formal `.schema.json` artifacts and explicit rejection of `"TBD"` on typed fields. Requires installation approval during environment setup. |

---

## 11. Appendix: Deferred v0.2+ Backlog & Stage 3 Notes

- **Datetime inference:** Parsing and format-consistency indicators for dates/timestamps (deferred from v0.1).
- **Permissive CSV parsing (`strict_parse: false`):** Recording ragged/malformed rows inside `sample_parse_errors` without aborting.
- **Missing-value-equivalent duplicate counter:** Secondary metric alongside `exact_duplicates` collapsing configured missing tokens.
- **Extended missingness & locale support:** Optional tokens (`"-"`, `"?"`), configurable sentinel *warnings* (never auto-nulling), locale decimals (`1.234,56`), and Unicode normalization.
- **Optional boolean presets:** Expanded token sets (`yes`/`no`, `t`/`f`, `0`/`1`) strictly opt-in.
- **Detection data-access revisit:** Re-evaluate CSV re-read vs. Profiler-embedded bounded value histograms after local RAM/I/O benchmarking.
- **Stage 3 token-budget compaction:** Design compact evidence serialization for the custom GPT's context window while preserving `evidence_refs`, caveats, and abstention-relevant signals.
