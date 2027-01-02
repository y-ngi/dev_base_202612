# ローカル開発環境（Dev Container）構築手順

## 概要
`docs/architecture/system-architecture.md` で定めたローカル開発環境（Dev Container frontend/backend分離構成）を、再現性確保のためスクリプトではなく手作業で構築する手順を定めます。

## 関連Issue

- #1（議論の詳細・検討経緯はこちらを参照）

## 仕様

### 前提条件

- Windows 11 + WSL2（Ubuntu）
- Docker Desktop（WSL2 バックエンド有効化済み）
- Visual Studio Code ＋ 拡張機能「Dev Containers」（`ms-vscode-remote.remote-containers`）
- Git

### 手順

1. **リポジトリの取得**
   - WSL2側（Ubuntu）のファイルシステム上（例：`~/work/`配下）にリポジトリをクローンする。Windows側（`/mnt/c/...`）には置かない（I/O性能劣化・パーミッション不整合を避けるため）。

2. **`.devcontainer` 構成ファイルの作成**
   - リポジトリ直下に以下の構成でファイルを手作業で作成する。

     ```
     .devcontainer/
     ├── docker-compose.yml        # frontend, backend, db, mailpit の4サービスを共通定義
     ├── frontend/
     │   └── devcontainer.json     # service: "frontend"
     └── backend/
         └── devcontainer.json     # service: "backend"
     ```

   - `docker-compose.yml`

     ```yaml
     services:
       frontend:
         image: node:26
         volumes:
           - ..:/workspace:cached
           - cf-cli-data:/root/.config
         working_dir: /workspace/frontend
         command: sleep infinity
         ports:
           - "5173:5173"
         depends_on:
           - backend

       backend:
         image: eclipse-temurin:25-jdk
         volumes:
           - ..:/workspace:cached
         working_dir: /workspace/backend
         command: sleep infinity
         ports:
           - "8080:8080"
         depends_on:
           - db

       db:
         image: postgres:18
         restart: unless-stopped
         environment:
           POSTGRES_USER: app
           POSTGRES_PASSWORD: app
           POSTGRES_DB: app_dev
         volumes:
           - db-data:/var/lib/postgresql/data
         ports:
           - "5432:5432"

       mailpit:
         image: axllent/mailpit:latest
         restart: unless-stopped
         ports:
           - "8025:8025"
           - "1025:1025"

     volumes:
       db-data:
       cf-cli-data:
     ```

     - `cf-cli-data` ボリュームに `cf` CLI（Cloudflare統一CLI）の認証情報を永続化し、コンテナ再構築時の再ログインを不要にする。
     - `frontend` / `backend` はアプリ実装前のため `sleep infinity` でコンテナを待機させ、起動後にVS Code経由でシェル操作する。アプリ実装（Spring Boot / React Router プロジェクト雛形）投入後は、必要に応じて専用Dockerfileへの切り替えを検討する。

   - `frontend/devcontainer.json`

     ```json
     {
       "name": "frontend",
       "dockerComposeFile": "../docker-compose.yml",
       "service": "frontend",
       "workspaceFolder": "/workspace/frontend",
       "shutdownAction": "stopCompose",
       "customizations": {
         "vscode": {
           "extensions": [
             "dbaeumer.vscode-eslint",
             "esbenp.prettier-vscode"
           ]
         }
       }
     }
     ```

   - `backend/devcontainer.json`

     ```json
     {
       "name": "backend",
       "dockerComposeFile": "../docker-compose.yml",
       "service": "backend",
       "workspaceFolder": "/workspace/backend",
       "shutdownAction": "stopCompose",
       "customizations": {
         "vscode": {
           "extensions": [
             "vscjava.vscode-java-pack",
             "vmware.vscode-spring-boot"
           ]
         }
       }
     }
     ```

3. **フロントエンド用シークレットファイルの準備**
   - `frontend/.dev.vars.example` をリポジトリにコミットし、各自 `frontend/.dev.vars` としてコピーする（まだ `frontend/` 実装がない段階ではこの手順はスキップし、フロントエンド実装時に実施する）。
   - 実値は共有パスワードマネージャー経由で取得して設定する。`.dev.vars` はコミットしない。

4. **Dev Container の起動（frontend）**
   1. VS Code でリポジトリのルートフォルダを開く。
   2. コマンドパレット（`Ctrl+Shift+P`）→ `Dev Containers: Reopen in Container` を実行し、`frontend` を選択する。
   3. 初回はイメージ取得・コンテナ起動のため時間がかかる。起動完了後、統合ターミナルが `frontend` コンテナ内のシェルになっていることを確認する。
   4. `node --version` を実行し、Node.js 26系であることを確認する。

5. **Dev Container の起動（backend）**
   1. 別のVS Codeウィンドウでリポジトリのルートフォルダを開く。
   2. 同様に `Dev Containers: Reopen in Container` を実行し、今度は `backend` を選択する。
   3. 起動後、統合ターミナルで `java -version` を実行し、Java 25系であることを確認する。
   - frontend/backend どちらのコンテナを開いても、同一の `docker-compose.yml` を参照するため `db` / `mailpit` を含む全サービスが起動する。

6. **周辺サービスの起動確認**
   - `docker compose -f .devcontainer/docker-compose.yml ps` を実行し、`frontend` / `backend` / `db` / `mailpit` の4サービスが `running` 状態であることを確認する。
   - DB接続確認：`backend` コンテナ内から `psql -h db -U app -d app_dev` で接続できることを確認する（パスワード `app`）。
   - Mailpit確認：ホストのブラウザで `http://localhost:8025` を開き、Mailpit のWeb UIが表示されることを確認する。

7. **後続手順との関係**
   - 本手順は、標準構成（`docs/architecture/system-architecture.md`）のうち、ローカル開発環境（Dev Container）の構築にあたる。
   - PostgreSQL スキーマ作成以降（`backend` コンテナ上でのSpring Bootプロジェクト作成・Flywayマイグレーション追加など）は、各プロジェクトで別途手順を整備する。構築の進み具合は #1 で管理する。
