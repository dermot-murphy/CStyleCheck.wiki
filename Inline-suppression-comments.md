## Inline suppression comments

Violations can be suppressed on a per-line or per-block basis using structured inline
comments.  The comments are case-insensitive and are processed by
`preprocessor.parse_inline_suppressions`.

### Suppress the current line

```c
uint32_t g_counter = 42;  // cstylecheck: disable=variable.global.g_prefix
```

### Suppress the next line only

```c
// cstylecheck: disable-next-line=misc.magic_number
uint8_t mask = 0xA5;
```

### Suppress a block

```c
// cstylecheck: disable=misc.unsigned_suffix
uint32_t raw_a = 1;
uint32_t raw_b = 2;
// cstylecheck: enable=misc.unsigned_suffix
```

### Suppress multiple rules at once

Comma-separate rule IDs in any of the forms above:

```c
uint32_t val = 100;  // cstylecheck: disable=misc.unsigned_suffix,misc.magic_number
```

### Notes

- The `disable=` directive on the same line suppresses that line only.
- `disable-next-line=` suppresses the immediately following non-blank line.
- A `disable=` without a matching `enable=` suppresses the rule for the rest of the
  file.
- Block suppressions nest correctly; the nearest enclosing `enable=` re-activates
  the rule.
- Inline suppressions are applied before any other rule checks; they do not interact
  with `--exclusions` YAML per-file suppressions.

---

---

*[[Home]]* | *[[< Structured output|Structured-output]]* | *[[Recommendations for source code >|Recommendations-for-source-code]]*
