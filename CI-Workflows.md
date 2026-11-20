## GitHub Actions (CI workflow)

### Test workflow (`cstylecheck_tests.yml`)
Triggers on pushes touching `src/` (including dictionary files), `tests/`, or `requirements.txt`.

### Linter workflow (`cstylecheck_rules.yml`)
Triggers on pushes/PRs touching C source. Publishes a violation-trend page and badge.

### Metrics workflow (`metrics.yml`)
Runs on pushes and PRs to `main`/`develop`. Collects the trend-analysis metrics
(`scripts/collect_metrics.py`), renders SVG charts, updates the Trend-Analysis wiki
page and, on PRs, uploads a metrics comparison report.

### Wiki workflow (`wiki_publish.yml`)
Publishes the GitHub Wiki from the README and the ASPICE documents.

### ASPICE consistency workflow (`aspice_consistency.yml`)
Runs `python scripts/aspice_check.py` on every PR and on pushes to `main`/`develop`:
document-version citations, SYS2/SWE1 traceability, SWE4 test counts, README rule IDs,
SWE3 line references and CM coverage of every tracked file (#437).

Dependabot (`.github/dependabot.yml`) opens weekly update PRs for pip and GitHub
Actions dependencies against `develop`.

### Docker workflow (`docker_publish.yml`)
Triggers on `main`/`master` when `Dockerfile/` or `src/` changes, and on `v*.*.*` tags.
Publishes to GHCR and Docker Hub (`linux/amd64`, `linux/arm64`).

**Required secrets:**

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

---

*[[Home]]* | *[[< Publishing to the GitHub Marketplace|Publishing-to-Marketplace]]*
