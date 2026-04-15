## Publishing to the GitHub Marketplace

### Prerequisites

- The repository must be **public**.
- `action.yml` must be at the **repository root** (already done).
- `action.yml` must contain `name`, `description`, and `branding` fields
  (already present).
- A **versioned release tag** is required (e.g. `v1.0.0`).  The Marketplace
  uses semver tags to let callers pin `@v1` or `@v1.0.0`.

### Step-by-step

1. **Test the action locally** using
   [act](https://github.com/nektos/act) before publishing:
   ```bash
   act -W .github/workflows/cstylecheck_rules.yml
   ```

2. **Push `action.yml`** to the default branch (`main`).

3. **Create a release** on GitHub (Releases → Draft a new release):
   - Tag: `v1.0.0` (create on publish, targeting `main`)
   - Title: `CStyleCheck v1.0.0`
   - Tick **"Publish this Action to the GitHub Marketplace"**
   - Select a primary category — **Code Quality** is the best fit;
     optionally add **Testing** as a secondary category.
   - GitHub validates `action.yml` and shows a preview of the Marketplace
     listing.

4. **Accept the GitHub Marketplace Developer Agreement** (one-time, shown
   on first publish).

5. **Publish the release.**  The action is immediately available at
   `dermot-murphy/CStyleCheck@v1.0.0`.

6. **Create a floating major-version tag** so callers can pin `@v1` and
   automatically receive patch/minor updates:
   ```bash
   git tag -f v1 v1.0.0
   git push origin v1 --force
   ```

### Keeping the listing up to date

- The Marketplace listing is driven entirely by `action.yml` and the
  repository README.  Update either and re-publish a release to refresh
  the listing.
- Bump the patch/minor tag and update the `v1` floating tag for
  non-breaking changes; bump the major version (`v2`) for breaking input
  or output changes.

---

---

*[[Home]]* | *[[< GitHub Action|GitHub-Action]]* | *[[GitHub Actions (CI workflow) >|CI-Workflows]]*
