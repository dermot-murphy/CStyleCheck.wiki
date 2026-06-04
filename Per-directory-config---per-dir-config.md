## Per-directory config (`--per-dir-config`)

Enable hierarchical configuration where subdirectories can override the root
`rules.yml` settings.

```bash
python src/cstylecheck.py --config src/rules.yml --per-dir-config \
    --include "source/**"
```

### How it works

When `--per-dir-config` is active, CStyleCheck walks upward from each source file's
directory looking for a `.cstylecheck.yml` file.  Any found config is deep-merged on
top of the root config; the nearest (deepest) config wins for conflicting keys.

The upward search stops when:

- the root of the file system is reached, or
- a `.cstylecheck.yml` containing `root: true` is found.

Results are cached per directory, so repeated lookups for files in the same directory
are free.

### Example layout

```
project/
  .cstylecheck.yml          # root config  (root: true)
  source/
    drivers/
      .cstylecheck.yml      # overrides for the drivers subtree
      uart/
        uart_driver.c       # picks up drivers/.cstylecheck.yml overrides
    app/
      main.c                # uses root config only
```

---

---

*[[Home]]* | *[[< Config wizard (`--init` / `--preset`)|Config-wizard---init---preset]]* | *[[Baseline suppression >|Baseline-suppression]]*
