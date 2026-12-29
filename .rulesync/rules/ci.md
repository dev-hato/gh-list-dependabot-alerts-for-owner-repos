---
root: false
targets:
  - "*"
globs:
  - ".github/workflows/**/*"
  - "scripts/**/*"
  - "package.json"
  - ".npmrc"
  - "go.mod"
  - "renovate.json"
description: Rules for workflows, scripts and dependencies
---

# CI

Pass workflow inputs via `env:`, quote shell
variables and avoid `eval`. Limit permissions and keep credential persistence
and install scripts disabled in write jobs. Pin external Actions to full
commit SHAs and avoid newly published dependencies.
