# 運用者向け Docker デプロイガイド

> 対象: Bot をホスティングする運用者（DevOps / SRE 担当者）。

## 1. 用意するもの

- Docker 24 以上、Docker Compose v2 以上が動くサーバー（VPS、自前 PC、k8s ノードなど）。
- Discord 開発者ポータルで作成したアプリケーション（Bot ユーザー）の **トークン**。
- 永続化用ボリュームを置けるディスク（数 GB 程度で十分）。

## 2. 最短デプロイ

```bash
git clone https://github.com/varubogu/discord_forum_todo.git
cd discord_forum_todo
cp .env.example .env
$EDITOR .env   # DISCORD_TOKEN, DATABASE_URL, RUST_LOG などを入力
docker compose -f docker/docker-compose.yml up -d
```

これで Postgres + Bot コンテナが起動します。初回起動時にマイグレーションが自動適用される構成です（コンテナ起動時に `migration` バイナリが流れる）。

## 3. 環境変数

| 変数                            | 必須 | デフォルト       | 説明                                              |
|---------------------------------|------|------------------|---------------------------------------------------|
| `DISCORD_TOKEN`                 | ✓    | -                | Discord Bot トークン                              |
| `DATABASE_URL`                  | ✓    | -                | 例: `postgres://bot:pass@postgres:5432/bot`       |
| `RUST_LOG`                      |      | `info`           | `tracing-subscriber` のフィルタ                  |
| `RUST_LOG_FORMAT`               |      | `json`           | `pretty` で人間可読                              |
| `BOT_SCHEDULER_INTERVAL_SECS`   |      | `60`             | 放置検知の起動間隔                                |
| `BOT_SCHEDULER_BATCH_SIZE`      |      | `200`            | 1 ティックで処理する最大タスク数                   |
| `BOT_SHUTDOWN_TIMEOUT_SECS`     |      | `30`             | グレースフル停止の上限                            |
| `BOT_DEFAULT_LOCALE`            |      | `en-US`          | サーバー側でも未設定の場合のフォールバック        |

## 4. Discord 開発者ポータルでの設定

1. https://discord.com/developers/applications で「New Application」を作成。
2. **Bot** タブで Bot ユーザーを生成、トークンをコピー → `.env` に貼り付け。
3. **Privileged Gateway Intents** で `MESSAGE CONTENT INTENT` と `SERVER MEMBERS INTENT` は **不要**（フォーラムスレッドイベントのみで動きます）。`GUILD MEMBERS` のみ有効化を推奨。
4. **OAuth2 → URL Generator** で `bot` + `applications.commands` を選択。Permissions は最低限以下:
   - Send Messages
   - Manage Messages（アクティブタスクメッセージの編集／削除に必要）
   - Read Message History
   - Use Slash Commands
   - Mention Everyone（利用者ロールへのメンションに必要）
   - Create Public Threads
5. 生成 URL でサーバーに招待。

## 5. バックアップ

Postgres ボリューム（`docker volume ls` で確認できる `discord_forum_todo_postgres-data`）を `pg_dump` で定期取得してください。

```bash
docker exec -t discord_forum_todo-postgres-1 pg_dump -U bot -d bot > backup-$(date +%F).sql
```

復元:

```bash
docker exec -i discord_forum_todo-postgres-1 psql -U bot -d bot < backup-2026-05-14.sql
```

## 6. アップグレード

```bash
git pull
docker compose -f docker/docker-compose.yml pull
docker compose -f docker/docker-compose.yml up -d
```

マイグレーションは `migration` サービスが起動時に自動適用します。`up` が冪等なので何度実行しても安全です。

### PostgreSQL のデータディレクトリ（19）

Compose は `postgres:19-alpine` を使います。

- 既定の `PGDATA` は `/var/lib/postgresql/19/docker` です。
- 名前付きボリュームを `/var/lib/postgresql` にマウントします（`docker-compose.yml` は `postgres-data`、`docker-compose.dev.yml` は `postgres-dev-data`）。バインドマウントはありません。
- `/var/lib/postgresql/data` へマウントしたままだと、空のボリュームでもコンテナは起動を拒否します。

