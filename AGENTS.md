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

<!-- markdownlint-disable-file MD025 -->

# Changes in internal/app

- Keep application logic in `internal/app` and reusable helpers outside it.
  Test through exported APIs in `app_test`. Inject a fake client via
  `App.NewClient` and capture `App.Out`. See `restclient_test.go` for helpers.
- Methods take at most one argument beyond context and return at most one
  result beyond `error` or `ok`. Bundle related values on receivers. The generic
  `slice.Map` function takes two arguments because Go methods cannot declare
  their own type parameters. Wrap failures with `cockroachdb/errors`.
- In `list_alerts.go`, keep `state=open` on both routes. Organization alerts
  include repository data. Personal alerts need the name from the owner-only
  repository list. Keep `type=owner` to exclude collaborator and membership
  access. Preserve repository order across parallel calls. Return `[]` for
  no alerts. Skip only the specific disabled-alerts 403.
- Keep stdout reserved for results and help. Send progress and failures to
  stderr. Never log tokens or response bodies.

## Authenticated requests

- Use the credentials supplied by `gh`. Validate organization and repository
  names before constructing paths. In `next_path.go`, accept only HTTPS next
  links on api.github.com that yield safe relative paths. An empty result
  signals completion. Reject invalid paths, pagination loops and excess pages.
- Share one limiter and response budget across all pages and goroutines.
  A new instance per repository defeats both controls. Spend bytes as read
  and charge each item before decoding it. Keep a separate per-page cap.
- Keep `LimitedBodyTransport` below go-gh because go-gh reads error bodies
  before page decoding. Preserve Unix socket configuration and apply the
  same error cap to fake transports in tests.

# CI

Pass workflow inputs via `env:`, quote shell
variables and avoid `eval`. Limit permissions and keep credential persistence
and install scripts disabled in write jobs. Pin external Actions to full
commit SHAs and avoid newly published dependencies.
