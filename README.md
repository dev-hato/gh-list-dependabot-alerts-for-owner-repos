# gh-list-dependabot-alerts-for-owner-repos

English | [日本語](README.ja.md)

List **open** Dependabot alerts as JSON with the GitHub CLI.

## Install

Authenticate with `gh auth login` using an account that can view alerts for
the target repositories. The extension uses the credentials of `gh`.

```sh
gh extension install dev-hato/gh-list-dependabot-alerts-for-owner-repos
```

## Choose a scope

To query an organization, replace `octo-org` with its login. The extension
uses the organization's alerts endpoint directly.

```sh
gh list-dependabot-alerts-for-owner-repos --org octo-org
```

For repositories you own, omit `--org`. This skips archived repositories and
those where you are only a collaborator. It also skips repositories where
GitHub explicitly reports that Dependabot alerts are disabled.

```sh
gh list-dependabot-alerts-for-owner-repos
```

Use `--help` or `-h` to see the options.

## Reading the result

- Standard output contains one JSON array. An empty result is `[]`. Fields
  absent from GitHub's response may be omitted.
- `Call <path>` on standard error shows progress. Personal repositories are
  queried in parallel, but all requests share one rate limiter.
  A pause between requests is normal.
- A failed fetch or an exceeded response limit stops the command with exit
  code 1. Check the exit status before processing the output. The extension
  collects all pages before printing the array.

### Example output

```json
[
  {
    "number": 3,
    "state": "open",
    "dependency": {
      "package": {
        "ecosystem": "npm",
        "name": "lodash"
      },
      "manifest_path": "package-lock.json",
      "scope": "runtime"
    },
    "security_advisory": {
      "summary": "Prototype Pollution in lodash",
      "severity": "high"
    },
    "html_url": "https://github.com/octocat/Hello-World/security/dependabot/3",
    "created_at": "2026-05-19T21:32:23Z",
    "repository": {
      "full_name": "octocat/Hello-World"
    }
  }
]
```

## Development

Run the tests and inspect the local CLI without querying GitHub:

```sh
go test ./...
go run . --help
```

For a local installation, run `gh extension install .` once in this checkout.
Run `go build` after each change. Use the commands
in [Choose a scope](#choose-a-scope) to exercise the rebuilt extension.
