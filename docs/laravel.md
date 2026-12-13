# Laravel 共通作業手順

Laravelアプリケーションで共通して使用する初期化・開発・運用手順を定める。

サービス名は `app` とする。現在のLaravel系リポジトリではプロジェクトルートを `/var/www/html` へバインドマウントしている。

## 初回構築

[初回環境構築](setup.md) に従って `.env` を設定し、DatabaseServerに対象データベースおよび接続ユーザーを作成する。

### 1. DB接続の設定

| 項目 | 設定内容 |
|---|---|
| `DB_CONNECTION` | `mysql` |
| `DB_HOST` | コンテナから到達可能なDBホスト |
| `DB_PORT` | 通常 `3306` |
| `DB_DATABASE` | プロジェクト固有のDB名 |
| `DB_USERNAME` | アプリケーション専用ユーザー |
| `DB_PASSWORD` | 接続パスワード |

別Composeプロジェクトへの接続方法は [MySQL](mysql.md#アプリケーションからの接続) を参照すること。初期管理者の設定が存在する場合は、その認証情報も設定する。

### 2. コンテナ起動・依存パッケージ取得

```bash
docker compose up -d --build
```

開発環境：

```bash
docker compose exec app composer install
```

本番環境：

```bash
docker compose exec app composer install --no-dev --optimize-autoloader
```

### 3. アプリケーションキーの生成

`APP_KEY` が未設定の新規環境でのみ実行する。

```bash
docker compose exec app php artisan key:generate --force
docker compose up -d --force-recreate
```

現在のCompose構成では `.env` を `env_file` で読み込むため、キー生成後にコンテナを再作成する。既存環境のキーを再生成すると暗号化データやセッションに影響するため実行しない。

### 4. フロントエンドのビルド

```bash
docker compose exec app npm ci
docker compose exec app npm run build
```

`npm ci` にはロックファイルが必要である。

### 5. データベースの初期化

新規環境で必要なマイグレーションおよび初期データの登録を実行する。Seederの処理内容を事前に確認する。

開発環境：

```bash
docker compose exec app php artisan migrate --seed
```

本番環境：

```bash
docker compose exec app php artisan migrate --seed --force
```

初回以降は原則として `--seed` を付与しない。特定のSeederの実行は各プロジェクトの要件に従う。

### 6. ストレージ・権限の設定

必要な場合のみ、Apacheの実行ユーザーが `storage` と `bootstrap/cache` に書き込めるように設定する。

```bash
docker compose exec app chown -R www-data:www-data storage bootstrap/cache
docker compose exec app chmod -R ug+rwX storage bootstrap/cache
```

バインドマウントを使用している場合はホスト側の所有権も変更される。開発ユーザーの編集権限を損なわないように必要な範囲に限定し、必要に応じてグループ権限等で調整する。

公開ストレージを使用する場合のみ：

```bash
docker compose exec app php artisan storage:link
```

### 7. 本番環境の最適化

本番環境では `APP_ENV=production`、`APP_DEBUG=false` とし、必要な設定およびDB初期化後に実行する。

```bash
docker compose exec --user www-data app php artisan optimize
```

`APP_URL` に設定したURLにアクセスし、画面や初期管理者のログインを確認する。

## 開発時の操作

### Composer・npm

| 操作 | コマンド |
|---|---|
| PHP依存パッケージ取得 | `docker compose exec app composer install` |
| PHPパッケージ追加 | `docker compose exec app composer require <package>` |
| PHPパッケージ更新 | `docker compose exec app composer update <package>` |
| npm依存パッケージ取得 | `docker compose exec app npm ci` |
| npmパッケージ追加 | `docker compose exec app npm install <package>` |
| フロントエンドビルド | `docker compose exec app npm run build` |
| フロントエンド監視 | `docker compose exec app npm run build -- --watch` |

Viteの開発サーバーを使用する場合は `docker compose exec app npm run dev -- --host 0.0.0.0` を実行する。ただし、現行のComposeでは5173番がホストに公開されていない。利用するには開発用Compose設定等で5173番を必要な範囲に公開し、HMR接続先を設定する。通常はビルドまたは監視ビルドを使用する。

### Artisan

| 操作 | コマンド |
|---|---|
| Artisanコマンド一覧 | `docker compose exec app php artisan list` |
| ルート一覧 | `docker compose exec app php artisan route:list` |
| モデル作成 | `docker compose exec app php artisan make:model <Name>` |
| コントローラー作成 | `docker compose exec app php artisan make:controller <Name>` |
| マイグレーション作成 | `docker compose exec app php artisan make:migration <name>` |
| マイグレーション | `docker compose exec app php artisan migrate` |
| マイグレーション状態 | `docker compose exec app php artisan migrate:status` |
| Seeder実行 | `docker compose exec app php artisan db:seed --class=<Seeder>` |
| 設定キャッシュ削除 | `docker compose exec app php artisan config:clear` |
| 最適化キャッシュ削除 | `docker compose exec app php artisan optimize:clear` |
| テスト | `docker compose exec app php artisan test` |

テスト用DBを別途用意するか、テスト用のSQLite等を使用し、実際の接続先を確認する。`migrate:fresh`、`migrate:refresh`、`db:wipe` 等のデータ削除を伴うコマンドは、本番DBでは使用しない。

## 更新・本番運用

一般的な更新時は、メンテナンス方法とバックアップを確認した上で、必要な処理を実施する。

```bash
docker compose exec app composer install --no-dev --optimize-autoloader
docker compose exec app npm ci
docker compose exec app npm run build
docker compose exec --user www-data app php artisan config:clear
docker compose exec --user www-data app php artisan migrate --force
docker compose exec --user www-data app php artisan optimize
```

`.env` を変更した場合はコンテナを再作成する。キューワーカー等の常駐プロセスを使用する場合は、各プロジェクトの手順に従って更新する。

---

[組織READMEに戻る](../profile/README.md)
