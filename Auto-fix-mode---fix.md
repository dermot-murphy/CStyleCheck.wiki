## Auto-fix mode (`--fix`)

CStyleCheck can apply safe, mechanical fixes in-place.  All currently fixable
violations are zero-risk character substitutions.

```bash
# Apply fixes in-place
python src/cstylecheck.py --fix --include "source/**"

# Preview the diff without writing
python src/cstylecheck.py --fix --dry-run --include "source/**"

# Restrict to zero-risk fixes only (currently equivalent to --fix alone)
python src/cstylecheck.py --fix --safe-only --include "source/**"
```

### Currently fixable rules

| Rule | What is fixed | Example |
|---|---|---|
| `misc.unsigned_suffix` | Lowercase `u` suffix → uppercase `U` | `42u` → `42U` |
| `misc.lowercase_l_suffix` | Lowercase `l` suffix → uppercase `L` | `100l` → `100L` |

`--dry-run` shows a unified diff and exits 0 without modifying any file.
`--safe-only` limits fixes to those assessed as zero-risk; at present all fixes
qualify, so the flag is a forward-compatibility guard.

---

---

*[[Home]]* | *[[< Inline suppression comments|Inline-suppression-comments]]* | *[[Config wizard (`--init` / `--preset`) >|Config-wizard---init---preset]]*
