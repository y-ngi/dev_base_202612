# コントリビューションガイド

## ブランチ運用（GitHub Flow + developブランチ、リリースブランチなし）

このリポジトリでは、GitHub Flow をベースに `develop` ブランチを併用した運用を行います。
リリースブランチは設けません。

### ブランチ構成

- `main`
  - 保護ブランチ。直接pushは禁止し、必ずPR経由でのみ変更する。
  - リリース済み（本番相当）のコードを表す。
- `develop`
  - 開発の集約ブランチ。日々の開発作業はここに集約する。
- 作業ブランチ（feature branch）
  - `develop` から分岐する。
  - ブランチ名は `feature/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
    - 例: `feature/issue1-add-dev-container-setup`
- 緊急修正ブランチ（hotfix branch）
  - 本番の緊急修正に使う。`main` から分岐する。
  - ブランチ名は `hotfix/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
- モック用ブランチ（mock branch）
  - 操作感を確かめてもらうモックの作成に使う。`develop` から分岐し、**マージしない**。
  - ブランチ名は `mock/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
  - 対象Issueが完了したら削除する。扱いの詳細は [開発ルール](docs/operations/development-rules.md) を参照する。

### フロー

1. GitHub Issue を起票する（意思決定の経緯・検討内容はIssueに記録する）。
2. `develop` から `feature/issue<番号>-<英語要約>` 形式の作業ブランチを作成する。
3. 作業ブランチで実装・修正を行い、`develop` 宛にPull Requestを作成する。
4. レビュー後、**Squash merge** で `develop` にマージする。マージ前に、PR作成者は [セルフレビュー運用ルール](docs/operations/self-review-checklist.md) に従ってセルフレビューを行う。
5. リリースしたいタイミングで `develop` → `main` のPull Requestを作成し、マージする（都度ではなく任意のタイミングで実施）。

本番の緊急修正は、`main` から `hotfix/issue<番号>-<英語要約>` を作成して `main` 宛にPull Requestを作成する。
マージ後、同じ修正を `develop` 宛のPull Requestで**必ず**取り込む。

### マージ方法

- すべてのPRは **Squash merge** のみを使用する（Merge commit / Rebase mergeは無効化済み）。

### ブランチ保護

`main` と `develop` には、同じ Ruleset（`main-protection`）を適用する。

- 直接pushを禁止し、PR経由のみ変更可能。
- force push とブランチの削除を禁止する。
- マージ前に、PR上のすべての会話（レビューコメント）を解決する。
- GitHubの仕様上、PR作成者は自分のPRを承認できないため、必須承認数は0件とする。
  承認が必須でなくても、マージ前に人がレビューする運用は変えない。
