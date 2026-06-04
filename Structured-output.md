## Structured output

### JSON (`--output-format json`)

Machine-readable output for dashboards, downstream scripts, and CI pipelines that
need to parse violations without grepping plain text:

```bash
python src/cstylecheck.py --output-format json --include "source/**" \
    | python -c "import sys,json; d=json.load(sys.stdin); print(d['summary'])"
```

The JSON schema:

```json
{
  "summary": {
    "files_checked": 12,
    "errors": 3,
    "warnings": 7,
    "info": 0,
    "total": 10
  },
  "violations": [
    {
      "file": "src/uart.c",
      "line": 42,
      "col": 1,
      "severity": "error",
      "rule": "function.prefix",
      "message": "'Uart_Init' must be prefixed with 'uart_' (module prefix)"
    }
  ]
}
```

### SARIF (`--output-format sarif`)

[SARIF 2.1.0](https://sarifweb.azurewebsites.net/) output for **GitHub Code
Scanning** — upload the file as an artifact and GitHub displays inline PR
annotations without a custom action parsing step:

```yaml
# .github/workflows/cstylecheck.yml
- name: Run CStyleCheck
  run: |
    python src/cstylecheck.py \
      --output-format sarif \
      --include "source/**/*.c" \
      --log results.sarif

- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif
```

### HTML (`--output-format html`)

Self-contained HTML report with inline CSS — no external dependencies.  Suitable for
archiving as a build artefact or opening directly in a browser.

```bash
python src/cstylecheck.py --output-format html --include "source/**" \
    --log report.html
```

The report includes summary cards (errors, warnings, info, total, files checked) and
per-file violation tables.  When `--log FILE` is provided the HTML is written to that
file; without `--log` it is written to stdout.

---

---

*[[Home]]* | *[[< All options|All-options]]* | *[[Inline suppression comments >|Inline-suppression-comments]]*
