## Baseline suppression

Adopt the linter on a legacy codebase without drowning in day-one noise:

```bash
# Step 1 — run once on the existing codebase and record all violations.
python src/cstylecheck.py --write-baseline .cstylecheck-baseline.json \
    --include "source/**"

# Step 2 — commit the baseline.  CI now only fails on NEW violations.
python src/cstylecheck.py --baseline-file .cstylecheck-baseline.json \
    --include "source/**"
```

The baseline file is plain JSON — diff it in code review to see exactly which
legacy issues have been fixed.  When a team is ready to enforce a previously
suppressed rule, delete its entries from the baseline and commit.

---

---

*[[Home]]* | *[[< Per-directory config (`--per-dir-config`)|Per-directory-config---per-dir-config]]* | *[[New in this release >|New-in-this-release]]*
