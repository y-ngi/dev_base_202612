# システムアーキテクチャ仕様

## 概要
この開発ベースが想定する標準構成として、環境区分（dev / stg / prod）、技術スタック、ローカル開発環境、ステージング・本番環境の構成を定めます。各プロジェクトは、このリポジトリを使い始めるときに標準構成を引き継ぎ、必要な部分を変更します。
`dev` / `stg` / `prod` 各環境の詳細構成図は [system-architecture.drawio](./system-architecture.drawio)（同名ファイル内にシート `dev` / `stg` / `prod` として格納）を参照してください。
すべての API に共通するルールは [API の共通方針](./api-policy.md)、運用上の決定事項は [運用設計](../operations/operations-design.md) を参照してください。

## 関連Issue

- #1（議論の詳細・検討経緯はこちらを参照）
- #16（標準構成としての整理と、文書の振り分け）

## 仕様

### 環境区分
以下を採用します。

- 環境区分は `dev` / `stg` / `prod` の3区分とする。
- `dev` は Windows + WSL2 + VSCode の Dev Container（Docker Compose）で構築する。
- `stg` / `prod` は Cloudflare Workers をWebフロントとし、APIは当面自宅サーバー（Cloudflare Tunnel）運用、将来的に Cloud Run（`asia-northeast1`）へコード変更なしで移行可能な構成とする。移行の基準は [運用設計](../operations/operations-design.md) に定める。
- API認証は環境別署名鍵による JWT API キーを利用し、`jti` 失効管理を行う。オリジン検証は `X-Origin-Verify` を用いる。詳しくは [API の共通方針](./api-policy.md) に定める。
- ステージングは Cloudflare エッジ mTLS（クライアント証明書）に加え、Basic認証も二重でかけてアクセス制限する。

### 技術スタック

**フロントエンド（WebApp）**

- React Router v8（Cloudflare公式テンプレート、Hono は不採用）
- Cloudflare Vite プラグインで SSR
- `cf` CLI（Cloudflare 統一CLI、Wrangler後継）で開発・ビルド・デプロイ（`cf dev` / `cf build` / `cf deploy`）
- Node.js **26**（LTS、2026年11月時点で残存サポート期間が最長）
- OGP動的生成：React Router のリソースルートで `satori` を実装
- `X-Origin-Verify` 付与：loader/action 内の `fetch()` 呼び出し時にヘッダーを付与
- 採用理由：OGP・SEO対応を優先しつつ Cloudflare Workers 上での実行を前提とするため。接着パッケージ（Hono連携）への依存を避け、公式サポート範囲内で完結させる。

**バックエンド（APIサーバー）**

- Spring Boot 4 / Spring Security（OAuth2 Resource Server構成）
- Java **25**（LTS、次回LTSの Java 29 は2027年9月予定のため、現時点で残存サポート期間が最長）
- 認証・認可：自社発行 JWT 形式 API キー検証 ＋ オリジン検証フィルター（`OncePerRequestFilter`）。方針は [API の共通方針](./api-policy.md) に定める。

**データベース**

- PostgreSQL **18**（サポート終了2030年11月。19は2026年11月リリース直後で安定性が未検証のため、採用は見送り）
- マイグレーション：Flyway（SQL手書き）
- バックアップ：週次フル＋日次差分を指定NASフォルダへ格納（運用は [運用設計](../operations/operations-design.md) に定める）

**メール送信**

- `dev` / `stg`：Mailpit（SMTPを受信して捕捉するだけのテスト用メールサーバー、実配送は行わない）
- `prod`：SendGrid（実配送）
- Spring Boot（Spring Mail）からは環境（プロファイル）ごとに接続先SMTPサーバーのみ切り替える。アプリケーションコードの変更は発生しない。

> **バージョン選定方針**：Node.js / Java / PostgreSQL のいずれも、その時点で安定版として提供されている最新バージョンのうち、サポート残存期間が最長のものを採用する。ただし、リリース直後（概ね数ヶ月以内）で安定性が実績として確認できないバージョンは見送り、1つ前の安定版を採用する（例：PostgreSQL 19はリリース直後のためPostgreSQL 18を採用）。

### ローカル開発環境（Dev Container）

- ホストOS：Windows 11 + WSL2（Ubuntu） + VS Code（Dev Containers拡張）
- **frontend / backend でコンテナを分離**する構成（将来のチーム開発を見据え、関心の分離を優先）。
- `frontend` と `backend` は同一の `docker-compose.yml` を参照するため、どちらの Dev Container を開いても `frontend` / `backend` / `db` の全サービスが起動する（`depends_on` で db → backend → frontend の起動順を制御）。
- `cf` CLI の認証情報は名前付きボリュームに永続化し、コンテナ再構築時の再ログインを不要にする。

