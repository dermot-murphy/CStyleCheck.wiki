## pre-commit

CNameCheck ships a `.pre-commit-hooks.yaml` so you can add it to any repo
with two lines in `.pre-commit-config.yaml`.

### Installation

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/dermot-murphy/CNameCheck
    rev: v1.0.0        # pin to a release tag
    hooks:
      - id: cnamecheck
        args:
          - --config
          - naming_convention.yaml    # path to your config inside the repo
```

Run `pre-commit install` once, then on every `git commit` CNameCheck will
check the staged `.c` and `.h` files automatically.

### Passing extra options

All CNameCheck CLI flags work via `args`:

```yaml
hooks:
  - id: cnamecheck
    args:
      - --config
      - tools/namecheck/naming_convention.yaml
      - --aliases
      - tools/namecheck/aliases.txt
      - --exclusions
      - tools/namecheck/exclusions.yml
      - --defines
      - tools/namecheck/project.defines
      - --copyright
      - tools/namecheck/copyright_header.txt
      - --warnings-as-errors
```

### Limitations of the pre-commit integration

| Feature | pre-commit hook | CI / Makefile run |
|---|---|---|
| Per-file naming rules | ✓ staged files only | ✓ all files |
| Cross-file sign compatibility | ✗ (sees only staged files) | ✓ full scan |
| `--summary` table | optional via `args` | ✓ recommended |
| Baseline suppression | ✓ via `args` | ✓ |

For the cross-file sign-compatibility check to be reliable, run CNameCheck
over the full source tree in your CI pipeline alongside the pre-commit hook.

### pip / pipx install

The package is also directly installable for use outside pre-commit:

```bash
pip install .           # from the repo root
# or
pipx install .          # isolated install, adds cnamecheck to PATH

cnamecheck --config naming_convention.yaml source/**/*.c source/**/*.h
```

---

---

*[[Home]]* | *[[< Dictionary files|Dictionary-files]]* | *[[Docker >|Docker]]*
