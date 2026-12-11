# コンテナ構成ファイル（Docker）

Docker Composeを使用し、プロジェクト単位でコンテナの構築・起動・停止を管理する。

## ファイル構成

| ファイル名 | 用途 | Git管理 |
|---|---|---|
| `compose.yaml` | コンテナ構成の定義 | 対象 |
| `docker/Dockerfile` | イメージの構築 | 対象 |
| `.dockerignore` | ビルド対象外ファイルの定義 | 対象 |

## Docker Composeの管理規則

- 開発環境と本番環境で構成ファイルを共通化する。
- 環境によって異なる設定値は `.env` で管理する。
- 環境に依存しない設定値は構成ファイルに直接記述する。
- `name` および `container_name` は原則として指定しない。
- `networks` は原則として定義せず、デフォルトネットワークを使用する。別プロジェクトとの共有が必要な場合は例外とする。
- サービス名は `app`、`page`、`db`、`manager` など、簡潔な英小文字とする。
- コンテナの構築には `image` または `build` を使用する。
- 永続データは原則として `volumes` によるバインドマウントで管理する。
- 環境変数は可能な限り `.env` に切り出し、`env_file` または `environment` で必要な値をコンテナに渡す。
- 再起動ポリシーは環境変数 `RESTART_POLICY` で管理する。開発環境は `no`、本番環境は `unless-stopped` とする。

## 記述例（compose.yaml）

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
    restart: "${RESTART_POLICY}"
    ports:
      - "${APP_PORT}:80"
    volumes:
      - ./src:/var/www/html
    env_file:
      - .env
```

---

[組織READMEに戻る](../profile/README.md)