```
.devcontainer/
├── docker-compose.yml        # frontend, backend, db, mailpit の4サービスを共通定義
├── frontend/
│   └── devcontainer.json     # service: "frontend"、Node用拡張機能
└── backend/
    └── devcontainer.json     # service: "backend"、Java用拡張機能
```

| サービス | 役割 | 起動コマンド | ポート |
| :--- | :--- | :--- | :--- |
| `frontend` | React Router（Cloudflare Vite プラグイン、Node.js 26） | `cf dev` | `http://localhost:5173` |
| `backend` | Spring Boot API（Java 25、`@Profile("dev")`） | `./gradlew bootRun` | `http://localhost:8080` |
| `db` | PostgreSQL 18（永続ボリューム付き、起動時にFlyway自動適用） | Compose起動時に自動 | `db:5432` |
| `mailpit` | テスト用SMTPサーバー（送受信したメールをWeb UIで確認） | Compose起動時に自動 | SMTP: `mailpit:1025`、Web UI: `http://localhost:8025` |

- `backend`（Spring Boot）は dev profile で SMTPホストを `mailpit` / ポート `1025` に設定し、送信したメールは実際には配送されず `mailpit` が捕捉する。開発者はブラウザで `http://localhost:8025` を開いて送受信内容を確認する。

**シークレット管理**

- フロントエンド：`.dev.vars.example` をリポジトリにコミットし、各自 `.dev.vars` としてコピー。実値は共有パスワードマネージャー経由で配布。
- バックエンド：dev profileで起動時にJWT署名鍵を自動生成・インメモリ発行（開発用JWTは起動ログに出力）。

### ステージング／本番環境（stg / prod）

`dev` で確定した技術スタック（React Router / Spring Boot / PostgreSQL）をそのまま踏襲する。`stg` と `prod` の構成は基本的に同一とし、**差分はメール送信サーバーとアクセス制限のみ**とする。

| 項目 | `stg` | `prod` |
| :--- | :--- | :--- |
| Web | Cloudflare Workers | Cloudflare Workers |
| API | 自宅サーバー（Cloudflare Tunnel）／将来 Cloud Run | 自宅サーバー（Cloudflare Tunnel）／将来 Cloud Run |
| DB | PostgreSQL 18 | PostgreSQL 18 |
| **メール送信** | **Mailpit**（自宅サーバー側 Docker Compose にコンテナを追加し、Spring Boot（stgプロファイル）から SMTP接続。実配送は行わず、送信内容の確認のみ） | **SendGrid**（実配送、APIキーはデプロイ先のシークレット管理機能で保管） |
| **アクセス制限** | **Cloudflare エッジ mTLS（クライアント証明書）＋ Basic認証の二重**。Basic認証は Cloudflare Workers（Web）側のミドルウェアで実装し、API（自宅サーバー）側は既存の mTLS 単独で保護する | Cloudflare WAF（レート制限・ボット対策） |
| API認証 | 環境別署名鍵による JWT API キー（`jti` 失効管理） | 環境別署名鍵による JWT API キー（`jti` 失効管理） |
| オリジン検証 | `X-Origin-Verify`（stg専用値） | `X-Origin-Verify`（prod専用値） |

- Spring Boot（Spring Mail）は `stg` / `prod` ともに同じ送信コードを使い、プロファイルごとに SMTP接続先（ホスト・ポート・認証情報）のみ切り替える。
- `stg` 環境の Mailpit は社内確認用途のみのため、外部からの直接アクセスは想定しない（既存の自宅サーバー内ネットワークに閉じる）。

**自宅サーバー（API/DB基盤）の構成**

- 自宅サーバー上のコンテナは [Coolify](https://coolify.io/) でホスティング・デプロイ管理する（`backend` / `db` / `cloudflared` / Mailpitコンテナ〈`stg`のみ〉）。
- `cloudflared`（Cloudflare Tunnel接続用コンテナ）を自宅サーバー側に常駐させ、Cloudflare Workers からのリクエストをアウトバウンド接続経由で `backend` へ中継する。
- コンテナ間通信は役割ごとに専用の Docker ネットワークを構築して分離する（例：`tunnel-net`＝`cloudflared`↔`backend`、`db-net`＝`backend`↔`db`、`mail-net`＝`backend`↔Mailpit〈`stg`のみ〉）。`backend` はこれら複数のネットワークに参加するマルチホーム構成とする。
