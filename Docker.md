## Docker

```bash
docker pull ghcr.io/<owner>/CStyleCheck:latest

docker run --rm \
  -v "$(pwd):/repo" \
  ghcr.io/<owner>/CStyleCheck:latest \
  --verbose \
  --config /app/cstylecheck_rules.yaml \
  /repo/source/**/*.c /repo/source/**/*.h
```

**Windows CMD** (note forward slashes and drive letter):
```cmd
docker run --rm -v "C:/MyProject:/repo" ghcr.io/<owner>/CStyleCheck:latest ^
  --config /app/cstylecheck_rules.yaml ^
  --include "/repo/source/**/*.c" --include "/repo/source/**/*.h"
```

Use `--include` instead of shell globs — globs are expanded by the Python process
inside the container, correctly handling all files regardless of host OS.

---

---

*[[Home]]* | *[[< pre-commit|Pre-commit]]* | *[[GitHub Action >|GitHub-Action]]*
