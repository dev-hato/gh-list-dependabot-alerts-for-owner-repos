# Working on the Dependabot alerts extension

- Keep `README.md` and `README.ja.md` aligned on flags, scope and output.
  See `README.md` for local setup.
- Edit `.rulesync/rules/`, not the files generated from it. Run
  `bun install --ignore-scripts` and `bun run rulesync generate` to regenerate.
- Use English for commit messages, PR titles and descriptions. Omit session
  URLs and `Claude-Session:` trailers. Co-author credits are fine.
- Report vulnerabilities privately and reproduce security fixes with tests
  that fail before the fix.

<!-- markdownlint-disable-file MD025 -->

# Changes in internal/app

- Keep application logic in `internal/app` and reusable helpers outside it.
  Test through exported APIs in `app_test`. Inject a fake client via
  `App.NewClient` and capture `App.Out`. See `restclient_test.go` for helpers.
- Methods take at most one argument beyond context and return at most one
  result beyond `error` or `ok`. Bundle related values on receivers. Wrap
  failures with `cockroachdb/errors`.
- In `list_alerts.go`, keep `state=open` on both routes. Keep `type=owner` to
  exclude collaborator and membership access. Preserve repository order across
  parallel calls. Return `[]` for no alerts. Skip only the specific
  disabled-alerts 403.
- Keep stdout reserved for results and help. Send progress and failures to
  stderr. Never log tokens or response bodies.

## Authenticated requests

- Use the credentials supplied by `gh`. Validate organization and repository
  names before constructing paths. In `next_path.go`, accept only HTTPS next
  links on api.github.com that yield safe relative paths. Reject invalid paths,
  pagination loops and excess pages.
- Share one limiter and response budget across all pages and goroutines. Spend
  bytes as read and charge each item before decoding it. Keep a separate
  per-page cap.
- Keep `LimitedBodyTransport` below go-gh. Preserve Unix socket configuration
  and apply the same error cap to fake transports in tests.

# CI

Avoid `eval`. Limit permissions and keep install scripts disabled in write
jobs. Avoid newly published dependencies.
