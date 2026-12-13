# MySQL / phpMyAdmin 共通作業手順

DatabaseServerの初回構築、アプリケーション用データベースおよび接続ユーザーの管理手順を定める。

## 初回構築

[初回環境構築](setup.md) に従って `.env` を作成し、`MYSQL_ROOT_PASSWORD` に管理者パスワードを設定する。

現行構成では、MySQLは3306番、phpMyAdminは8080番をホスト側で使用する。公開ポートとバインドIPは各環境の設定に従う。

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=100 db
```

MySQLの起動が完了したことを確認する。phpMyAdminは標準設定で `http://localhost:8080` からアクセスできる。別ホストで運用する場合は許可された接続経路を使用する。

## データベース・接続ユーザーの作成

原則としてプロジェクトごとにデータベースと専用接続ユーザーを作成し、他のデータベースへの権限を付与しない。

```bash
docker compose exec db mysql -u root -p
```

以下は `example-app` の作成例である。ユーザー名、パスワード、接続元は実際の構成に合わせて変更する。

```sql
CREATE DATABASE `example-app` CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'example-app'@'%' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON `example-app`.* TO 'example-app'@'%';
SHOW GRANTS FOR 'example-app'@'%';
```

`%` は任意の接続元を許可する例である。可能ならMySQL側でも接続元を限定し、必ずネットワーク側でアクセスを制限する。権限はマイグレーション等に必要な対象DB内の操作に限定する。アプリケーションからrootユーザーを使用しない。

phpMyAdminから同様の作成・権限設定を行ってもよい。

## アプリケーションからの接続

| 設定項目 | 設定内容 |
|---|---|
| `DB_CONNECTION` | `mysql` |
| `DB_HOST` | コンテナから到達可能なホスト名またはIP |
| `DB_PORT` | 通常 `3306` |
| `DB_DATABASE` | プロジェクト用のDB名 |
| `DB_USERNAME` | 専用ユーザー名 |
| `DB_PASSWORD` | 接続パスワード |

- 同一Composeネットワーク内で接続する場合はサービス名 `db` を使用する。
- 別Composeプロジェクトから接続する場合は、原則としてDBホストのIPと公開ポートを使用する。
- LinuxのDocker Engineでは `host.docker.internal` が自動で解決されない場合がある。ホストの到達可能なLAN IPを使用するか、接続元のComposeに `extra_hosts: ["host.docker.internal:host-gateway"]` を設定する。
- DBを `127.0.0.1` にのみバインドした場合、別コンテナからホストIP経由で接続できないことがある。必要なインターフェースに公開し、接続元を制限する。

## バックアップ・復元

現行構成のMySQLデータは `data/mysql/` に永続化される。通常のバックアップには論理バックアップを使用し、取得したファイルをアクセス制限された安全な保存先で管理する。

### バックアップ

DBコンテナに接続し、対象DBのダンプを作成する。以下はInnoDBを前提とする例であり、実行中のDDL変更を避けること。

```bash
docker compose exec db sh
```

コンテナ内：

```bash
umask 077
mysqldump -u root -p --single-transaction --routines --events --triggers example-app > /tmp/example-app.sql
# 成功を確認してから終了する
exit
```

ホスト側：

```bash
mkdir -p backups
chmod 700 backups
docker compose cp db:/tmp/example-app.sql ./backups/example-app.sql
chmod 600 ./backups/example-app.sql
docker compose exec db rm /tmp/example-app.sql
```

DB単位のダンプには接続ユーザーの定義・権限が含まれないため、復旧時に必要な設定を別途管理する。バックアップファイルはGitに登録しない。

### 復元

原則として別の検証用DBに復元し、内容を確認する。本番DBへの復元は既存データを変更し得るため、事前バックアップとメンテナンスを行う。

```bash
docker compose cp ./backups/example-app.sql db:/tmp/example-app.sql
docker compose exec db sh
```

コンテナ内で、事前に作成した検証用DBに復元する。

```bash
mysql -u root -p example-app-restore < /tmp/example-app.sql
# 成功を確認してから一時ファイルを削除する
rm /tmp/example-app.sql
exit
```

復元したデータ、テーブル、必要な権限、アプリケーションからの接続を確認する。

## 注意事項

- MySQLおよびphpMyAdminをインターネットへ直接公開しない。
- phpMyAdminを外部利用する場合は、安全なトンネルおよびアクセス制限を使用する。
- 初期化後に `MYSQL_ROOT_PASSWORD` を変更しても、既存DBユーザーのパスワードは自動変更されない。SQLによる変更とアプリ側設定の更新を行う。
- バックアップ取得と復元確認を定期的に実施する。

---

[組織READMEに戻る](../profile/README.md)
