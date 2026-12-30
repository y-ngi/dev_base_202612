# dev_base_202612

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
