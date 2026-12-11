# ハードウェア構成

Raspberry Pi 3台によるシステム構成とし、各機器に固定IPアドレスを割り当てる。

| 機器名 | IPアドレス | 主な用途 | 配置システム |
|---|---|---|---|
| Raspberry Pi 01 | 192.168.1.101 | 共通基盤・Webアプリケーション | Gateway、DatabaseServer、ServerManager、TemplateApp、TemplatePage |
| Raspberry Pi 02 | 192.168.1.102 | ゲームサーバー | ServerManager、TemplateManager、TemplateServer |
| Raspberry Pi 03 | 192.168.1.103 | 未定（拡張用） | ServerManager |

## 運用方針

- GatewayおよびDatabaseServerは原則として1台目に配置する。
- ServerManagerはすべてのRaspberry Piに配置し、各機器の稼働状況やコンテナの監視・管理を行う。
- Webアプリケーションは主に1台目で運用する。
- ゲームサーバーは主に2台目で運用し、TemplateManagerを経由して操作・制御を行う。
- 3台目は将来的なシステムの追加や拡張に備える。
- 各機器へのシステムの配置は、負荷や運用状況に応じて変更できるものとする。

---

[組織READMEに戻る](../profile/README.md)
