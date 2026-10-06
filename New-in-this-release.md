## New in this release

### New in v1.2.0 (2026-05-29)

#### Package refactor

The monolithic `cstylecheck.py` (~3 200 lines) has been split into a proper Python package
(`src/cstylecheck/`) with 12 focused sub-modules. The CLI entry point `cstylecheck` and all
existing command-line flags are fully backward-compatible — nothing changes for users.

#### Three new lint rules

- **`misc.comment_ratio`** — enforces a minimum ratio of comment lines to total lines.
  Configure `min_ratio` (default `0.1`) and `severity` in `rules.yml`.
- **`misc.whitespace_ratio`** — enforces a maximum blank-line density gate.
  Configure `max_ratio` (default `0.3`) to reject overly padded files.
- **`misc.declared_not_defined`** — cross-file check: flags functions declared in a `.h`
  that are never defined in any `.c` file passed in the same invocation.

#### Test suite: 965 tests across 33 modules

290 tests added since v1.1.0. New modules cover the 3 new rules, MISRA rule coverage, parameter
prefixes, per-file exclusions, GitHub annotations, case-pattern helpers, and thread-safe globals.

#### Coverage gate: 85% combined (statement + branch)

Subprocess coverage now captures the CLI entry point in CI; `--cov-fail-under=85` enforced.

### New in v1.3.0 (2026-06-05)

- **Inline suppression comments** — `// cstylecheck: disable=rule.id` (same-line),
  `disable-next-line=`, and paired `disable=`/`enable=` block directives.
- **Auto-fix mode** (`--fix`, `--dry-run`, `--safe-only`) — applies safe mechanical fixes
  such as `misc.unsigned_suffix` and `misc.lowercase_l_suffix` in place.
- **Config wizard and presets** (`--init`, `--preset barr-c|minimal|misra`) — interactive
  `.cstylecheck.yml` generation, or a pre-built preset written non-interactively.
- **Per-directory config** (`--per-dir-config`) — deep-merges the nearest `.cstylecheck.yml`
  found walking up from each source file, honouring `root: true`.
- **HTML report output** (`--output-format html`) — self-contained report with summary
  cards and per-file violation tables.

#### Test suite: 1152 tests across 49 modules (see v1.5.0 for current totals)

---

### New in v1.4.0 (2026-06-18)

- **`macro.trailing_semicolon`** — flags `#define` macros whose expansion ends with a
  semicolon, preventing double-semicolon and dangling-else bugs at the call site.
- **`macro.multistatement_wrapper`** — enforces that function-like macros containing
  multiple statements are wrapped in `do { ... } while (0)`.
- **`misc.function_length`** — configurable maximum function body line count, with
  `count_comments: false` to exclude blank and comment-only lines.
- **`misc.function_doc_header`** — requires a Doxygen-style `@brief`/`@param`/`@return`
  block comment before each non-static function definition (disabled by default).
- **`misc.assert_density`** — enforces a minimum number of `assert()` calls per qualifying
  function, with per-function exemption via regex patterns (disabled by default).
- **`misc.null_statement_comment`** — requires a comment whenever a null statement is used.
- **`misc.declaration_spacing`** — enforces a blank line between variable declarations and
  the first executable statement in a function body (disabled by default).
- **`misc.file_length`** — configurable maximum total lines per source file.
- **`misc.reserved_header_name`** — flags source files and `#include "..."` directives that
  shadow a standard C or POSIX library header name.
- **`naming.identifier_length`** — uniform minimum/maximum identifier-length check across
  all identifier categories (disabled by default).
- **`naming.no_single_char_identifiers`** — flags single-character variable names outside a
  configurable exempt list (disabled by default).

11 new rules, bringing the total to **71 rule IDs**. 102 new tests added (1152 total).

