目的: Tumbling（時間窓集計）の全体像と用語を短く把握するための索引ページです。詳細は分割した各ページを参照してください。

## 概要
- 価格やセンサ等の連続イベントから、1分/5分などの固定幅で OHLC（Open/High/Low/Close）等の集計行を生成。
- Ksql.Linq の LINQ DSL から KSQL（CSAS/CTAS）を生成し、Kafka Streams のステートストア（RocksDB）でマテリアライズ。

## 用語
- Window: 固定幅の時間窓（例: 1m, 5m）
- Continuation: 欠損区間を前回 Close で繰り越す（carry-forward）
- Live/Base: ライブ購読（_live）と確定ベース（base）の2系列
- rows_last: 1s rows の最新を保持する補助テーブル（詳細は [Tumbling-Schedule-Last](Tumbling-Schedule-Last)）

## 運用メモ
- Consumer leader とグループ: ライブ購読は1グループあたり各パーティションに1コンシューマが割当。グループリーダーが再均衡（rebalance）を調整するため、安定した `GroupId` と自動コミット/手動コミット方針を決める。
- 1s ハブ処理（hub）: 1秒粒度の生行（`<base>_1s_rows`）を集約する常駐コンシューマをハブとして配置し、必要に応じて `rows_last` や上位の `_live` 系列へ反映。遅延や重複に備えて idempotent 処理と短い保持（5〜30分）を推奨。

## ページ構成
- [Tumbling-Definition](Tumbling-Definition) — 最小定義と LINQ DSL
- [Tumbling-Consumption](Tumbling-Consumption) — ライブ購読とベース読取
- [Tumbling-Topics-Config](Tumbling-Topics-Config) — トピック命名と保持
- [Tumbling-State-Store](Tumbling-State-Store) — RocksDB の保存先
- [Tumbling-Schedule-Last](Tumbling-Schedule-Last) — MarketSchedule と rows_last の詳細
 - [Tumbling-Migration](Tumbling-Migration) — 移行（TimeBucket.WriteAsync/rows_last 整備）

関連: [Streams-and-Tables](Streams-and-Tables), [Sequence-and-Observation](Sequence-and-Observation)
