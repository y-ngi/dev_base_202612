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
  - `develop` から分岐する。親ブランチを使う場合は、親ブランチから分岐する。
  - ブランチ名は `feature/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
    - 例: `feature/issue1-add-dev-container-setup`
- 親ブランチ（epic branch）
  - 独立した Issue に分けられない大きな要求だけに使う（[開発ルール](docs/operations/development-rules.md) 12.2 節）。`develop` から分岐する。
  - ブランチ名は `epic/issue<親Issue番号>-<英語要約（kebab-case）>` の形式とする。
  - 子 Issue の作業ブランチの PR を受け、最後に1本の PR で `develop` にマージする。マージ後に自動で削除される。
- 緊急修正ブランチ（hotfix branch）
  - 本番の緊急修正に使う。`main` から分岐する。
  - ブランチ名は `hotfix/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
- モック用ブランチ（mock branch）
  - 操作感を確かめてもらうモックの作成に使う。`develop` から分岐し、**マージしない**。
  - ブランチ名は `mock/issue<Issue番号>-<英語要約（kebab-case）>` の形式とする。
  - 対象Issueが完了したら削除する。扱いの詳細は [開発ルール](docs/operations/development-rules.md) を参照する。

### フロー

各手順で誰が合意し、どこに残すかは、[開発ルール](docs/operations/development-rules.md) 11.2 節・11.3 節を参照する。
1人で開発する場合は、レビュアーの Approve の代わりにセルフレビューを行い、`承認:` コメントで合意を残す（開発ルール 11.1 節・11.3 節）。

1. GitHub Issue をテンプレートから起票する（種類は開発ルール 12.1 節）。着手の合意として、プロダクトオーナーが優先順位を決め、Assignees に開発者を設定する。
2. 要求・機能追加とバグは、受け入れ条件（要件 ID 付き）を書き、要件の合意としてプロダクトオーナーが Issue に `承認: 要件（<要件 ID>）` と書く。SPEC を作る場合は、手順4の Draft PR で SPEC をレビューし、プロダクトオーナーが PR に書く。
3. `develop` から `feature/issue<番号>-<英語要約>` 形式の作業ブランチを作成する。
4. SPEC や設計文書を更新する場合は、設計のコミットだけで Draft PR を作成する。設計の合意としてレビュアーが `承認: 設計（<コミット> 時点）` と書いてから実装に入る。
5. 実装・テストを行い、PR テンプレートに沿って本文を書いて、`develop` 宛ての PR を作成する（Draft PR の場合は Ready for review にする）。
6. PR 作成者は [セルフレビュー運用ルール](docs/operations/self-review-checklist.md) に従ってセルフレビューを行う。マージの合意をレビュアーの Approve で得てから、**Squash merge** で `develop` にマージする。
7. 要求・機能追加とバグは、マージ後に Issue に `awaiting-acceptance` ラベルを付ける。プロダクトオーナーが受け入れ条件を確認して `承認: 受け入れ` と書いたら、ラベルを外して Issue を閉じる。保守・改善と文書の Issue は、PR の `Closes` によりマージ時に自動で閉じる。
8. リリースしたいタイミングで、リリース用のテンプレートを使って `develop` → `main` の PR を作成する（都度ではなく任意のタイミングで実施）。リリースの合意としてプロダクトオーナーが `承認: リリース` と書いてからマージする。

   ```bash
   gh pr create --base main --head develop --template release.md
   ```

本番の緊急修正は、`main` から `hotfix/issue<番号>-<英語要約>` を作成して `main` 宛てに PR を作成する。
緊急修正の合意として、マージ前にレビュアーの Approve を得る。プロダクトオーナーはリリース判断を `承認: リリース` と書き、そのコメントへのリンクを PR 本文の「緊急修正のリリース判断」欄に載せる。
マージ後、同じ修正を `develop` 宛の PR で**必ず**取り込む。受け入れは通常どおり行う。

親ブランチを使う場合（開発ルール 12.2 節）は、手順3〜6を次のように読み替える。

1. `develop` から `epic/issue<親Issue番号>-<英語要約>` を作成し、GitHub に push する。
2. 子 Issue ごとに、親ブランチから作業ブランチを作成し、親ブランチ宛ての PR を Squash merge する。SPEC と設計については、最初の子 PR で設計の合意を行う。子 Issue は、PR のマージ後に手で閉じる。
3. `develop` に変更が入ったら、`develop` → 親ブランチの PR を作成し、**Merge commit** で取り込む。

   ```bash
   gh pr create --base epic/issue<親Issue番号>-<英語要約> --head develop
   ```

