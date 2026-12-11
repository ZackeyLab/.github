# 環境構築・実行手順

各プロジェクトはDocker Composeを使用して実行する。

以下は共通の基本手順とする。アプリケーション固有の環境構築、設定、初期化処理については、各リポジトリのREADMEを参照すること。

## 事前準備

- Git
- Docker
- Docker Compose

## リポジトリの取得

対象となるリポジトリを取得し、プロジェクトのルートディレクトリへ移動する。

```bash
git clone <repository-url>
cd <repository-name>
```

## 開発環境

初回の環境構築時に開発環境用の設定ファイルを適用する。

```bash
cp .env.example .env
```

必要な環境変数を設定し、個別READMEに従って必要な準備を行った上で、コンテナを構築・起動する。

```bash
docker compose up -d --build
```

## 本番環境

初回の環境構築時に本番環境用の設定ファイルを適用する。

```bash
cp .env.production .env
```

接続情報や機密情報を設定し、個別READMEに従って必要な準備を行った上で、コンテナを構築・起動する。

```bash
docker compose up -d --build
```

既存の `.env` がある場合は上書きせず、必要に応じてバックアップして設定差分を反映する。コンテナ起動前後の個別手順は各プロジェクトのREADMEに従う。

環境変数の共通項目については [環境変数ファイル（.env）](environment.md) を参照する。

## 共通操作

| 操作 | コマンド |
|---|---|
| 起動 | `docker compose up -d` |
| 停止 | `docker compose stop` |
| 再起動 | `docker compose restart` |
| コンテナ・ネットワークの停止・削除 | `docker compose down` |
| 再構築・起動 | `docker compose up -d --build` |
| 稼働状況の確認 | `docker compose ps` |
| ログの確認 | `docker compose logs -f` |

環境変数やComposeの設定を変更した場合は、単なる `restart` では変更が反映されないため、`docker compose up -d` で必要なコンテナを再作成する。

## 個別設定

以下の項目は各プロジェクトのREADMEに記載する。

- アプリケーション固有の環境変数
- パッケージのインストール手順
- データベースの初期化手順
- アプリケーション固有の実行手順
- 更新およびメンテナンス手順

---

[組織READMEに戻る](../profile/README.md)
