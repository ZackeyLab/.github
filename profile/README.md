# 概要

本組織では、各種アプリケーションの開発、インフラの構築およびシステムの運用・管理を行う。

## 目次

- [1. システム構成](#1-システム構成)
- [2. ハードウェア構成](#2-ハードウェア構成)
- [3. ディレクトリ構成](#3-ディレクトリ構成)
- [4. ネットワーク構成](#4-ネットワーク構成)
- [5. コンテナ構成ファイル（Docker）](#5-コンテナ構成ファイルdocker)
- [6. 環境変数ファイル（.env）](#6-環境変数ファイルenv)

## 1. システム構成

各システムを役割ごとに分離し、独立したプロジェクトとして開発・運用する。

### 共通システム

複数のアプリケーションで共通して使用する基盤システム。

| システム | 使用技術 | 概要・用途 |
|---|---|---|
| Gateway | Cloudflare Tunnel | 外部から各システムへのアクセス経路を提供する。 |
| DatabaseServer | MySQL / phpMyAdmin | データベースの運用および一元管理を行う。 |
| ServerManager | Go | ホストの稼働状況やコンテナの監視・操作を行う。 |

### アプリケーション

各種アプリケーションを開発する際の基本テンプレート。

| システム | 使用技術 | 概要・用途 |
|---|---|---|
| TemplateApp | Laravel | Webアプリケーションの開発に使用する。 |
| TemplatePage | Next.js | Webサイトや情報公開ページの開発に使用する。 |
| TemplateManager | Go | 各種システムの管理・操作を行うAPIの開発に使用する。 |
| TemplateServer | アプリ依存 | ゲームサーバーなど、独立したサーバーの構築に使用する。 |

### システム構成図

```mermaid
flowchart TD
    User["クライアント"]

    subgraph Internet["外部ネットワーク"]
        CF["Cloudflare"]
        URL01["app.example.com"]
        URL02["page.example.com"]
        URL03["db.example.com"]
    end

    User -->|"HTTPS 443"| URL01
    User -->|"HTTPS 443"| URL02
    User -->|"HTTPS 443"| URL03

    URL01 --> CF
    URL02 --> CF
    URL03 --> CF

    subgraph LAN["ローカルネットワーク"]

        subgraph Pi01["Raspberry Pi 01：192.168.1.101"]

            subgraph C01["Gateway"]
                GW["cloudflared"]
            end

            subgraph DBS["DatabaseServer"]

                subgraph C02["db"]
                    DB[("MySQL<br/>内部：3306")]
                end

                subgraph C03["phpmyadmin"]
                    PMA["phpMyAdmin<br/>内部：80"]
                end

            end

            subgraph C04["ServerManager"]
                SM01["Go<br/>内部：8080<br/>ホスト：9000-9099"]
            end

            subgraph C05["TemplateApp"]
                APP["Laravel<br/>内部：80<br/>ホスト：8000-8099"]
            end

            subgraph C06["TemplatePage"]
                PAGE["Next.js<br/>内部：3000<br/>ホスト：8100-8199"]
            end

        end

        subgraph Pi02["Raspberry Pi 02：192.168.1.102"]

            subgraph C07["ServerManager"]
                SM02["Go<br/>内部：8080<br/>ホスト：9000-9099"]
            end

            subgraph C08["TemplateManager"]
                TM["Go<br/>内部：8080<br/>ホスト：8200-8299"]
            end

            subgraph C09["TemplateServer"]
                TS["ゲームサーバー<br/>内部：アプリ依存<br/>ホスト：8300-8399"]
            end

        end

        subgraph Pi03["Raspberry Pi 03：192.168.1.103"]

            subgraph C10["ServerManager"]
                SM03["Go<br/>内部：8080<br/>ホスト：9000-9099"]
            end

        end

    end

    GW -->|"Tunnel TCP/UDP 7844"| CF

    GW -->|"app.example.com<br/>HTTP 80"| APP
    GW -->|"page.example.com<br/>HTTP 3000"| PAGE
    GW -->|"db.example.com<br/>HTTP 80"| PMA

    APP -->|"TCP 3306"| DB
    PMA -->|"TCP 3306"| DB

    APP -->|"API 8080"| SM01
    APP -->|"API 9000-9099"| SM02
    APP -->|"API 9000-9099"| SM03

    APP -->|"API 8200-8299"| TM
    TM -->|"管理・制御"| TS

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef hardware fill:#f3f4f6,stroke:#64748b,color:#111827,stroke-width:2px
    classDef external fill:#fff7ed,stroke:#f59e0b,color:#92400e
    classDef domain fill:#dcfce7,stroke:#16a34a,color:#14532d

    class C01,C02,C03,C04,C05,C06,C07,C08,C09,C10 container
    class Pi01,Pi02,Pi03 hardware
    class User,CF external
    class URL01,URL02,URL03 domain

    style DBS fill:#f8fafc,stroke:#64748b,color:#111827,stroke-width:2px,stroke-dasharray:5 5
```

## 2. ハードウェア構成

Raspberry Pi 3台によるシステム構成とし、各機器に固定IPアドレスを割り当てる。

| 機器名 | IPアドレス | 主な用途 | 配置システム |
|---|---|---|---|
| Raspberry Pi 01 | 192.168.1.101 | 共通基盤・Webアプリケーション | Gateway、DatabaseServer、ServerManager、TemplateApp、TemplatePage |
| Raspberry Pi 02 | 192.168.1.102 | ゲームサーバー | ServerManager、TemplateManager、TemplateServer |
| Raspberry Pi 03 | 192.168.1.103 | 未定（拡張用） | ServerManager |

### 運用方針

- GatewayおよびDatabaseServerは原則として1台目に配置する。
- ServerManagerはすべてのRaspberry Piに配置し、各機器の稼働状況やコンテナの監視・管理を行う。
- Webアプリケーションは主に1台目で運用する。
- ゲームサーバーは主に2台目で運用し、TemplateManagerを経由して操作・制御を行う。
- 3台目は将来的なシステムの追加や拡張に備える。
- 各機器へのシステムの配置は、負荷や運用状況に応じて変更できるものとする。

## 3. ディレクトリ構成

リポジトリのルートディレクトリには、プロジェクト全体の構成・管理に関するファイルを配置する。
アプリケーション本体はルート直下の `src/` に配置する。

### 基本構成

```text
ProjectName/
├── .git/
├── .github/
├── .gitignore
├── .env
├── .env.example
├── .env.production
├── .dockerignore
├── compose.yaml
├── README.md
├── docs/
├── docker/
│   └── Dockerfile
└── src/
    └── アプリケーション本体
```

### 管理規則

- Gitはプロジェクトのルートディレクトリで管理する。
- Docker Composeおよび共通の環境変数ファイルはルートに配置する。
- アプリケーション本体は原則として `src/` に格納する。
- 複数のアプリケーションが存在する場合は、役割ごとにディレクトリを分割する。
- Docker関連の補助ファイルは `docker/` に格納する。
- 仕様書や設計資料は `docs/` に格納する。
- ディレクトリ名は原則として英小文字を使用する。
- アプリケーション固有の設定ファイルは、各アプリケーションのディレクトリ内で管理する。

## 4. ネットワーク構成

コンテナ間およびシステム間の通信方法を統一し、ネットワークとポート番号を一元管理する。

### 通信規則

- 同一ホスト内のコンテナ間通信にはDockerネットワークを使用する。
- システム間の連携はAPIを基本とする。
- Webアプリケーションの外部公開にはCloudflare Tunnelを使用する。
- 管理用システムの外部公開にはCloudflare Accessによる認証を使用する。
- 外部へのポート公開は必要最小限とする。
- 同一ホスト内で公開ポート番号が重複しないように管理する。
- 環境によって異なるポート番号は `.env` で管理する。

### ポート番号一覧

#### 共通システム

| システム | 使用技術 | プロトコル | 内部ポート | ホストポート | 公開経路 |
|---|---|---|---:|---:|---|
| Gateway | cloudflared | TCP / UDP | 不要 | 非公開 | 外向き通信（Cloudflareへの接続） |
| DatabaseServer | MySQL | TCP | 3306 | 非公開 | 内部通信（Dockerネットワーク経由） |
| DatabaseServer | phpMyAdmin | TCP | 80 | 非公開 | Tunnel（Cloudflare経由） |
| ServerManager | Go | TCP | 8080 | 9000～9099 | 内部通信（Dockerネットワーク経由） |

#### アプリケーション

| システム | 使用技術 | プロトコル | 内部ポート | ホストポート | 公開経路 |
|---|---|---|---:|---:|---|
| TemplateApp | Laravel | TCP | 80 | 8000～8099 | Tunnel（Cloudflare経由） |
| TemplatePage | Next.js | TCP | 3000 | 8100～8199 | Tunnel（Cloudflare経由） |
| TemplateManager | Go | TCP | 8080 | 8200～8299 | 内部通信（Dockerネットワーク経由） |
| TemplateServer | アプリ依存 | TCP / UDP | アプリ依存 | 8300～8399 | アプリ依存（直接接続等） |

### ポート割当規則

- 内部ポートは原則として各システムの定義に従う。
- ホストポートは必要な場合のみ、指定された範囲内から割り当てる。
- Dockerネットワーク内で通信が完結する場合は、ホストポートを公開しない。
- 割り当てたホストポートは `.env` で管理する。
- 直接接続（ホストポート経由）を使用する場合は、接続元を必要な範囲に制限する。

### ドメイン管理

Webアプリケーションの外部公開にはサブドメイン方式を採用し、Cloudflare Tunnelを使用して各システムへのアクセスを振り分ける。

#### アクセス経路一覧

| URL | 接続先 | 内部ポート |
|---|---|---:|
| https://app.example.com | TemplateApp | 80 |
| https://page.example.com | TemplatePage | 3000 |
| https://db.example.com | phpMyAdmin | 80 |

#### 管理規則

- アプリケーションごとにサブドメインを割り当てる。
- 外部からのWebアクセスにはHTTPSを使用する。
- Cloudflare Tunnelでサブドメインごとの接続先を設定する。
- 管理用システムにはCloudflare Accessによる認証を設定する。
- データベースや内部APIは原則として外部公開しない。
- アプリケーションの追加・変更時はアクセス経路一覧を更新する。

なお、example.comは記述例とし、実際の運用時には取得したドメイン名を使用する。

### 外部通信規則

Cloudflare Tunnelの利用に必要な通信を許可し、不要な外部からの接続は原則として拒否する。

| 通信元 | 通信先 | プロトコル | 宛先ポート | 用途 |
|---|---|---|---:|---|
| Gateway | Cloudflare | UDP | 7844 | QUIC |
| Gateway | Cloudflare | TCP | 7844 | HTTP/2 |
| クライアント | Cloudflare | TCP | 443 | HTTPS |

- GatewayからCloudflareへの外向き通信を許可する。
- Cloudflare Tunnelのためのルーターのポート開放は不要とする。
- 管理用WebアプリケーションにはCloudflare Accessによるアクセス制限を設定する。
- ゲームサーバー等の直接接続が必要な場合は、個別に通信許可を設定する。
- ホストポートの割り当てと外部への通信許可は個別に管理する。

### ネットワーク管理

- 原則としてDocker Composeのデフォルトネットワークを使用する。
- 別プロジェクト間でコンテナ同士を直接接続する必要がある場合は、共有ネットワークを例外として定義する。
- GatewayやDatabaseServerを別プロジェクトとして運用する場合も、必要な通信経路を個別に確保する。
- 同一Dockerネットワーク内ではサービス名を使用して通信する。
- 不要なネットワーク間の接続は行わない。
- 管理用ポートは必要な接続元に限定する。
- ポート番号の追加・変更時は本一覧を更新する。

## 5. コンテナ構成ファイル（Docker）

Docker Composeを使用し、プロジェクト単位でコンテナの構築・起動・停止を管理する。

### ファイル構成

| ファイル名 | 用途 | Git管理 |
|---|---|---|
| `compose.yaml` | コンテナ構成の定義 | 対象 |
| `docker/Dockerfile` | イメージの構築 | 対象 |
| `.dockerignore` | ビルド対象外ファイルの定義 | 対象 |

### Docker Composeの管理規則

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

### 記述例（compose.yaml）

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

## 6. 環境変数ファイル（.env）

開発環境と本番環境でそれぞれ環境変数ファイルを用意し、使用する環境に応じて `.env` にコピーする。

### ファイル構成

| ファイル名 | 用途 | Git管理 |
|---|---|---|
| `.env` | 実際に使用する環境変数 | 対象外 |
| `.env.example` | 開発環境用 | 対象 |
| `.env.production` | 本番環境用 | 対象 |

### 管理規則

- 環境ごとに異なる設定値は環境変数で管理する。
- 環境に依存しない設定値は原則として環境変数に含めない。
- パスワード、APIキー、トークン等の機密情報はGit管理対象のファイルに記載しない。
- 機密情報は各環境の `.env` に設定する。

### 記述例

以下は、各プロジェクトで共通して使用する環境変数の記述例とする。ポート番号は記述例とする。

データベースの接続情報やアプリケーション固有の設定など、その他の環境変数は各プロジェクトの要件に応じて追記する。

#### `.env.example`（開発環境）

```dotenv
APP_PORT=8000
RESTART_POLICY=no

# その他の環境変数
```

#### `.env.production`（本番環境）

```dotenv
APP_PORT=8001
RESTART_POLICY=unless-stopped

# その他の環境変数
```

### 環境変数ファイルの適用

使用する環境に応じた環境変数ファイルを `.env` にコピーする。

以下のコマンドは、プロジェクトのルートディレクトリで実行する。

#### 開発環境

アプリケーションの開発や動作確認を行う場合は、開発環境用の設定ファイルを使用する。

```bash
cp .env.example .env
```

#### 本番環境

本番環境へデプロイする場合は、本番環境用の設定ファイルを使用する。

```bash
cp .env.production .env
```

コピー後、データベースの接続情報やパスワード、APIキーなど、各環境で必要となる設定値を `.env` に記述する。

既存の `.env` が存在する場合は上書きされるため、必要に応じて事前にバックアップを行う。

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
