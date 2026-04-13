## Dictionary files

| File | Flag | Purpose |
|---|---|---|
| `src/c_keywords.txt` | `--keywords-file` | C/C++ keywords for `reserved_name` |
| `src/c_stdlib_names.txt` | `--stdlib-file` | C stdlib names for `reserved_name` |
| `src/c_spell_dict.txt` | `--spell-dict` | Embedded-domain allowlist for `spell_check` |

Custom files replace the built-in lists entirely. To extend rather than replace,
concatenate: `cat src/c_keywords.txt extra.txt > combined.txt`

---

---

*[[Home]]* | *[[< Rule IDs (50 total)|Rule-IDs-50-total]]* | *[[pre-commit >|Pre-commit]]*
