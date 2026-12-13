# コンテナ操作・運用

Docker Composeを使用し、プロジェクト単位でコンテナを操作する。各コマンドは原則としてプロジェクトルートで実行する。

## 基本操作

| 操作 | コマンド |
|---|---|
| 起動・作成 | `docker compose up -d` |
| 停止済みコンテナの起動 | `docker compose start` |
| 停止 | `docker compose stop` |
| 再起動 | `docker compose restart` |
| 停止・コンテナおよびネットワークの削除 | `docker compose down` |
| 再作成 | `docker compose up -d --force-recreate` |
| イメージのビルド | `docker compose build` |
| ビルド・起動 | `docker compose up -d --build` |
| キャッシュを使用しないビルド | `docker compose build --no-cache` |
| イメージの取得・更新 | `docker compose pull` |

`restart` は既存コンテナの再起動であり、Compose設定やコンテナへ渡す環境変数の変更は反映されない。

## 状態確認

| 操作 | コマンド |
|---|---|
| 稼働状態 | `docker compose ps` |
| 停止中を含む状態 | `docker compose ps -a` |
| Composeプロジェクト一覧 | `docker compose ls` |
| サービス一覧 | `docker compose config --services` |
| 設定の検証 | `docker compose config --quiet` |
| ログ表示 | `docker compose logs --tail=100` |
| ログのリアルタイム表示 | `docker compose logs -f` |
| コンテナのリソース使用状況 | `docker stats` |
| Dockerのディスク使用量 | `docker system df` |

`docker compose config` は環境変数の展開結果を含むことがある。機密情報を含む出力を外部へ共有しない。

## サービス単位の操作

以下ではサービス名 `app` を例とする。Managerは `manager`、MySQLは `db` 等、各プロジェクトで定義されたサービス名を使用する。

| 操作 | コマンド |
|---|---|
| 起動 | `docker compose up -d app` |
| 停止 | `docker compose stop app` |
| 再起動 | `docker compose restart app` |
| 再作成 | `docker compose up -d --force-recreate app` |
| ログ確認 | `docker compose logs -f app` |
| シェル接続 | `docker compose exec app bash` |
| コマンド実行 | `docker compose exec app <command>` |

`bash` が存在しないイメージでは `sh` を使用する。停止中のサービスで一時的にコマンドを実行する場合は `docker compose run --rm <service> <command>` を使用できる。依存サービスの自動起動が不要なら `--no-deps` を指定する。

## 更新手順

1. 稼働環境、変更内容、依存サービス、必要なバックアップを確認する。
2. ソースコードを更新する。
3. `.env.example` の追加項目を必要に応じて `.env` へ反映する。
4. 使用するイメージまたはDockerfileの変更に合わせて更新する。
5. 依存パッケージの更新、DBマイグレーション、成果物のビルド等を技術別手順に従って行う。
6. 状態・ログ・画面またはAPIの動作を確認する。

```bash
git pull --ff-only
# ビルド方式の場合
docker compose up -d --build
# イメージ取得方式の場合
# docker compose pull
# docker compose up -d
```

Goの `go run .` 方式では、ソースのみの変更時に既存のコンテナが再作成されない場合があるため、必要に応じて `docker compose restart manager` を実行する。

## データ管理・注意事項

- `.env`、永続データ、DBのバックアップを安全に保管する。
- `docker compose down` は通常、バインドマウント先のデータを削除しない。
- `docker compose down -v` は対象の名前付き・匿名ボリュームを削除するため、通常の停止操作として使用しない。
- `docker system prune` 等は他プロジェクトにも影響するため、削除対象を確認し、安易に実行しない。
- 稼働中のMySQLデータディレクトリを単純にコピーするだけでは、一貫性のあるバックアップを保証できない。[MySQLのバックアップ](mysql.md#バックアップ・復元) を参照すること。

---

[組織READMEに戻る](../profile/README.md)
