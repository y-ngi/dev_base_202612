---
name: dev-flow
description: 開発作業の入口。「#20 を進めて」「ログイン機能を作りたい」「このバグを直して」「リリースしたい」「続きをやって」「このリポジトリを使い始めたい」など、このリポジトリで開発作業（初期化、要求・機能追加、バグ修正、要件定義、設計、実装、PR、リリース、緊急修正、保守・文書の変更）を頼まれたら、最初に必ず使う。初期化が済んでいるか、リポジトリ、Issue、PR の状態から今の工程を判断し、今の工程と次の作業を伝えてから、工程ごとのスキル（dev-init、dev-requirements、dev-design、dev-breakdown、dev-implement、dev-release、dev-hotfix）に引き継ぐ。
---

# 開発作業の入口

ユーザーの依頼と、リポジトリ・Issue・PR の状態から、今どの工程にいるかを判断し、その工程のスキルに引き継ぐ。
工程と次に進む条件は [作業の進め方ガイド](../../../docs/operations/work-process.md) と
[開発ルール](../../../docs/operations/development-rules.md) 11.2 節に従う。このスキルに規則を重ねて書かない。

## すべての dev- スキルに共通する約束

- **条件が足りないときは、警告して進める。** 次に進む条件を満たしていないまま作業を頼まれたら、足りないもの（例：`承認: 要件` がない）と、このまま進めた場合のリスク（例：要件が変わると作り直しになる）を伝えてから、頼まれた作業を進める。止めない。
- **工程が終わったら止まる。** 自動では次の工程に進まない。終わったことと、次に必要な合意（誰が、どこに、何を書くか）と、次に使うスキルを伝えて止まる。
- **合意は代わりに書かない。** `承認:` コメントは合意する人が書く。合意する人から明示の指示があるときだけ代わりに書き、2行目に「（@<ユーザー> の指示により、AI が代わりに記録）」と書く。
- **人が確認する欄には触れない。** PR のセルフレビューのチェック欄にはチェックを入れない。マージと Issue のクローズは、人の指示があるときだけ行う。
- Issue と PR は [AGENTS.md](../../../AGENTS.md) の手順でテンプレートから作る。
- 不明点や、仕様・実装・文書の食い違いは推測で埋めず、ユーザーに確認する（開発ルール 5章・8章）。
- ほかの dev- スキルが、このスキルを通さずに直接使われた場合も、先に「1. 状況を確かめる」を行う。
- **初期化が済んでいなければ、どんな依頼でも先に初期化（`dev-init`）を勧める。** これは「警告して進める」より前に行う。ユーザーが初期化を後回しにすると言った場合は、システム全体の前提が分からないまま進めるリスクを警告してから、頼まれた作業を進める。

## 1. 状況を確かめる

次を調べる。`<番号>` は依頼に出てくる Issue の番号、`<PR番号>` は関連する PR の番号とする。

1. 初期化の記録：`docs/operations/project-setup.md` があり、その「リポジトリ」が今のリポジトリと一致すれば、初期化は済んでいる。ファイルがない、または一致しない（開発ベースを複製したばかりのリポジトリなど）場合は、初期化が済んでいない。

   ```bash
   gh repo view --json nameWithOwner --jq .nameWithOwner
   grep '^| リポジトリ' docs/operations/project-setup.md
   ```

2. 引き継ぎメモ：`temp/handover-*.md` があれば読み、書かれた作業上の注意に従う。
3. 作業ツリー（コミットしていない変更があれば、ユーザーに伝える）：

   ```bash
   git status -sb
   git branch --show-current
   git log --oneline -5
   ```

4. Issue の状態（種類、状態、担当者、本文、合意、子 Issue）：

   ```bash
   gh issue view <番号> --json number,title,state,labels,assignees,body,url
   gh issue view <番号> --json comments --jq '.comments[] | select(.body | startswith("承認:")) | {author: .author.login, line: (.body | split("\n")[0]), url}'
   gh api 'repos/{owner}/{repo}/issues/<番号>/sub_issues' --jq '.[] | {number, title, state}'
   ```

   本文で、受け入れ条件（Given-When-Then）、要件 ID（`issue<番号>-R<連番>`）、SPEC の要否、設計の要点、開発の単位が書かれているかを見る。
