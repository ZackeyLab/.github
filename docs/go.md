# Go / Gin 共通作業手順

GoおよびGinを使用するManager系プロジェクトの共通手順を定める。

サービス名は `manager` とする。現行の標準構成は内部ポート8080、プロジェクトルートを `/app` にバインドマウントし、`go run .` で起動する方式である。

## 初回構築

### 1. 環境変数の設定

[初回環境構築](setup.md) に従って `.env` を作成する。

| 環境変数 | 開発環境 | 本番環境 |
|---|---|---|
| `GIN_MODE` | `debug` | `release` |
| `MANAGER_PORT` | 割当ポート | 割当ポート |
| `API_KEY` | 秘密鍵 | ランダムな秘密鍵 |

ServerManagerのホストポートは9000番、その他のManagerは9001～9999番とする。ホスト情報取得等に必要なマウントパスは各プロジェクトの定義に従う。

### 2. APIキーの生成

```bash
openssl rand -hex 32
```

生成した値を `.env` の `API_KEY` に設定する。呼び出し側にも対応するキーを設定し、Gitやログ等に公開しない。

### 3. コンテナの起動

```bash
docker compose up -d --build
docker compose logs -f manager
```

初回はGo Modulesの取得およびコンパイルが行われる。

### 4. 動作確認

以下はホストポート9001の例とする。ServerManagerは9000に読み替える。

```bash
curl -f http://localhost:9001/health
```

認証付きヘルスチェックは `X-API-Key` ヘッダーを指定する。以下はBashでキーを非表示入力する例である。

```bash
read -rs -p 'API key: ' API_KEY; echo
curl -f http://localhost:9001/api/health -H "X-API-Key: ${API_KEY}"
unset API_KEY
```

正常時は `{"status":"ok"}` が返る。認証が必要なAPIをインターネットへ直接公開しない。

## 開発時の操作

| 操作 | コマンド |
|---|---|
| 依存パッケージ取得 | `docker compose exec manager go mod download` |
| 依存パッケージ追加 | `docker compose exec manager go get <module>` |
| 依存パッケージ整理 | `docker compose exec manager go mod tidy` |
| コード整形 | `docker compose exec manager go fmt ./...` |
| 静的解析 | `docker compose exec manager go vet ./...` |
| テスト | `docker compose exec manager go test ./...` |
| ビルド確認 | `docker compose exec manager go build ./...` |
| ソース変更の反映 | `docker compose restart manager` |

Managerが起動直後に終了して `exec` が利用できない場合は、例えば `docker compose run --rm --no-deps manager go test ./...` を使用する。

現行の `go run .` 方式では、ソースコードの保存だけでプロセスは再コンパイルされない。変更後は再起動する。

## 運用上の注意事項

- 管理APIは必要な接続元に限定する。
- APIキーの認証だけでは通信内容の暗号化は行われない。信頼できないネットワークを経由する場合はHTTPSや安全なトンネルを使用する。
- ホストの `/proc`、`/sys`、ルートディレクトリ等のマウントは必要最小限とする。
- Dockerソケットへのアクセスは強い権限を伴う。ソケットの `:ro` 指定だけではDocker APIの変更操作を禁止できない。管理APIの公開範囲と実装を厳重に管理する。

---

[組織READMEに戻る](../profile/README.md)
