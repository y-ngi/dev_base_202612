---
name: dev-design
description: 設計の工程。要件の合意の後に、SPEC、ドメイン定義書、DBML、OpenAPI などの設計文書を先に更新して Draft PR を作る、設計の合意（承認: 設計）を準備する、SPEC を作らない場合に Issue へ設計の要点を書くときに使う。通常は dev-flow から引き継いで使う。
---

# 設計

どう実現するかを決め、実装の前に設計の合意を得る。
規則は [開発ルール](../../../docs/operations/development-rules.md) の 2章（活動2）、3章、4章、11.2 節「設計の合意」、11.3 節に従う。文書の置き場所と形式は [document-management](../document-management/SKILL.md) と `docs/README.md` に従う。
共通の約束（警告して進める、工程が終わったら止まる、合意は代わりに書かない）は [dev-flow](../dev-flow/SKILL.md) に従う。

## 始める前に確かめること

- Issue に `承認: 要件` があるか。なければ、要件が変わると設計をやり直すことになると警告する。
- SPEC の要否と、更新する継続管理文書（開発ルール 4.1 節）が Issue に書かれているか。

## SPEC も設計文書も更新しない場合

Issue に「設計の要点」として、影響範囲、関係する業務領域の境界、テスト観点を簡潔に書く（開発ルール 4.2 節）。設計の合意は行わない。終わったら止まり、次は `dev-implement` と伝える。

## SPEC または設計文書を更新する場合

1. 作業ブランチを作る。`develop` から `feature/issue<番号>-<英語要約>` を作る。子 Issue の場合は、その `epic/` ブランチから作る（開発ルール 12.2 節）。

   ```bash
   git switch develop && git pull
   git switch -c feature/issue<番号>-<英語要約>
   ```

2. 設計文書を先に更新する。
   - SPEC：`docs/specs/issue<番号>-<英語要約>/spec.md`。記載項目は開発ルール 4.2 節の表に従う。
   - 業務ルール・状態遷移が変わる：ドメイン定義書（`docs/domain/`）。
   - DB スキーマが変わる：DBML（`docs/database/`）。
   - API・外部連携が変わる：OpenAPI など（`docs/api/`）。
   - 共通設計・アーキテクチャが変わる：`docs/architecture/`。
3. 設計のコミットだけで、PR テンプレートに沿って Draft PR を作る（[AGENTS.md](../../../AGENTS.md) の手順）。

   ```bash
   gh pr create --draft --base <develop または epic/ ブランチ> --title "<タイトル>" --body-file <本文のファイル>
   ```

4. SPEC を作った場合は、プロダクトオーナーに、この PR への `承認: 要件（<要件 ID>）` を頼む。

## 次に進む条件（設計の合意）

- レビュアーが Draft PR に `承認: 設計（<コミット> 時点）` と書いている。システム全体に関わる設計を変える場合は、テックリードも合意している。
- 合意の後に設計を変えたら、合意し直す。合意したコミットより後に設計文書を変えていないかを確かめる：

  ```bash
  git diff <合意したコミット>..HEAD --stat -- docs/
  ```

## 終わったら

ここで止まり、レビュアーに `承認: 設計（<コミット> 時点）` を頼むことと、合意の後は `dev-implement` で実装することを伝える。