Bug fixes: parameter/pointer naming-prefix false positives (#245, #246), a
catastrophic-backtracking regex hang in `misc.null_statement_comment` (#248, #249), and
broken GitHub Wiki links (#251).

---

### New in v1.5.0 (2026-06-26)

- **`misc.non_ascii_source`** — flags source files containing characters outside the basic
  ASCII character set (code points 0x00–0x7F excluding standard whitespace), implementing
  MISRA C:2012/2023 Rule 4.1 (Required). Optional `exempt_string_literals: true` allows
  non-ASCII bytes inside double-quoted string literals.
- **Per-file breakdown in `--summary` output** — the summary footer now includes a
  "Per-file breakdown" table showing the count of files with errors, files with warnings,
  files with info, and clean files. The invariant `errors + warnings + info + clean == files checked` always holds.
- **`constant.case` typedef-alias exemption** — `#define` names ending with the configured
  `typedefs.suffix.suffix` (e.g. `_t`) are now exempt from `constant.case` when
  `typedefs.suffix.enabled: true`. This eliminates the false positive on `typedef`-style
  `#define` aliases such as `#define api_nvm_error_t uint8_t`.

1 new rule + 2 features; **72 rule IDs** total. 25 new tests (1183 total).

Bug fix: function-call misparsed as declaration/definition when return type and name
had no whitespace separator (issue #273); function-call detection now requires separator.

---

### New in v1.6.0 (2026-07-06)

- **`misc.constant_comparison`** — flags `==`/`!=` comparisons where both operands are
  compile-time constants (literals, `true`/`false`/`NULL`, ALL_CAPS identifiers).
  Distinct from `misc.yoda_condition` (which fires when one side is a variable).
- **`variable.pointer_prefix` auto-fix** — `--fix` now renames a non-prefixed pointer
  parameter throughout the function scope (signature, body, Doxygen block) and patches
  the matching `.h` declaration; non-safe (not applied by `--safe-only`).
- **Startup banner** — `CStyleCheck <version> / (C) 2026 Dermot Murphy` printed to
  `stderr` at startup; also written to the log file.
- **Copyright in `--version`** — copyright notice appended after version string.
- **Block-comment inline suppression** — `/* cstylecheck: disable=rule.id */` now
  accepted alongside the existing `//` form.
- **`prerelease_check.sh` / `check_my_project.bat`** — helper scripts for release
  validation and project self-check.

**Bug fixes:** `misc.unsigned_suffix` false positive on literals passed to signed
parameters; function violations reported on wrong line (fn_start correction);
`function.prefix` inline suppression missed function line; function-pointer typedef
raised spurious `variable.parameter.p_prefix`; `misc.yoda_condition` false positives
on array subscripts and constant-only comparisons; non-ASCII characters removed from
all output; OS-native path separators used consistently throughout.

1 new rule + 5 features; **73 rule IDs** total. 56 new tests (1279 total).

---

### New in v1.6.1 (2026-10-06)

Hotfix release. **Bug fix:** the startup banner is no longer written into a
machine-readable `--log` file (#439). In v1.6.0 the banner was written to the `--log`
file for every output format, so a `--output-format json` or `sarif` log file did not
parse and the GitHub Action failed on every run with `could not read results JSON`. The
banner now goes to the `--log` file only for `--output-format text`; for `json`, `sarif`
and `html` the log file holds only the report document. It is still written to `stderr`
for every format.

No new rules; **73 rule IDs** total. 2 new tests (1281 total).

---

### New in v1.1.0 (2026-05-28)

#### CI quality gates

- **mypy static type-checking gate** — `mypy src/cstylecheck.py --ignore-missing-imports --implicit-optional`
  runs on Python 3.11 in CI and fails the build on type errors.
- **ruff lint gate** — `ruff check src/ tests/` runs on Python 3.11 in CI; project-specific
  ignores configured in `pyproject.toml` (`E501`, `E741`, etc.).

#### MISRA C coverage matrix

`Rules-and-Configuration.md` now includes a coverage matrix mapping each of the 50 CStyleCheck
rule IDs to the corresponding MISRA C:2012 and MISRA C:2023 rules they implement or support.

#### Bug fixes (v1.1.0)

- **`--spell-words` with disabled spell check** now emits a warning instead of silently ignoring the flag.
- **Digit segments in `lower_snake` names** now accepted — `buf16`, `i2c_bus`, `spi1_tx` are all valid.
- **Single-quoted char literals** (e.g. `'\n'`, `'a'`) correctly stripped from analysis input.
- **CRLF line endings** normalised once at construction; no false positives on Windows-formatted files.
- **`lower`/`upper` case patterns** corrected — underscores are now rejected where the rule requires
  purely lower-case or upper-case letters.
- **Global mutation of `C_KEYWORDS`/`C_STDLIB_NAMES`** eliminated; checker is safe to import and
  call multiple times in the same process.
- **GitHub Actions annotations** now use the correct severity title (Error/Warning/Info).
- **Bidirectional alias map** — either column order in `aliases.txt` is accepted.
- **`datetime.utcnow()`** replaced with `datetime.now(timezone.utc)` (Python 3.12 compatibility).
- **CI supply-chain hardening** — `tj-actions/changed-files` and `moby/buildkit` pinned to full SHA/version.

---

### New in v1.0.0

#### `misc.copyright_header` — enforced copyright block comment

Every C source file must begin with the exact copyright block comment template
supplied on the command line via `--copyright FILE`, followed by exactly one
blank line.  The match is character-perfect except that the year (or year range)
on the `(C) Copyright` line may differ — any four-digit year or `YYYY-YYYY`
range is accepted.

```txt
# src/copyright_header.txt
/*
 * MyProject Firmware
 * (C) Copyright 2024 My Company Ltd.  All rights reserved.
 *
 * SPDX-License-Identifier: Proprietary
 */
```

```bash
python src/cstylecheck.py --copyright src/copyright_header.txt source/**/*.c
```

A file with a different year (`(C) Copyright 2021`) passes; a file with the
wrong company name or a missing SPDX line fails.

Configure in `rules.yml` under `misc.copyright_header`:

```yaml
misc:
  copyright_header:
    enabled: true      # auto-active when --copyright is supplied
    severity: error
```

Rule ID: `misc.copyright_header` · Default severity: `error`

---

#### `misc.eof_comment` — mandatory EOF comment

The last non-blank line of every file must be the configured EOF marker with
the file's own base name substituted for `{filename}`, followed by exactly one
blank line.

```c
/* EOF: uart_driver.c */
                         ← one blank line here
```

Configure in `rules.yml` under `misc.eof_comment`:

```yaml
misc:
  eof_comment:
    enabled: true
    severity: warning
    template: "/* EOF: {filename} */"
    filename_case: lower    # lower | upper | preserve
```

The `filename_case` option controls how the base name is rendered:

| Value | Example for `Uart_Driver.C` |
|---|---|
| `lower` (default) | `/* EOF: uart_driver.c */` |
| `upper` | `/* EOF: UART_DRIVER.C */` |
| `preserve` | `/* EOF: Uart_Driver.C */` |

Rule ID: `misc.eof_comment` · Default severity: `warning`

---

### Bug fixes

- **Spell-checker possessive stripping** — `rstrip("'s")` was incorrectly
  stripping any trailing `s` character from comment words (e.g. `"status"` →
  `"statu"`, `"process"` → `"proce"`). Fixed with `re.sub(r"'s$", "", ...)`.

- **`plain_char_is_signed: false` now works** — previously this option made
  `char` parameters `UNKNOWN` (skipped) instead of `unsigned`, so no violation
  was ever raised. Fixed by temporarily moving `char` into `_UNSIGNED_TYPES`
  for the duration of the check, then restoring it via `try/finally`.

- **`_SIGNED_TYPES` permanent mutation** — calling the sign checker with
  `plain_char_is_signed: false` permanently removed `char` from the module-level
  type set, causing different results on the second call. Fixed with `try/finally`.

- **`RE_TYPEDEF_SIMPLE` multi-token base types** — `typedef unsigned int UINT_T`
  was not caught because the regex only matched single-word base types. Fixed by
  requiring each base-type word to have trailing whitespace, making the typedef
  name (the last word, before `;`) unambiguous even after regex backtracking.

### Previously added rules

- **`function.min_length`** — enforced by `functions.min_length` in YAML.

- **`function.static_prefix`** — static functions can now be required to carry
  a configured prefix (default `prv_`). Enable via `functions.static_prefix.enabled: true`.

- **`constant.min_length`** / **`macro.min_length`** — enforced by
  `constants.min_length` / `macros.min_length` in YAML.

### Output & workflow

- **JSON output** (`--output-format json`) — structured violations for downstream
  scripts and dashboards.

- **SARIF output** (`--output-format sarif`) — SARIF 2.1.0 for GitHub Code
  Scanning inline PR annotations.

- **Baseline suppression** (`--write-baseline` / `--baseline-file`) — record
  existing violations so CI only fails on newly introduced ones.

- **Source cache** — each file is now read once (previously read twice: once
  for the main checker loop and again for the cross-file sign-compatibility
  checker). This halves disk I/O on large repos and is measurable on network
  mounts.

- **`--verbose` progress output** — prints the current file to `stderr` on a
  single overwriting line so large scans do not appear to hang.

- **Struct member abbreviations** — `structs.allowed_abbreviations` permits
  uppercase tokens (e.g. `FIFO`, `CRC`) inside `lower_snake` member names.

- **Independent test configuration** — `tests/rules.yml` is kept
  separate from `src/rules.yml` so production tuning never breaks
  test assertions.

---

---

*[[Home]]* | *[[< Baseline suppression|Baseline-suppression]]* | *[[Rule IDs (73 total) >|Rule-IDs]]*
