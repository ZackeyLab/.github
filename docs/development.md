# 開発時の操作

初回環境構築が完了したプロジェクトに対する日常的な開発手順を定める。

## 1. 開発開始

```bash
cd <repository-name>
git status
docker compose up -d
docker compose ps
```

必要に応じて変更をコミットまたは退避した上で、最新のソースコードを取得する。

```bash
git pull --ff-only
```

## 2. ソースコードの編集

ホスト側でソースコードを編集する。バインドマウントを使用するプロジェクトでは、編集内容がコンテナ内のファイルに反映される。

ただし、実行中のプロセスやビルド済みの成果物には変更が自動反映されない場合がある。使用技術に合わせて再読み込み、ビルド、再起動等を行う。

| 変更内容 | 必要な操作 |
|---|---|
| LaravelのPHP・Blade | 画面を再読み込み。必要に応じてキャッシュをクリアする。 |
| CSS・JavaScript | Viteによる監視またはビルドを実行する。 |
| Goソースコード | `go run .` 方式の場合はManagerを再起動する。 |
| `.env` | `docker compose up -d` で反映する。必要に応じて強制再作成する。 |
| `compose.yaml` | `docker compose up -d` で反映する。 |
| `Dockerfile` | `docker compose up -d --build` で再構築する。 |
| 依存パッケージの定義 | 各技術のパッケージ管理コマンドを実行する。 |
| マイグレーション | 対象DBを確認し、マイグレーションを実行する。 |

## 3. 技術別の開発操作

- [Laravel：依存パッケージ・Vite・Artisan・テスト](laravel.md#開発時の操作)
- [Go：依存パッケージ・整形・テスト](go.md#開発時の操作)
- [MySQL：DB・ユーザー・バックアップ](mysql.md)

実行環境やデータベースが開発用であることを確認する。破壊的な初期化やテストを本番データベースに対して実行しない。

## 4. 動作確認・変更の記録

```bash
git status
git diff
docker compose logs --tail=100
```

テストや画面・APIの動作確認を行い、実装とREADMEの個別仕様が一致していることを確認する。

```bash
git add <変更対象ファイル>
git diff --cached
git commit -m "変更内容"
git push
```

機密情報、`.env`、実データ等をコミットしない。

## 5. 開発終了

```bash
docker compose stop
```

コンテナが不要な場合は `docker compose down` を使用する。別プロジェクトの共有基盤を停止する前に、利用中のシステムがないことを確認する。

---

[組織READMEに戻る](../profile/README.md)
