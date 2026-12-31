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

Avoid `eval`. Limit permissions and keep install scripts disabled in write
jobs. Avoid newly published dependencies.
