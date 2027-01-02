---
name: dev-breakdown
description: 作業の分割。1つの PR に収まらない要求を、独立した Issue に分ける、または親 Issue と子 Issue に分けて epic/ ブランチを作るとき、作業の途中で計画した開発の単位と合わないと分かったとき（範囲を絞る、epic/ ブランチに切り替える、計画を立て直す）に使う。通常は dev-flow から引き継いで使う。
---

# 作業の分割

要件の合意で決めた開発の単位に合わせて、Issue とブランチを用意する。
規則は [開発ルール](../../../docs/operations/development-rules.md) 12.2 節・12.3 節・12.4 節と、[CONTRIBUTING.md](../../../CONTRIBUTING.md) の「フロー」（会員機能の例と、`epic/` ブランチへの切り替えのコマンド）に従う。
共通の約束（警告して進める、工程が終わったら止まる、合意は代わりに書かない）は [dev-flow](../dev-flow/SKILL.md) に従う。

## 始める前に確かめること

- Issue に `承認: 要件` があり、開発の単位が書かれているか。
- `epic/` ブランチを使う場合、独立した Issue に分けられない理由が Issue に書かれているか。なければ、まず範囲を絞るか独立した Issue に分けられないかを、開発ルール 12.2 節の順番で確かめる。

## 独立した Issue に分ける場合

1. それぞれ単独で `develop` にマージできる単位で、テンプレートから Issue を起票する（[AGENTS.md](../../../AGENTS.md) の手順）。それぞれの Issue で受け入れ条件と要件 ID を付け、要件の合意を得る。
2. まとめて追いたい場合は、sub-issues でつなぐ：

   ```bash
   gh api --method POST 'repos/{owner}/{repo}/issues/<元のIssue番号>/sub_issues' -F sub_issue_id=$(gh issue view <分けたIssue番号> --json id --jq .id)
   ```

   `sub_issue_id` には Issue 番号ではなく、REST API の `id`（数値）が必要になる。取得できない場合は `gh api 'repos/{owner}/{repo}/issues/<番号>' --jq .id` を使う。

## `epic/` ブランチを使う場合

1. 親 Issue に `epic` ラベルを付ける：`gh issue edit <親Issue番号> --add-label epic`
2. 子 Issue を、内容に合う種類のテンプレートから起票し、sub-issues で親 Issue につなぐ。要件 ID は親 Issue の番号で付け、子 Issue では満たす要件 ID を書く。
3. `develop` から `epic/issue<親Issue番号>-<英語要約>` を作って push する：

   ```bash
   git switch develop && git pull
   git switch -c epic/issue<親Issue番号>-<英語要約>
   git push -u origin epic/issue<親Issue番号>-<英語要約>
   ```

4. 子 Issue の作業は、`epic/` ブランチから `feature/issue<子Issue番号>-<英語要約>` を作って行う（`dev-design`、`dev-implement`）。最初に `epic/` ブランチへマージする子 Issue の PR で、SPEC と設計の合意を済ませる。

## 作業の途中で、計画した単位と合わないと分かった場合

合意後の変更（開発ルール 12.4 節）として扱う。プロダクトオーナーに状況を伝え、範囲を絞る、`epic/` ブランチに切り替える、計画を立て直す、のどれにするかを決めてもらう。AI は自分で選ばない。
`epic/` ブランチに切り替えると決まったら、開発ルール 12.2 節と CONTRIBUTING.md の「フロー」の手順とコマンドで行う。

## 終わったら

ここで止まり、作った Issue・ブランチと、次に必要な合意（分けた Issue ごとの `承認: 要件` など）、次に使うスキル（`dev-design` または `dev-implement`）を伝える。
