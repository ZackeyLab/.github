# 初回環境構築

新規の環境にプロジェクトを導入する際の共通手順を定める。各コマンドは、特に指定のない限りホスト側のプロジェクトルートで実行する。

## 1. 事前準備

- Git
- Docker Engine（またはDocker Desktop）
- Docker Compose v2
- 必要なネットワーク接続およびポートの確保

```bash
git --version
docker --version
docker compose version
docker info
```

ホストOSおよびCPUアーキテクチャに対応したイメージを使用する。Dockerを操作するユーザーには必要な権限を付与する。

## 2. リポジトリの取得

```bash
git clone <repository-url>
cd <repository-name>
```

各リポジトリのREADMEを参照し、使用技術、依存システム、ポート、環境変数を確認する。

## 3. 環境変数ファイルの作成

`.env` が存在しない場合のみ、以下を実行する。

```bash
cp -n .env.example .env
```

使用する環境に応じて `.env` を編集する。

- プロジェクト名、バインドIP、公開ポート、再起動ポリシー
- データベースや管理APIの接続情報
- パスワード、APIキー等の機密情報
- 開発・本番の実行モード

本番専用のひな形が存在するプロジェクトでは、そのファイルを使用してもよい。既存の `.env` は上書きしない。

詳細は [環境変数ファイル（.env）](environment.md) を参照すること。

## 4. 依存システムの準備

依存関係を確認し、接続先のシステムを先に起動する。

| システム | 事前準備 |
|---|---|
| DatabaseServer | MySQLの管理者パスワードを設定する。 |
| Manager | APIキーを生成し、必要なホスト設定を行う。 |
| App | 使用するDBとユーザーを作成し、必要なManagerのURL・APIキーを設定する。 |
| Page / Server | 各リポジトリの固有要件に従う。 |

各システムが独立して起動できる場合は不要な依存関係を設けない。

## 5. コンテナの構築・起動

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

`image` のみを使用するプロジェクトは `docker compose up -d` でも起動できる。

## 6. 技術別の初期化

起動後は、使用技術に応じた初回手順を実施する。依存パッケージの取得、DB初期化等が必要な場合、コンテナが起動しただけでは利用可能とは限らない。

| 使用技術 | 参照先 |
|---|---|
| Laravel | [Laravelの初回構築](laravel.md#初回構築) |
| Go / Gin | [Goの初回構築](go.md#初回構築) |
| MySQL / phpMyAdmin | [MySQLの初回構築](mysql.md#初回構築) |

## 7. 動作確認

```bash
docker compose ps
docker compose logs --tail=100
```

- Webアプリ：設定したURLへのアクセスおよびログインを確認する。
- Manager：ヘルスチェックおよび認証付きAPIを確認する。
- DatabaseServer：DBへの接続と対象ユーザーの権限を確認する。
- 本番環境：公開範囲、デバッグ設定、永続データの保存先を確認する。

以降の作業は [開発時の操作](development.md) および [コンテナ操作・運用](operation.md) を参照すること。

---

[組織READMEに戻る](../profile/README.md)
