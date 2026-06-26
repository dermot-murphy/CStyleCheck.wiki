## Recommendations for source code

These recommendations help you write C source that produces accurate, low-noise
results from CStyleCheck.

### Prefer `typedef` over `#define` for type aliases

The idiomatic way to define type aliases in C is with `typedef`:

```c
/* Preferred — typedef is unambiguous; checked against typedef.case and
 * typedef.suffix; the standard C99+ idiom for type aliasing: */
typedef uint8_t api_nvm_error_t;
```

When `typedefs.suffix.enabled: true` (the default), CStyleCheck automatically
exempts object-like `#define` names ending with the configured suffix (e.g. `_t`)
from the `constant.case` rule, so the following no longer produces a false positive:

```c
/* Also accepted when typedefs.suffix is enabled: */
#define api_nvm_error_t   uint8_t
```

Reserve `#define`-based type aliasing for legacy/pre-C99 or assembler-shared
headers where `typedef` is unavoidable. For custom suffixes configure:

```yaml
# rules.yml
typedefs:
  suffix:
    enabled: true
    suffix: "_t"   # names ending with this suffix are exempt from constant.case
```

See issues [#244](https://github.com/dermot-murphy/CStyleCheck/issues/244) and
[#272](https://github.com/dermot-murphy/CStyleCheck/issues/272) for the original
discussion and the resolution.

---

---

*[[Home]]* | *[[< Inline suppression comments|Inline-suppression-comments]]* | *[[Auto-fix mode >|Auto-fix-mode]]*
