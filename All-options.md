## All options

| Flag | Purpose |
|---|---|
| `--config FILE` | YAML rule config (default: `rules.yml`) |
| `--options-file FILE` | Read options from file (one per line, `#` = comment) |
| `--copyright FILE` | Copyright block comment template; enables `misc.copyright_header` |
| `--keywords-file FILE` | Replace built-in C keyword list (`src/c_keywords.txt`) |
| `--stdlib-file FILE` | Replace built-in C stdlib name list (`src/c_stdlib_names.txt`) |
| `--spell-dict FILE` | Replace built-in spell-check dictionary (`src/c_spell_dict.txt`) |
| `--defines FILE` | Project keyword/type aliases |
| `--aliases FILE` | Module alias map |
| `--exclusions FILE` | Per-file rule suppression YAML |
| `--banned-names FILE` | Extra banned identifier names |
| `--spell-words FILE` | Extra spell-check exempt words |
| `--include GLOB` | Source glob to scan (repeatable) |
| `--exclude GLOB` | Path/directory to exclude (repeatable) |
| `--definitions GLOB` | Files read only for struct, typedef and `#define` definitions used by `misc.partial_struct_*` (e.g. vendor SDK headers); never checked, `--exclude` does not apply; ignored with a warning when neither rule is enabled (repeatable, #461) |
| `--output-format FORMAT` | Output format: `text` (default), `json`, `sarif`, or `html` |
| `--baseline-file FILE` | Suppress violations present in a saved baseline |
| `--write-baseline FILE` | Write all current violations to FILE as a baseline, exit 0 (missing folders in the path are created) |
| `--github-actions` | Emit `::error`/`::warning` GitHub Actions annotations |
| `--warnings-as-errors` | Promote all warnings and info to errors |
| `--summary` | Print violation summary table (text mode only) |
| `--log FILE` | Write output to file as well as stdout (missing folders in the path are created) |
| `--verbose` | Print the file being scanned — prevents apparent hangs on large filesets |
| `--fix` | Auto-fix safe mechanical violations in-place |
| `--dry-run` | With `--fix`: show a unified diff without writing to disk |
| `--safe-only` | With `--fix`: apply only zero-risk fixes (currently all fixes qualify) |
| `--init` | Launch the interactive config wizard; writes `.cstylecheck.yml` |
| `--preset PRESET` | Write a pre-built config without the wizard (`barr-c`, `minimal`, or `misra`) |
| `--init-output FILE` | Output path for `--init` / `--preset` (default: `.cstylecheck.yml`; missing folders in the path are created) |
| `--overwrite` | Overwrite an existing config file when using `--init` or `--preset` |
| `--per-dir-config` | Walk upward from each source file looking for `.cstylecheck.yml` overrides |
| `--exit-zero` | Always exit 0 (useful for warning-only CI steps) |
| `--version` | Print tool name and version, exit 0 |
| `--help` / `-h` | Print help, exit 0 |

**Exit codes:** `0` clean, `1` errors found, `2` config/invocation error.

---

---

*[[Home]]* | *[[< Running the tests|Running-the-tests]]* | *[[Structured output >|Structured-output]]*
