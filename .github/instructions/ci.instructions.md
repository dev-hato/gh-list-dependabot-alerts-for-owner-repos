---
description: Rules for workflows, scripts and dependencies
applyTo: .github/workflows/**/*,scripts/**/*,package.json,.npmrc,go.mod,renovate.json
---
# CI

Avoid `eval`. Limit permissions and keep install scripts disabled in write
jobs. Avoid newly published dependencies.
