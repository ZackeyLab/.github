# システム構成

各システムを役割ごとに分離し、独立したプロジェクトとして開発・運用する。

## 共通システム

複数のアプリケーションで共通して使用する基盤システム。

| システム | 使用技術 | 概要・用途 |
|---|---|---|
| Gateway | Cloudflare Tunnel | 外部から各システムへのアクセス経路を提供する。 |
| DatabaseServer | MySQL / phpMyAdmin | データベースの運用および一元管理を行う。 |
| ServerManager | Go | ホストの稼働状況やコンテナの監視・操作を行う。 |

## アプリケーション

各種アプリケーションを開発する際の基本テンプレート。

| システム | 使用技術 | 概要・用途 |
|---|---|---|
| TemplateApp | Laravel | Webアプリケーションの開発に使用する。 |
| TemplatePage | Next.js | Webサイトや情報公開ページの開発に使用する。 |
| TemplateManager | Go | 各種システムの管理・操作を行うAPIの開発に使用する。 |
| TemplateServer | アプリ依存 | ゲームサーバーなど、独立したサーバーの構築に使用する。 |

## システム構成図

```mermaid
flowchart TD
    User["クライアント"]
    subgraph Internet["外部ネットワーク"]
        CF["Cloudflare"]
        URL01["app.example.com"]
        URL02["page.example.com"]
        URL03["db.example.com"]
    end
    User -->|HTTPS 443| URL01
    User -->|HTTPS 443| URL02
    User -->|HTTPS 443| URL03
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

    GW <-->|"Tunnel TCP/UDP 7844"| CF
    GW -->|"app.example.com<br/>ホスト 8000-8099 → 内部 80"| APP
    GW -->|"page.example.com<br/>ホスト 8100-8199 → 内部 3000"| PAGE
    GW -->|"db.example.com<br/>ホストポート未定 → 内部 80"| PMA
    APP -->|"MySQL TCP 3306（ホスト例）"| DB
    PMA -->|"TCP 3306（内部）"| DB
    APP -->|"API 9000-9099"| SM01
    APP -->|"API 9000-9099"| SM02
    APP -->|"API 9000-9099"| SM03
    APP -->|"API 8200-8299"| TM
    TM -->|"管理・制御（ホスト経由等）"| TS

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef hardware fill:#f3f4f6,stroke:#64748b,color:#111827,stroke-width:2px
    classDef external fill:#fff7ed,stroke:#f59e0b,color:#92400e
    classDef domain fill:#dcfce7,stroke:#16a34a,color:#14532d
    class User,CF external
    class URL01,URL02,URL03 domain
    class C01,C02,C03,C04,C05,C06,C07,C08,C09,C10 container
    class Pi01,Pi02,Pi03 hardware
    style DBS fill:#f8fafc,stroke:#64748b,color:#111827,stroke-width:2px,stroke-dasharray:5 5
```

- 青色の枠：Dockerコンテナ
- グレーの枠：Raspberry Pi
- グレーの点線枠：複数コンテナを含むプロジェクト
- オレンジ色：外部ネットワーク
- 緑色：サブドメイン

図は論理構成案とし、別Composeプロジェクト間は原則としてホストIP・ホストポートを経由する。共有ネットワークを利用する場合は内部ポートで直接接続できる。トンネルの接続自体はGatewayからCloudflareへ確立する。ドメイン名と個別のポート割当は例示であり、実際の設定に合わせる。

---

[組織READMEに戻る](../profile/README.md)
