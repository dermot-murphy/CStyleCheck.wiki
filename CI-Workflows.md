## GitHub Actions (CI workflow)

### Test workflow (`cstylecheck_tests.yml`)
Triggers on pushes touching `src/` (including dictionary files), `tests/`, or `requirements.txt`.

### Linter workflow (`cstylecheck_rules.yml`)
Triggers on pushes/PRs touching C source. Publishes a violation-trend page and badge.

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