### PostgreSQL 16 から 18 へ

公式 `postgres:18` イメージはデータディレクトリを `/var/lib/postgresql/18/docker` に移し、`VOLUME /var/lib/postgresql` を宣言しています。既存の PostgreSQL 16 ボリューム（`discord_forum_todo_postgres-data`）は 18 では再利用できません。メジャーバージョンをまたぐインプレース起動はできません。

1. 16 のコンテナがまだ動いているうちにダンプします。

```bash
docker exec -t discord_forum_todo-postgres-1 pg_dump -U bot -d discord_forum_todo > backup.sql
```

2. スタックを止め、ダンプを確認してから古いボリュームを削除します。16 のファイルを 18 のマウント先に付け替えると、`PG_VERSION` の不一致で起動に失敗します。

```bash
docker compose -f docker/docker-compose.yml down
docker volume rm discord_forum_todo_postgres-data
```

3. 18 で起動し、リストアします。

```bash
docker compose -f docker/docker-compose.yml up -d
docker exec -i discord_forum_todo-postgres-1 psql -U bot -d discord_forum_todo < backup.sql
```

### PostgreSQL 18 から 19 へ

ボリュームのマウント先は `/var/lib/postgresql` のままです。Postgres 19 は `/var/lib/postgresql/18/docker` を開きません。このディレクトリがボリュームに残っていると、`postgres:19-alpine` は終了し、新しいクラスタも作りません。

1. 18 のコンテナがまだ動いているうちにダンプします。

```bash
docker exec -t discord_forum_todo-postgres-1 pg_dump -U bot -d discord_forum_todo > backup.sql
```

2. スタックを止め、ダンプを確認してから古いボリュームを削除します。`18/docker` を残すと 19 は起動しません。開発用スタックのボリューム名は `discord_forum_todo_postgres-data` ではなく `discord_forum_todo_dev_postgres-dev-data` です。

```bash
docker compose -f docker/docker-compose.yml down
docker volume rm discord_forum_todo_postgres-data
```

3. 19 で起動し、リストアします。既定の `standard_conforming_strings = on` で取ったダンプは 19 に読み込めます。

```bash
docker compose -f docker/docker-compose.yml up -d
docker exec -i discord_forum_todo-postgres-1 psql -U bot -d discord_forum_todo < backup.sql
```

もう一つの経路は `pg_upgrade` です。両方のメジャーバージョンと、同じ `/var/lib/postgresql` マウントが必要です。このガイドが使う手順はダンプとリストアです。

## 7. ログとメトリクス

- 標準出力に JSON ログが出ます。`docker compose logs -f bot` で確認。
- 構造化されているので Loki / Datadog / CloudWatch に転送する場合の取り回しが楽です。
- メトリクスは `tracing` イベントとして `target: "metrics"` で出ます。Prometheus 連携は将来対応予定。

## 8. トラブルシューティング

| 症状                                       | 対処                                                                 |
|--------------------------------------------|----------------------------------------------------------------------|
| Bot が起動しない                            | `docker compose logs bot` でエラーを確認。`DISCORD_TOKEN` が空でないか。 |
| `/config` がコマンド一覧に出ない             | Discord 側のコマンド登録が反映されていない可能性。再起動 + 数分待つ。 |
| アクティブタスクメッセージが更新されない    | Bot が当該チャンネルに「メッセージ管理」権限を持っているか確認。       |
| マイグレーションが失敗する                  | DB 接続情報を確認。`docker compose run migration up` を手動で実行して詳細ログを取得。|
| 大量の重複通知が来る                        | `notify-cooldown` を長くしてください。                              |

## 9. スケール

- 数百ギルド程度: 単一インスタンスで十分。
- 数千ギルド以上: 複数インスタンス可能。スケジューラは `FOR UPDATE SKIP LOCKED` で衝突しないように設計されています。Bot ゲートウェイ側はシャーディング（`twilight-gateway` の `ShardScheme`）で水平分割してください。
