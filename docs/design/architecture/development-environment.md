# 開発環境アーキテクチャ仕様

## 概要
楽曲・著作権検索システムの開発環境、およびステージング/本番への移行を見据えた共通アーキテクチャ構成を定義します。
ローカル開発環境（`dev`）の詳細構成図は [development-environment.drawio](./development-environment.drawio) を参照してください。

## 関連Issue
- #1（議論の詳細・検討経緯はこちらを参照）

## 仕様

### 環境区分
以下を採用します。

- 環境区分は `dev` / `stg` / `prod` の3区分とする。
- `dev` は Windows + WSL2 + VSCode の Dev Container（Docker Compose）で構築する。
- `stg` / `prod` は Cloudflare Workers をWebフロントとし、APIは当面自宅サーバー（Cloudflare Tunnel）運用、将来的に Cloud Run（`asia-northeast1`）へコード変更なしで移行可能な構成とする。
- API認証は環境別署名鍵による JWT API キーを利用し、`jti` 失効管理を行う。
- オリジン検証は `X-Origin-Verify` を用いる。
- ステージングは Cloudflare エッジ mTLS（クライアント証明書）でアクセス制限する。

### 技術スタック

**フロントエンド（WebApp）**
- React Router v8（Cloudflare公式テンプレート、Hono は不採用）
- Cloudflare Vite プラグインで SSR
- `cf` CLI（Cloudflare 統一CLI、Wrangler後継）で開発・ビルド・デプロイ（`cf dev` / `cf build` / `cf deploy`）
- Node.js **26**（LTS、2026年11月時点で残存サポート期間が最長）
- OGP動的生成：React Router のリソースルートで `satori` を実装
- `X-Origin-Verify` 付与：loader/action 内の `fetch()` 呼び出し時にヘッダーを付与
- メディアプレイヤー：ルートレイアウトに常駐させ、ページ遷移をまたいで継続再生（具体的なプレイヤーライブラリは実装フェーズで選定）
- 採用理由：OGP・SEO対応を優先しつつ Cloudflare Workers 上での実行を前提とするため。接着パッケージ（Hono連携）への依存を避け、公式サポート範囲内で完結させる。

**バックエンド（APIサーバー）**
- Spring Boot 4 / Spring Security（OAuth2 Resource Server構成）
- Java **25**（LTS、次回LTSの Java 29 は2027年9月予定のため、現時点で残存サポート期間が最長）
- 認証・認可：自社発行 JWT 形式 API キー検証 ＋ オリジン検証フィルター（`OncePerRequestFilter`）

**データベース**
- PostgreSQL **19**（2026年11月リリースの最新メジャーバージョン、サポート終了2031年11月）
- マイグレーション：Flyway（SQL手書き）
- バックアップ：週次フル＋日次差分を指定NASフォルダへ格納

> **バージョン選定方針**：Node.js / Java / PostgreSQL のいずれも、その時点で安定版として提供されている最新バージョンのうち、サポート残存期間が最長のものを採用する。

### ローカル開発環境（Dev Container）

- ホストOS：Windows 11 + WSL2（Ubuntu） + VS Code（Dev Containers拡張）
- **frontend / backend でコンテナを分離**する構成（将来のチーム開発を見据え、関心の分離を優先）。
- `frontend` と `backend` は同一の `docker-compose.yml` を参照するため、どちらの Dev Container を開いても `frontend` / `backend` / `db` の全サービスが起動する（`depends_on` で db → backend → frontend の起動順を制御）。
- `cf` CLI の認証情報は名前付きボリュームに永続化し、コンテナ再構築時の再ログインを不要にする。

```
.devcontainer/
├── docker-compose.yml        # frontend, backend, db の3サービスを共通定義
├── frontend/
│   └── devcontainer.json     # service: "frontend"、Node用拡張機能
└── backend/
    └── devcontainer.json     # service: "backend"、Java用拡張機能
```

| サービス | 役割 | 起動コマンド | ポート |
| :--- | :--- | :--- | :--- |
| `frontend` | React Router（Cloudflare Vite プラグイン、Node.js 26） | `cf dev` | `http://localhost:5173` |
| `backend` | Spring Boot API（Java 25、`@Profile("dev")`） | `./gradlew bootRun` | `http://localhost:8080` |
| `db` | PostgreSQL 19（永続ボリューム付き、起動時にFlyway自動適用） | Compose起動時に自動 | `db:5432` |

**シークレット管理**
- フロントエンド：`.dev.vars.example` をリポジトリにコミットし、各自 `.dev.vars` としてコピー。実値は共有パスワードマネージャー経由で配布。
- バックエンド：dev profileで起動時にJWT署名鍵を自動生成・インメモリ発行（開発用JWTは起動ログに出力）。

### 運用上の決定事項

1. **移行基準**（自宅サーバー → Cloud Run）：トラフィック量・コストは重視せず、「有料・商用サービスとしてローンチするか」が主トリガー。最終判断は裁量による。
2. **認証鍵運用**：デプロイ先のシークレット管理機能（Cloudflare Secrets等）を利用（`.env` は使わない）。ローテーションはスケジュールスクリプトで自動化。緊急失効の発動条件・実行方法は別途要設計。
3. **`X-Origin-Verify`**：`dev` / `stg` / `prod` で値を分離。配布・更新は各プラットフォームのSecrets機能経由の手動管理。ローテーションは年1回＋漏えい時即時更新。
4. **ステージングmTLS**：Cloudflareのクライアント証明書発行機能を利用（自己署名CAは避ける）。少人数利用を想定し、初期構築コストをかけてでも以降は自動更新される仕組みを優先。
5. **DB運用**：データは消失すると致命的な重要度。週次フルバックアップ＋日次差分バックアップを指定NASフォルダへ格納。マイグレーションはFlyway（SQL手書き）。
6. **ローカル開発標準**：`.env.example` をリポジトリに入れ、実値は共有パスワードマネージャー経由で配布。開発機スペックは特に規定しない。
7. **観測性**：アラート通知先はSlack。最優先で検知するのはサーバーダウン・不正アクセス兆候・アプリケーションエラー。ログ保持は基本3ヶ月、商用サービス化後は月次で前月分をNASへバックアップ。
8. **API契約**：外部開発者向け公開は招待制（申請対応）。レート制限は大まかでよい。バージョニングはURLパス方式（例: `/v1/...`）。

### 構築順序

1. Dev Container 環境構築（frontend / backend / db）
2. PostgreSQL スキーマ（Flyway DDL）作成
3. Spring Boot バックエンド実装
4. React Router（Cloudflare Vite プラグイン）フロントエンド実装
5. ステージング環境デプロイと mTLS 適用
