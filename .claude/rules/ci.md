---
paths:
  - .github/workflows/**/*
  - scripts/**/*
  - package.json
  - .npmrc
  - go.mod
  - renovate.json
---
# CI

Avoid `eval`. Limit permissions and keep install scripts disabled in write
jobs. Avoid newly published dependencies.
