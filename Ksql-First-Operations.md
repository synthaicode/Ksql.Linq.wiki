1行サマリ: ksqlの配信確認を5コマンドで終わらせる。

まず5コマンド（配信を確認）
- `SHOW STREAMS;`
- `SHOW TABLES;`
- `DESCRIBE <BASE>_1S_ROWS;`（あれば列名を把握）
- `DESCRIBE <BASE>_1M_LIVE;`（または `<BASE>_<TF>_LIVE`）
- `SELECT * FROM <BASE>_1M_LIVE EMIT CHANGES LIMIT 1;`（1行でも返れば配信OK）

前提（最低限）
- `KsqlDbUrl` / `SchemaRegistry.Url` / `BootstrapServers` が到達可能
- BASE=系列名（例: `bar`）、TF=時間枠（例: `1m`）

必要なエンティティ
- `<base>_1s_rows`（1秒ストリーム）
- `<base>_1s_rows_last`（最新TABLE）
- `<base>_<tf>_live`（公開TABLE）

手順A（推奨: アプリで自動）
- 起動する: トピック作成/DDL/SR登録は自動
- 待つ: `WaitForEntityReadyAsync` 成功まで
- 確認: 5コマンド

手順B（手運用でDDL）
1) `<base>_1s_rows` があるか確認（SHOW STREAMS）。なければアプリで先に作るのが安全。
2) rows_last を create-if-missing（テンプレート）
   - まず列名を確認: `DESCRIBE <BASE>_1S_ROWS;`
   - 次に作成（置換して使用）:
     `CREATE TABLE <BASE>_1S_ROWS_LAST AS
      SELECT KEYCOLS..., LATEST_BY_OFFSET(VALUECOLS...)
      FROM <BASE>_1S_ROWS
      GROUP BY KEYCOLS...;`
3) Live TABLE を作成/更新
   - `CREATE OR REPLACE TABLE <BASE>_<TF>_LIVE AS SELECT ... FROM <BASE>_1S_ROWS_LAST ... EMIT CHANGES;`
   - 実際の列は DSL に依存（不明ならアプリ自動生成を推奨）。
4) 確かめる: 上の5コマンド。

Schema Registry（登録）
- アプリは Chr.Avro.Confluent（Async）で自動登録（欠落は既定値維持、decimal対応）
- 手運用時は `/subjects` と `DESCRIBE` で整合確認

監視（最小）
- rows_last Pull: 最新1件／存在判定
  - 最新: `SELECT BROKER, SYMBOL, BUCKETSTART, CLOSE FROM <BASE>_1S_ROWS_LAST ORDER BY BUCKETSTART DESC LIMIT 1;`
  - 存在: `SELECT 1 FROM <BASE>_1S_ROWS_LAST WHERE BROKER='X' AND SYMBOL='Y' AND BUCKETSTART='...' LIMIT 1;`
- Live購読（最小コード）: `docs/wiki/bar-1m-live-consume.md`
- ログ: DDL/Wait/SR/トピック作成の成否

成功チェック（合格基準）
- `SHOW STREAMS/TABLES` に必要エンティティがある
- `SELECT ... FROM <BASE>_<TF>_LIVE EMIT CHANGES LIMIT 1` が1行返る
- rows_last の最新/存在が取れる
- アプリログに例外なし（SR/DDL/トピック）

OSSの保証
- トピック作成（create-if-missing、設定適用、RF丸め）
- DDL（live=REPLACE／1s_rows=CREATE／rows_last=create-if-missing）
- SR登録（Chr.Avro.Confluent、欠落寛容、decimal対応）
- 継続化（continuation=true、セッション内のみ carry、永続に合成を書かない）

利用者の責任
- 接続の用意（ksqlDB/SR/Kafka）と基本設定
- DSL定義（時間枠/キー/MarketSchedule/Grace）
- 手運用DDL（自動生成を使えない場合）
- 監視実装（rows_last Pull / Live購読 / ログ収集）

具体例（bar 系列の最小確認）
- 確認コマンド
  - `SHOW STREAMS;` → `bar_1s_rows` が見える
  - `SHOW TABLES;` → `BAR_1S_ROWS_LAST`, `BAR_1M_LIVE` が見える
  - `SELECT BROKER, SYMBOL, BUCKETSTART, CLOSE FROM BAR_1M_LIVE EMIT CHANGES LIMIT 1;`
- rows_last が無い場合（テンプレート作成例：列は DESCRIBE で置換）
  - `CREATE TABLE BAR_1S_ROWS_LAST AS SELECT BROKER, SYMBOL, LATEST_BY_OFFSET(BUCKETSTART) AS BUCKETSTART, LATEST_BY_OFFSET(CLOSE) AS CLOSE FROM BAR_1S_ROWS GROUP BY BROKER, SYMBOL;`

メモ
- 列名は環境差がある。`DESCRIBE` を見てからテンプレを置換
- 手運用が煩雑なら Ensure/Wait を使う
