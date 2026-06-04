## Config wizard (`--init` / `--preset`)

Generate a starter `.cstylecheck.yml` without writing YAML by hand.

### Interactive wizard

```bash
python src/cstylecheck.py --init
```

The wizard asks a short series of questions (project name, preferred naming style,
which rule categories to enable) and writes `.cstylecheck.yml` in the current
directory.

### Pre-built presets

Skip the wizard entirely with `--preset`:

```bash
python src/cstylecheck.py --preset barr-c     # Barr-C:2018 recommended defaults
python src/cstylecheck.py --preset minimal    # minimal rule set for adoption
python src/cstylecheck.py --preset misra      # MISRA-oriented rule set
```

### Options

| Flag | Description |
|---|---|
| `--init-output FILE` | Write the config to `FILE` instead of `.cstylecheck.yml` |
| `--overwrite` | Overwrite an existing config file; without this flag the command aborts if the file already exists |

---

---

*[[Home]]* | *[[< Auto-fix mode (`--fix`)|Auto-fix-mode---fix]]* | *[[Per-directory config (`--per-dir-config`) >|Per-directory-config---per-dir-config]]*
