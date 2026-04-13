## GitHub Action

CStyleCheck is available as a GitHub Action via `action.yml` at the repository
root.

### Minimal usage

```yaml
# .github/workflows/naming_convention.yml
- uses: dermot-murphy/CStyleCheck@v1
  with:
    config: src/naming_convention.yaml
```

### Full example with Code Scanning

```yaml
jobs:
  namecheck:
    runs-on: ubuntu-latest
    permissions:
      security-events: write   # required for Code Scanning upload
    steps:
      - uses: actions/checkout@v4

      - name: Run CStyleCheck
        id: namecheck
        uses: dermot-murphy/CStyleCheck@v1
        with:
          config: src/naming_convention.yaml
          include: |
            source/**/*.c
            source/**/*.h
          exclude: |
            source/cots/
          aliases:    src/aliases.txt
          exclusions: src/exclusions.yml
          defines:    src/project.defines
          copyright:  src/copyright_header.txt
          fail-on:    error
          sarif-file: results/cnamecheck.sarif

      - name: Upload to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: results/cnamecheck.sarif

      - name: Print violation counts
        if: always()
        run: |
          echo "Errors   : ${{ steps.namecheck.outputs.errors }}"
          echo "Warnings : ${{ steps.namecheck.outputs.warnings }}"
          echo "Total    : ${{ steps.namecheck.outputs.violations }}"
```

### Action inputs

| Input | Description | Default |
|---|---|---|
| `config` | YAML rule config file | `src/naming_convention.yaml` |
| `include` | Newline-separated glob patterns to scan | `source/**/*.c` + `.h` |
| `exclude` | Newline-separated glob patterns to exclude | — |
| `options-file` | Options file path (`--options-file`) | — |
| `defines` | Project defines file (`--defines`) | — |
| `aliases` | Module alias map (`--aliases`) | — |
| `exclusions` | Per-file rule exclusion YAML (`--exclusions`) | — |
| `copyright` | Copyright block comment template (`--copyright`) | — |
| `baseline-file` | Baseline JSON to suppress known violations | — |
| `warnings-as-errors` | Promote warnings to errors | `false` |
| `fail-on` | Minimum severity to fail: `error` \| `warning` \| `info` \| `never` | `error` |
| `sarif-file` | Write SARIF 2.1.0 output to this path | — |
| `args` | Extra verbatim arguments | — |

### Action outputs

| Output | Description |
|---|---|
| `violations` | Total violation count |
| `errors` | Error-level count |
| `warnings` | Warning-level count |
| `info` | Info-level count |
| `sarif-file` | Absolute path to SARIF file (if `sarif-file` input was set) |

---

---

*[[Home]]* | *[[< Docker|Docker]]* | *[[Publishing to the GitHub Marketplace >|Publishing-to-Marketplace]]*
