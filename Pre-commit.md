## pre-commit

CStyleCheck ships a `.pre-commit-hooks.yml` so you can add it to any repo
with two lines in `.pre-commit-config.yml`.

### Installation

```yaml
# .pre-commit-config.yml
repos:
  - repo: https://github.com/dermot-murphy/CStyleCheck
    rev: v1.0.0        # pin to a release tag
    hooks:
      - id: cstylecheck
        args:
          - --config
          - rules.yml    # path to your config inside the repo
```

Run `pre-commit install` once, then on every `git commit` CStyleCheck will
check the staged `.c` and `.h` files automatically.

### Passing extra options

All CStyleCheck CLI flags work via `args`:

```yaml
hooks:
  - id: cstylecheck
    args:
      - --config
      - tools/cstylecheck/rules.yml
      - --aliases
      - tools/cstylecheck/aliases.txt
      - --exclusions
      - tools/cstylecheck/exclusions.yml
      - --defines
      - tools/cstylecheck/defines.txt
      - --copyright
      - tools/cstylecheck/copyright_header.txt
      - --warnings-as-errors
```

### Limitations of the pre-commit integration

| Feature | pre-commit hook | CI / Makefile run |
|---|---|---|
| Per-file naming rules | ✓ staged files only | ✓ all files |
| Cross-file sign compatibility | ✗ (sees only staged files) | ✓ full scan |
| `--summary` table | optional via `args` | ✓ recommended |
| Baseline suppression | ✓ via `args` | ✓ |

For the cross-file sign-compatibility check to be reliable, run CStyleCheck
over the full source tree in your CI pipeline alongside the pre-commit hook.

### pip / pipx install

The package is also directly installable for use outside pre-commit:

```bash
pip install .           # from the repo root
# or
pipx install .          # isolated install, adds cstylecheck to PATH

cstylecheck --config rules.yml source/**/*.c source/**/*.h
```

---

---

*[[Home]]* | *[[< Dictionary files|Dictionary-files]]* | *[[Docker >|Docker]]*
