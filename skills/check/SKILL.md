---
name: check
description: Quick typecheck/compile check. Faster than full build.
user-invocable: true
allowed-tools: Bash, Read, Glob
---

# Quick Check (auto-detects project)

Run the fastest possible verification:

- `package.json` with typescript → `npx tsc --noEmit`
- `Cargo.toml` → `cargo check`
- `pyproject.toml` → `ruff check .` or `python -m py_compile`
- `go.mod` → `go vet ./...`

Run applicable checks in parallel. Report pass/fail.
