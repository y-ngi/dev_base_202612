# dev_base_202612

複数のプロジェクトで使い回せる開発ベースです。共通の開発・ドキュメンテーションルールと開発環境を提供し、業務仕様や追加の手順は各プロジェクトで決めます。

## 共通の開発ルール

- **Issueで合意してから着手する。** Issueはテンプレートから起票し、目的・変更範囲・受け入れ条件を明記します。検討経緯と判断理由はIssueに残します。ドキュメントの作成・更新も、方向性に合意してから行います。
- **合意ポイントごとに、決められた人が合意を残す。** 要件・設計・受け入れ・リリースは、プロダクトオーナーやレビュアーなど決められた役割の人が `承認:` コメントで合意を残します。役割と担当者は [docs/operations/team.md](docs/operations/team.md) に書きます。
- **作業ブランチを切る。** 通常の開発・バグ修正は `develop` から `feature/issue<番号>-<英語要約>` を切り、`develop` 宛てにPRを出します。本番の緊急修正は `main` から `hotfix/issue<番号>-<英語要約>` を切って `main` 宛てにPRを出し、マージ後は同じ修正を `develop` 宛てのPRで必ず取り込みます。
- **変更内容はSPECまたはIssueで合意する。** 業務ルールの構造やDBスキーマの変更など、[開発ルール](docs/operations/development-rules.md)の4.2節の条件に該当する場合に変更仕様書（SPEC）を作ります。期限・上限などの値だけを変える場合は、他の作成条件に該当しなければIssueで合意します。機能単位の仕様書は作らず、現在の仕様はコード・テストと継続して保守する文書で管理します。
- **設計ファーストで進める。** 業務ルールはドメイン定義書、DBスキーマはDBML、APIはOpenAPIなどで変更内容を先に設計します。実装・テストで見直しが必要になったら設計に戻り、同じPRで設計・実装・テストを揃えます。
- **振る舞いが変わる場合は、TDDで実装する。** 受け入れ条件をテストにし、実装前に失敗することを確認してから、実装して通します。バグ修正は再現テストから始めます。振る舞いを変えないリファクタリングや、文書・設定・CI・依存関係の変更は対象外ですが、既存のテストは通し続けます。
- **PRでレビューと検証を行う。** PRテンプレートに沿って関連Issue・要件ID・検証結果を記載し、人が差分を確認して必要なCIが通ってから、Squash mergeします（`develop` を `epic/` ブランチへ取り込むときだけMerge commit）。`main`・`develop` へ直接pushしません。

要求を受けてからリリースするまでの作業の順番は、[作業の進め方ガイド](docs/operations/work-process.md)にまとめています。初めて参加する人は、ここから読んでください。このリポジトリを使い始めるときは、最初に初期化（新規開発か継続開発かを決め、システム全体の要件と設計がそろっているかを確かめる。ガイドの1章）を行います。

詳細は[開発ルール](docs/operations/development-rules.md)、ブランチ運用・リリース手順は[コントリビューションガイド](CONTRIBUTING.md)、文書の形式・置き場は[ドキュメント格納ルール](docs/README.md)を参照してください。

この開発ベースが想定する環境構成・技術スタック・運用（標準構成）は、[システムアーキテクチャ仕様](docs/architecture/system-architecture.md)から参照できます。各プロジェクトは、このリポジトリを使い始めるときに標準構成を引き継ぎ、必要な部分を変更します。

AI が Issue や PR を作るときも同じテンプレートを使います。手順は [AGENTS.md](AGENTS.md) を参照してください。AI に開発の作業を頼むときは、「#20 を進めて」のように普通に指示すれば、スキル `dev-flow` が今の工程を判断して進めます（[作業の進め方ガイド](docs/operations/work-process.md)の6章）。

## AI エージェント用の実行環境

AI エージェントがコマンドを実行する環境には、アプリケーションの開発環境（Dev Container）とは別に Node.js と Python を用意します。以下は Ubuntu / WSL の Bash での手順です。Dev Container 内で必要なツールは、コンテナ側で別途設定してください。

### Node.js

[nvm](https://github.com/nvm-sh/nvm) を使用すると、ユーザー単位で Node.js のバージョンを切り替えられます。

まず、Node.js の実行に必要なライブラリを用意します。

```bash
sudo apt update
sudo apt install libatomic1
```

次に、nvm と Node.js をインストールします。

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
source ~/.bashrc
command -v nvm

nvm install --lts
node --version
npm --version
```

別のバージョンが必要な場合は、例えば `nvm install 24` でインストールし、`nvm use 24` で現在のシェルに適用します。プロジェクトに `.nvmrc` がある場合は、そのディレクトリで `nvm install` または `nvm use` を実行して指定バージョンを利用できます。

### Python

[uv](https://docs.astral.sh/uv/) を使用すると、Python のバージョン切り替えと仮想環境の管理をまとめて行えます。

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version

uv python install 3.15
```

Python パッケージが必要な作業では、システム全体にインストールせず、作業用の仮想環境を使います。

```bash
uv venv --python 3.15
uv pip install <パッケージ名>
uv run python --version
```

別のバージョンが必要な場合は、例えば `uv python install 3.13` でインストールし、`uv venv --python 3.13` で仮想環境を作り直します。プロジェクトで使うバージョンを固定するには、`uv python pin 3.12` を実行して `.python-version` に記録します。
