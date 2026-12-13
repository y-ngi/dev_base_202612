# 開発環境アーキテクチャ仕様

## 概要
楽曲・著作権検索システムの開発環境、およびステージング/本番への移行を見据えた共通アーキテクチャ構成を定義します。

## 関連Issue
- #1（議論の詳細・検討経緯はこちらを参照）

## 仕様
以下を採用します。

- 環境区分は `dev` / `stg` / `prod` の3区分とする。
- `dev` は Windows + WSL2 + VSCode の Dev Container（Docker Compose）で構築する。
- `stg` / `prod` は Cloudflare Workers をWebフロントとし、APIは当面自宅サーバー（Cloudflare Tunnel）運用、将来的に Cloud Run（`asia-northeast1`）へコード変更なしで移行可能な構成とする。
- API認証は環境別署名鍵による JWT API キーを利用し、`jti` 失効管理を行う。
- オリジン検証は `X-Origin-Verify` を用いる。
- ステージングは Cloudflare エッジ mTLS でアクセス制限する。

構築順序は以下を採用します。

1. Dev Container 環境構築
2. PostgreSQL スキーマ（DDL）作成
3. Spring Boot バックエンド実装
4. Cloudflare Workers（Hono + React Router）実装
5. ステージング環境デプロイと mTLS 適用
