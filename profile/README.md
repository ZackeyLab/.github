# 概要

本組織では、各種アプリケーションの開発、
インフラの構築およびシステムの運用・管理を行う。

## システム構成

```mermaid
flowchart TD
    User[利用者]
    Cloudflare[Cloudflare]
    Proxy[リバースプロキシ]
    App[アプリケーション]
    Manager[管理サービス]
    Game[ゲームサーバー]

    User --> Cloudflare
    Cloudflare --> Proxy
    Proxy --> App
    App <-->|API| Manager
    Manager --> Game
```
## 開発ポリシー

- 保守性・拡張性を重視する。
- 各システムの役割と責務を明確にする。
- 開発環境と本番環境を分離する。
- 開発環境の再現性を確保する。

## リポジトリ管理

- リポジトリはプロジェクト単位で管理する。
- 命名規則を統一する。
- 各リポジトリにREADMEを作成する。
- 機密情報をコミットしない。

## 環境変数ファイル`.env`
開発用と本番用を用意し、`.env`にコピーして使う。
```
.env	           # 実際に使用する環境変数（gitで管理しない）
.env.production	 # 本番環境（gitで管理）
.env.example	   # 開発環境（gitで管理）
```

## Infrastructure

### Docker

- Docker Composeを使用して各サービスを管理する。
- 各プロジェクトは独立したコンテナ構成とする。
- 開発環境と本番環境を分離する。
- 永続化が必要なデータはコンテナ外で管理する。

### Network

- コンテナ間の通信にはDockerネットワークを使用する。
- システム間の連携はAPIを基本とする。
- 外部公開にはCloudflare Tunnelを使用する方針とする。
- 外部へのポート公開は必要最小限とする。
- ネットワーク構成やポート番号は一元管理する。

## Security

- 認証・アクセス権限を適切に管理する。
- 環境変数および認証情報を安全に管理する。

## Documentation

- [開発規則](../docs/development.md)
- [リポジトリ管理規則](../docs/repository.md)
- [環境構成](../docs/environment.md)
- [インフラ構成](../docs/infrastructure.md)
- [セキュリティ規則](../docs/security.md)