5. 関連する PR（CI、Draft か、合意、未解決のレビューコメント）：

   ```bash
   gh pr list --state all --search "<番号> in:body" --json number,title,state,isDraft,headRefName,baseRefName,url
   gh pr view <PR番号> --json number,state,isDraft,baseRefName,headRefOid,mergeStateStatus,reviewDecision,url
   gh pr checks <PR番号>
   gh pr view <PR番号> --json comments --jq '.comments[] | select(.body | startswith("承認:")) | {author: .author.login, line: (.body | split("\n")[0]), url}'
   gh api graphql -F owner='{owner}' -F repo='{repo}' -F number=<PR番号> -f query='query($owner:String!,$repo:String!,$number:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$number){reviewThreads(first:100){nodes{isResolved path}}}}}' --jq '[.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)] | length'
   ```

   最後のコマンドは、未解決のレビューコメントのスレッドの数を返す。
6. 番号がない依頼（「ログイン機能を作りたい」など）は、似た Issue がないかを探す：

   ```bash
   gh issue list --state all --search "<キーワード>" --json number,title,state,labels
   ```

## 2. 今の工程を判断する

上から順に見て、最初に当てはまる行を今の工程とする。

| 状況 | 今の工程 | 引き継ぐスキル |
| :--- | :--- | :--- |
| 初期化が済んでいない（1章の1） | 初期化 | `dev-init`（ユーザーが後回しにすると言った場合は、警告してから次の行以降で判断する） |
| 本番の障害をすぐに直したい（緊急修正） | 緊急修正 | `dev-hotfix` |
| リリースしたい、ユーザーテストをしたい | 外部結合試験・システムテスト、ユーザーテスト、リリース | `dev-release` |
| 対応する Issue がない | 要求の受付 | `dev-requirements` |
| 検討の Issue（`discussion`） | 検討 | このスキルで扱う（3章） |
| 保守・改善、文書の Issue | 実装・PR | `dev-implement` |
| 要求・機能追加、バグで、受け入れ条件・要件 ID・SPEC の要否・開発の単位のどれかが書かれていない | 要求分析・要件定義 | `dev-requirements` |
| 上が書かれているが、`承認: 要件` がない | 要件の合意を待っている | 止まって合意を案内する（先の工程を頼まれたら、警告してからそのスキル） |
| 開発の単位が「独立した Issue に分ける」か「`epic/` ブランチを使う」で、分けた Issue や子 Issue がまだない | 作業の分割 | `dev-breakdown` |
| SPEC または設計文書を更新するのに `承認: 設計` がない、または SPEC を作らないのに Issue に設計の要点がない | 設計 | `dev-design` |
| 設計まで済み、PR がない、または PR が作業中（CI の失敗、未解決のスレッド、マージ前） | 実装・内部結合試験、PR・マージ | `dev-implement` |
| PR がマージ済み（開発完了） | 開発完了 | 終わったことを伝え、次はリリースの準備（`dev-release`）と案内する |

- 閉じた Issue の続きを頼まれたら、開き直さずに新しい Issue を作るよう案内する（開発ルール 12.3 節・12.4 節）。
- 子 Issue は、要件の合意を親 Issue で確かめる。

## 3. 検討の Issue を扱う

検討の Issue では、決めたことを `## Decision:` の形式（開発ルール 9章）で Issue に残し、`decision` ラベルを付ける。決めたことを文書に反映する場合は、`feature/` ブランチで PR を作る（`dev-implement`。関連 Issue は `Refs`）。
システム全体の要件定義やアーキテクチャ設計の検討（`dev-init` で案内したもの）では、聞き取りに `dev-requirements` の「要求を聞き取る」を、設計文書の Draft PR に `dev-design` を使う。

## 4. 伝えてから引き継ぐ

次の形で、ユーザーに状況を伝えてから、引き継ぐスキルを使う。

```text
#20 は要求分析・要件定義の途中です。受け入れ条件がまだありません。
次の作業：受け入れ条件（要件 ID 付き）と開発の単位を Issue に書きます（dev-requirements）。
```

依頼が今の工程より先の作業（例：要件の合意がないのに実装）なら、共通の約束に従って警告してから、頼まれた作業のスキルを使う。
