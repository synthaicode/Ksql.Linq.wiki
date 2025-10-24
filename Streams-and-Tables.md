## Stream / Table の説明

- デフォルトは Stream（逐次イベント）。`[KsqlTable]` を付与したエンティティは Table（最新行の写像・集約のキー空間）として扱います。

### はじめに（位置づけ）
- Stream はイベント列、Table は最新状態（changelog を元にローカル RocksDB にマテリアライズ）です。
- 本ページは「使い分けとビュー定義」にフォーカス。全体像は [Overview](Overview) を参照。

## 目次
- はじめに（位置づけ）
- 基本
- ビュー定義（ToQuery）
- タイムバケット系の慣習
- 参照・関連

### 基本
- Stream: `CREATE STREAM ...` を生成。時間順のイベント処理や派生ストリーム構築に最適。
- Table: `CREATE TABLE ...` を生成。集約結果や最終値の参照、Join の相手として利用。

### ビュー定義（ToQuery）
- `Entity<T>().ToQuery(q => q.From<S>().Where(...).Select(...))` で永続ビューを宣言。
- 生成される KSQL は CSAS/CTAS（`CREATE STREAM/TABLE AS SELECT ...`）相当。

### タイムバケット系の慣習
- 1秒行ストリーム: `<base>_1s_rows`
- ライブ（直近 N 分）: `<base>_1m_live` など、`_live` サフィックスで短期保持。
- ベース: `<base>_1m` のように長めに保持し、ライブはそこから派生させる。

### 参照・関連
- 初期操作: `docs/wiki/ksql-first-operations.md`
- DDL/トピック方針: `docs/wiki/ddl-topic-policy.md`

**サンプル参照（ローカルパス）**
- フィルタ例（LINQ）: `C:\dev\Ksql.Linq\examples\query-filter\Program.cs`
- ビュー定義（ToQuery）: `C:\dev\Ksql.Linq\examples\view-toquery\Program.cs`（補足: `DEPRECATED.md`）
- ウィンドウ/集約の要点: `C:\dev\Ksql.Linq\examples\windowing\README.md`
- ライブ 1分バー購読: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`

**関連**
- Table の保存先指定（RocksDB）: [Appsettings](Appsettings)
- 時間足/Tumbling の設計: [Tumbling](Tumbling)
