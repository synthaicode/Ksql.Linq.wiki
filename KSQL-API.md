## 使用可能な KSQL の API（概要）

## 目次
- DDL（作成/安定運用/破棄）
- クエリ（SELECT 系）
- ウィンドウ集計
- 関数と型（抜粋）
- 制約/注意事項（代表）
- Push と Pull
- 対応サンプル
- 関連

- 本ページは、Kafka.Ksql.Linq の DSL から生成される KSQL（ksqlDB）の主要機能と対応状況をまとめたものです。詳細な関数/型は `docs/ksql-function-type-mapping.md` を参照してください。

**DDL（作成/安定運用/破棄）**
- `CREATE STREAM ...` / `CREATE TABLE ...`
- `CREATE STREAM/TABLE AS SELECT ...`（CSAS/CTAS 相当）
- 運用方針: 安定運用のため `CREATE IF NOT EXISTS` を基本とします（`OR REPLACE` は用いない）。
- `DROP STREAM/TABLE`（スキーマ変更等が必要な場合は計画停止のうえ `DROP`→`CREATE` 手順）

**クエリ（SELECT 系）**
- `SELECT ... FROM ...`（単一/複数ソース）
- `WHERE`（述語フィルタ）
- `JOIN`（等結合を中心に対応）
- `GROUP BY`（集計）
- `EMIT CHANGES`（Push クエリ／永続ビューの背後）

**ウィンドウ集計**
- `TUMBLING (SIZE n MINUTES/SECONDS ...)`
- `WINDOWSTART`（`g.WindowStart()` に対応）
- 典型集計: `COUNT/SUM/AVG/MIN/MAX`、順序依存: `EarliestByOffset` / `LatestByOffset`
- 注意: `HAVING` は Tumbling ランタイムでは未対応（設計ノート参照）。下流のフィルタを用いる方針。

**関数と型（抜粋）**
- 文字列: `UPPER/LOWER/SUBSTRING/LEN/TRIM/REPLACE/INSTR/CONCAT`
- 数値/数学: `ABS/ROUND/FLOOR/CEIL/SQRT/POWER/SIGN/LOG/LOG10/EXP`
- 日時: `DATEADD('minute',5, ts)` など（`DATEDIFF/FORMAT` は要再設計またはアプリ側）
- 集計/集合: `COUNT/COUNT_DISTINCT/SUM/AVG/MIN/MAX/TOPK`
- JSON: `JSON_EXTRACT_STRING/JSON_RECORDS/JSON_ARRAY_LENGTH/JSON_KEYS`
- 条件/変換: `CASE/COALESCE/IFNULL/CAST`
- 型対応（Avro/ksqlDB）: `INTEGER/BIGINT/BOOLEAN/DECIMAL/DOUBLE/VARCHAR/BYTES/TIMESTAMP/DATE/TIME` ほか
- 参照: `docs/ksql-function-type-mapping.md`

**制約/注意事項（代表）**
- DECIMAL の `precision/scale` はスキーマと一致させる（Schema Registry 互換性）
- `DATEDIFF/FORMAT` は直接対応なし。アプリ側/事前処理で吸収
- 混在集計（非集計列と集計列）は `GROUP BY` を正しく指定
- 集計を `WHERE` に置かない（必要なら `HAVING` だがランタイム制限に注意）
- Tumbling/ライブ運用では RocksDB のステートサイズに注意（詳細は `Tumbling.md`）

**Push と Pull**
- Push（EMIT CHANGES）: 永続ビュー/ライブ読み出し（`ForEachAsync`）
- Pull: 代表例として `TimeBucket.ReadAsync<T>`（確定値の参照）

**対応サンプル（ローカルパス）**
- クエリ基本: `C:\dev\Ksql.Linq\examples\query-filter\Program.cs`
- ビュー/ToQuery: `C:\dev\Ksql.Linq\examples\view-toquery\Program.cs`（`DEPRECATED.md` 補足）
- ウィンドウ基礎: `C:\dev\Ksql.Linq\examples\windowing\README.md`
- ライブ集計購読: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`

**関連**
- 全体図/流れ: [Overview](Overview), [Sequence-and-Observation](Sequence-and-Observation)
- ビュー定義と時間足: [Streams-and-Tables](Streams-and-Tables), [Tumbling](Tumbling)
