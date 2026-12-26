# gh-list-dependabot-alerts-for-owner-repos

<!-- textlint-disable ja-technical-writing/ja-no-mixed-period -->

[English](README.md) | 日本語

<!-- textlint-enable ja-technical-writing/ja-no-mixed-period -->

未解決のDependabotアラートをJSONで取得するGitHub CLI拡張機能です。

## インストール

この拡張機能は`gh`の認証情報を使います。
対象リポジトリのアラートを閲覧できるアカウントで`gh auth login`を実行してください。

```sh
gh extension install dev-hato/gh-list-dependabot-alerts-for-owner-repos
```

## 取得対象の選び方

組織のアラートをまとめて取得する場合は、`octo-org`を組織名に置き換えます。
組織のアラート一覧APIを直接呼び出します。

```sh
gh list-dependabot-alerts-for-owner-repos --org octo-org
```

自分が所有するリポジトリを調べる場合は、`--org`を省略します。
アーカイブ済みのリポジトリや、共同作業者として参加しているだけのリポジトリは対象外です。
GitHubがDependabotアラートの無効化を明示したリポジトリもスキップします。

```sh
gh list-dependabot-alerts-for-owner-repos
```

`--help`または`-h`でオプションを確認できます。

## 結果の読み方

取得結果は標準出力に[JSON配列](README.md#example-output)で表示します。該当するアラートがなければ`[]`です。GitHubの応答にない項目は省略される場合があります。

標準エラー出力の`Call <path>`は進捗を示します。個人所有のリポジトリは並列で取得しますが、全リポジトリと全ページでリクエスト頻度の上限を共有するため、次の呼び出しまで待つことがあります。

取得に失敗した場合や応答の上限を超えた場合は、終了コード1で停止します。全ページの取得後にまとめて出力するため、結果を処理する前に終了コードを確認してください。

## 開発

次のコマンドで、GitHub APIを呼び出さずにテストとヘルプの確認ができます。

```sh
go test ./...
go run . --help
```

手元の変更を認証済みのアカウントで試すには、リポジトリのルートで初回に`gh extension install .`を実行します。
変更のたびに`go build`でビルドし、[取得対象の選び方](#取得対象の選び方)のコマンドで動作を確認してください。
