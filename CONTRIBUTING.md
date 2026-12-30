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

### フロー

1. GitHub Issue を起票する（意思決定の経緯・検討内容はIssueに記録する）。
2. `develop` から `feature/issue<番号>-<英語要約>` 形式の作業ブランチを作成する。
3. 作業ブランチで実装・修正を行い、`develop` 宛にPull Requestを作成する。
4. レビュー承認後、**Squash merge** で `develop` にマージする。
5. リリースしたいタイミングで `develop` → `main` のPull Requestを作成し、マージする（都度ではなく任意のタイミングで実施）。

### マージ方法

- すべてのPRは **Squash merge** のみを使用する（Merge commit / Rebase mergeは無効化済み）。

### ブランチ保護

- `main`
  - 直接pushを禁止し、PR経由のみ変更可能。
  - マージには1件以上のレビュー承認を必須とする。