4. すべての子 Issue が終わったら、親ブランチから `develop` 宛てに PR を作成し、マージの合意を得てから Squash merge する。受け入れは親 Issue で行う。

### マージ方法

- PR は **Squash merge** でマージする。
- `develop` → 親ブランチ（`epic/`）の取り込みだけは **Merge commit** を使う。Squash で取り込むと履歴がつながらず、取り込み済みの変更が差分に出続けて、コンフリクトが繰り返し起きるため。
- リポジトリの設定では Squash merge と Merge commit を有効にし、Rebase merge は無効にしている。`main`・`develop` は、Ruleset で Squash merge だけに制限する。
- リポジトリの設定で **Automatically delete head branches** を有効にする。親ブランチを `develop` にマージした後は、親ブランチが自動で削除される。

### ブランチ保護

次の Ruleset を適用する。

| Ruleset | 対象 | ルール |
| :--- | :--- | :--- |
| `main-protection` | `main`、`develop` | PR が必要。PR 上のすべてのレビューコメントを解決済みにしないとマージできない。force push とブランチの削除は禁止。マージ方法は Squash merge のみ |
| `epic-protection` | `epic/**` | PR が必要。PR 上のすべてのレビューコメントを解決済みにしないとマージできない。force push は禁止。マージ方法は Squash merge と Merge commit。マージ後に自動で削除できるよう、ブランチの削除は許可する |

- 直接 push はできず、PR 経由でのみ変更できる。
- マージ前に、PR 上のすべてのレビューコメントのスレッドを `Resolve conversation` で解決済みにする。Ruleset の設定名は `Require conversation resolution before merging`。
- 1人で開発するプロジェクト（このリポジトリを含む）では、必須承認数を0件とする。GitHub の仕様上、PR 作成者は自分の PR を承認できないため。承認が必須でなくても、マージ前にセルフレビューを行う運用は変えない。

#### 複数人のプロジェクトへの切り替え

開発者が2人以上になったら、次の手順で切り替える（開発ルール 11.4 節）。

1. [docs/operations/team.md](docs/operations/team.md) に役割と担当者を書く。
2. `.github/CODEOWNERS` の `<テックリード>` とマイグレーションのディレクトリを書き換え、対象の行の先頭の `#` を外す。
3. GitHub の Settings → Rules → Rulesets で、`main-protection` と `epic-protection` の「Require a pull request before merging」を次のように変える。
   - Required approvals：1
   - Dismiss stale pull request approvals when new commits are pushed：オン
   - Require review from Code Owners：オン

## ラベル

Issue の種類（開発ルール 12.1 節）と、Issue の状態を表すラベルを使う。ラベルは合意の記録には使わない。

| ラベル | 意味 |
| :--- | :--- |
| `enhancement` | 要求・機能追加：振る舞いが変わる変更 |
| `bug` | バグ：期待どおりに動かない |
| `maintenance` | 保守・改善：振る舞いを変えない、コード・設定の変更 |
| `documentation` | 文書：文書だけの変更 |
| `discussion` | 検討：方針やルールを議論して決める |
| `decision` | 判断（`## Decision:` コメント）を含む Issue |
| `epic` | 親ブランチ（`epic/`）を使う親 Issue |
| `awaiting-acceptance` | 受け入れ待ち：`develop` へのマージ後に付け、受け入れが済んで Issue を閉じるときに外す |

種類のラベルは、Issue テンプレートから起票すると自動で付く。
新しいリポジトリでは、次のコマンドでラベルをそろえる（既にあるラベルは説明と色を更新する）。

```bash
gh label create enhancement --force --color a2eeef --description "要求・機能追加：振る舞いが変わる変更"
gh label create bug --force --color d73a4a --description "バグ：期待どおりに動かない"
gh label create maintenance --force --color fbca04 --description "保守・改善：振る舞いを変えない、コード・設定の変更"
gh label create documentation --force --color 0075ca --description "文書：文書だけの変更"
gh label create discussion --force --color d876e3 --description "検討：方針やルールを議論して決める"
gh label create decision --force --color 5319e7 --description "判断（Decision コメント）を含む Issue"
gh label create epic --force --color 3e4b9e --description "親ブランチ（epic/）を使う親 Issue"
gh label create awaiting-acceptance --force --color 0e8a16 --description "受け入れ待ち：develop へのマージ後、受け入れまで付ける"
(
  labels=$(gh api --paginate 'repos/{owner}/{repo}/labels?per_page=100' --jq '.[].name') || exit 1
  for label in question duplicate wontfix invalid "good first issue" "help wanted" accessibility; do
    if grep -Fxq -- "$label" <<< "$labels"; then
      gh label delete "$label" --yes || exit 1
    fi
  done
)
```
