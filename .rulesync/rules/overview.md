---
root: true
targets:
  - "*"
globs:
  - "**/*"
description: Guide for AI agents working in this repository
---

# Working on the Dependabot alerts extension

- Keep `README.md` and `README.ja.md` aligned on flags, scope and output.
  See `README.md` for local setup. Run `go test ./...` and `go run . --help`.
- Edit `.rulesync/rules/`, not the generated `AGENTS.md`, `CLAUDE.md`,
  `.claude/rules/`, `.github/copilot-instructions.md` or
  `.github/instructions/`. Run `bun install --ignore-scripts`
  and `bun run rulesync generate` to regenerate.
- Use English for commit messages, PR titles and descriptions. Omit session
  URLs and `Claude-Session:` trailers. Co-author credits are fine.

## Security

Report vulnerabilities privately and reproduce security fixes with tests
that fail before the fix.
