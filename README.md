# tg-detection-fixtures

Throwaway fixtures for validating TraceGuard's detection producers end-to-end:
- `Dockerfile` runs as root (no USER) → IaC check DS-0002 (non-root) — the IaC fix-lane target.
- `.github/workflows/ci.yml` interpolates `${{ github.event.head_commit.message }}` into a run
  step → CI/CD run-shell-injection.
- `requirements.txt` includes `reqeusts` (typosquat of `requests`) → typosquat heuristic.
