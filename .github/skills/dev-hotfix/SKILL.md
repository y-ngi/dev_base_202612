---
name: dev-hotfix
description: 緊急修正の工程。本番（main）の障害をすぐに直したい、hotfix/ ブランチを作る、main 宛ての緊急修正の PR を作る、修正を develop へ取り込むときに使う。通常は dev-flow から引き継いで使う。
---

# 緊急修正

本番の障害を、`main` から作った `hotfix/` ブランチで直してリリースし、同じ修正を `develop` に取り込む。
規則は [開発ルール](../../../docs/operations/development-rules.md) の 11.2 節「緊急修正の合意」、11.3 節、12.3 節に従う。手順は [CONTRIBUTING.md](../../../CONTRIBUTING.md) の「フロー」（本番の緊急修正）に従う。
共通の約束（警告して進める、工程が終わったら止まる、合意は代わりに書かない）は [dev-flow](../dev-flow/SKILL.md) に従う。

## 始める前に確かめること

- 本当に緊急修正か。次のリリースまで待てる障害なら、通常のバグとして進める（`dev-requirements`）。判断に迷う場合は、プロダクトオーナーに確かめる。
- バグの Issue があるか。なければ、バグのテンプレートから起票する（[AGENTS.md](../../../AGENTS.md) の手順）。緊急時でも、再現手順、期待する動作、実際の動作は書く。

## 手順

1. **`main` から `hotfix/` ブランチを作る。**

   ```bash
   git fetch origin
   git switch -c hotfix/issue<番号>-<英語要約> origin/main
   ```

2. **再現するテストを先に書き、直す。** 修正は障害を直すのに必要な範囲にとどめる。コミットメッセージに `Refs #<番号>` を付ける。
3. **`main` 宛ての PR を作る。** PR テンプレートに沿って書き、関連 Issue は `Refs #<番号>` とする。「合意」欄の「緊急修正のリリース判断」には、プロダクトオーナーの `承認: リリース` のリンクを載せる。

   ```bash
   gh pr create --base main --title "<タイトル>" --body-file <本文のファイル>
   ```

4. **合意を頼む。** レビュアーに Approve を、プロダクトオーナーに `承認: リリース` を頼む。1人で開発する場合は、セルフレビューを行い、`承認: リリース` を書いてもらう。
5. **`main` にマージした後、`develop` に取り込む。** `main` にマージした後、同じ修正を `develop` 宛ての PR で必ず取り込む。取り込み PR には `Closes #<番号>` と書き、そのマージで Issue を閉じる（開発完了）。

   ```bash
   git fetch origin
   git switch -c hotfix/issue<番号>-<英語要約>-to-develop origin/develop
   git cherry-pick <main にマージしたコミット>
   gh pr create --base develop --title "<タイトル>" --body-file <本文のファイル>
   ```

## 次に進む条件（緊急修正の合意）

- 再現テストを含めて CI が成功している。
- マージの前にレビューが済んでいる（レビュアーの Approve、1人ならセルフレビュー）。
- プロダクトオーナーの `承認: リリース` がある。どこまで確かめてからリリースするかは、プロダクトオーナーが決める。

マージは、人の指示があるときだけ行う。

## 終わったら

ここで止まり、次を伝える。

- `main` へのマージの前なら：足りない合意（Approve、`承認: リリース`）。
- `main` へのマージの後なら：`develop` への取り込み PR がまだであれば、必ず作ること。取り込み PR のマージで Issue が閉じること。
