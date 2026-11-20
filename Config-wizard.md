## Config wizard

Generate a starter `.cstylecheck.yml` without writing YAML by hand.

### Interactive wizard

```bash
python src/cstylecheck.py --init
```

The wizard asks a short series of questions (project name, preferred naming style,
which rule categories to enable) and writes `.cstylecheck.yml` in the current
directory.

The last two questions enable the standard-specific opt-in rules (#420); both
default to **No** (Enter, or end of input, keeps the default):

```text
Enable MISRA C:2012 rules (goto 15.1, assignment in condition 13.4, void pointer 11.5, recursion 17.2, empty else 15.7)? [y/N]:
Enable Barr-C rules (one statement per line §3.2, sizeof on objects §5.7, empty else §8.3)? [y/N]:
```

The generated file always lists these rules, with `enabled: true` only for the
standard(s) answered yes, so they can be toggled later.

The naming-style question shows `lower_snake / camelCase / PascalCase`; the config
stores the canonical name (`lower_snake`, `camel` or `pascal`).  Hand-written configs
may use aliases such as `PascalCase` or `UPPER_SNAKE`; an unknown case name is a config
error (exit code `2`).  See [Case-style values](Rules-and-Configuration.md#case-style-values)
(#422).

### Pre-built presets

Skip the wizard entirely with `--preset`:

```bash
python src/cstylecheck.py --preset barr-c     # Barr-C:2018 recommended defaults
python src/cstylecheck.py --preset minimal    # minimal rule set for adoption
python src/cstylecheck.py --preset misra      # MISRA-oriented rule set
```

The standard-specific presets also enable the matching opt-in rules (#420), at
their shipped default severities:

| Preset | Opt-in rules enabled |
|---|---|
| `misra` | `misc.goto_usage` (15.1), `misc.assignment_in_condition` (13.4), `misc.void_pointer` (11.5), `misc.recursive_function` (17.2), `misc.empty_else` (related to 15.7), `misc.partial_struct_assignment` (related to 9.1), `misc.partial_struct_initialiser` (related to 9.3) |
| `barr-c` | `misc.multiple_statements_per_line` (§3.2), `misc.sizeof_type` (§5.7), `misc.empty_else` (§8.3), `misc.partial_struct_assignment` (§7.2) |
| `minimal` | none |

`misc.boolean_comparison` is a style rule and is in no preset.

### Options

| Flag | Description |
|---|---|
| `--init-output FILE` | Write the config to `FILE` instead of `.cstylecheck.yml` (missing folders in the path are created) |
| `--overwrite` | Overwrite an existing config file; without this flag the command aborts if the file already exists |

---

---

*[[Home]]* | *[[< Auto-fix mode|Auto-fix-mode]]* | *[[Per-directory config >|Per-directory-config]]*
