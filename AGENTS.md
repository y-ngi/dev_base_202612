# AI エージェント向けの作業手順

作業前に [README](README.md)、[開発ルール](docs/operations/development-rules.md)、
[コントリビューションガイド](CONTRIBUTING.md) を読む。

## Issue を作るとき

- `gh issue create` や API では、Issue フォームもそのラベルも自動では適用されない。種類に合う `.github/ISSUE_TEMPLATE/*.yml` を読み、本文は各入力項目の `label` を同じ順で `### <label>` の見出しにして書く。
- 必須項目はすべて埋め、該当しない任意項目には「なし」と書く。テンプレートを使わない Issue（空の Issue）は作らない。
- 本文をファイルに書き、`gh issue create` に `--body-file` で渡す。テンプレートの `labels` は `--label` で付ける。

## PR を作るとき

- [.github/pull_request_template.md](.github/pull_request_template.md)（リリースは [release.md](.github/PULL_REQUEST_TEMPLATE/release.md)）を基に、すべての見出しを残して本文を作る。該当しない項目には「対象外」と書く。
- 本文をファイルに書き、`gh pr create` に `--body-file` で渡す。`--body` や `--fill` で置き換えない。
- セルフレビューのチェック欄は人が確認するため、AI はチェックを入れない。
