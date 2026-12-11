
## 7. 実行手順

各プロジェクトはDocker Composeを使用して実行する。

以下は全プロジェクトに共通する基本的な実行手順とする。
アプリケーション固有の設定や初期化処理については、
各リポジトリのREADMEを参照すること。

### 事前準備

- Git
- Docker
- Docker Compose

### リポジトリの取得

対象となるリポジトリを取得し、
プロジェクトのルートディレクトリへ移動する。

```bash
git clone <repository-url>
cd <repository-name>
```

### 開発環境

初回の環境構築時に、開発環境用の環境変数ファイルを適用する。

```bash
cp .env.example .env
```

必要な環境変数を設定した後、コンテナを構築・起動する。

```bash
docker compose up -d --build
```

### 本番環境

初回の環境構築時に、本番環境用の環境変数ファイルを適用する。

```bash
cp .env.production .env
```

本番環境の接続情報や機密情報を設定した後、
コンテナを構築・起動する。

```bash
docker compose up -d --build
```

既存の `.env` が存在する場合は、
設定値を上書きしないよう注意すること。

### 共通操作

| 操作 | コマンド |
|---|---|
| 起動 | `docker compose up -d` |
| 停止 | `docker compose stop` |
| 再起動 | `docker compose restart` |
| 停止・削除 | `docker compose down` |
| 再構築 | `docker compose up -d --build` |
| 稼働状況の確認 | `docker compose ps` |
| ログの確認 | `docker compose logs -f` |

### 個別設定

以下の項目については、各プロジェクトのREADMEに記載する。

- アプリケーション固有の環境変数
- パッケージのインストール手順
- データベースの初期化手順
- アプリケーションの実行手順
- 更新およびメンテナンス手順
