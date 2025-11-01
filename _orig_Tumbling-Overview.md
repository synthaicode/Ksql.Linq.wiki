目的: Tumbling（時間窓集計）の全体像と用語を短く把握するための索引ページです。詳細は分割した各ページを参照してください。

## 概要
- 価格やセンサ等の連続イベントから、1分/5分などの固定幅で OHLC（Open/High/Low/Close）等の集計行を生成する仕組み。
- Ksql.Linq の LINQ DSL から KSQL（CTAS および CREATE STREAM/TABLE）を生成し、Kafka Streams のステートストア（RocksDB）でマテリアライズします。

## 主要用語
- Window: 固定幅の時間窓。例: 1m, 5m
- Continuation: 値が途切れる区間で前回の Close を繰り越して埋める（carry-forward）
- Live/Base: ライブ購読用（_live）と確定ベース（base）の2系列
- rows_last: 1s rows の最新行を取り出した補助テーブル

## ページ構成
- [Tumbling-Definition](Tumbling-Definition) — 最小定義と LINQ DSL
- [Tumbling-Consumption](Tumbling-Consumption) — ライブ購読とベース読取
- [Tumbling-Topics-Config](Tumbling-Topics-Config) — トピック命名と保持
- [Tumbling-State-Store](Tumbling-State-Store) — RocksDB の保存先と運用

関連: [Streams-and-Tables](Streams-and-Tables), [Sequence-and-Observation](Sequence-and-Observation)
