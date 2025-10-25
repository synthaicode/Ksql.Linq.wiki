# Lag-Monitoring-and-Tuning

目的: Lag の可視化と調整方針をまとめます。Observation ストリームの概念は別ページ（Observation-Events）に委譲し、本ページでは Lag の監視実装（RowMonitor 等）と運用上のチューニング指針に焦点を当てます。

## 何を監視するか
- Consumer group lag（トピック/パーティション単位の遅延）
- per-key lag（行単位、`RecordTimestampUtc` と現在時刻の差）
- ノード資源の利用状況（CPU/メモリ/ディスク IO、state.dir のサイズ推移）

## RowMonitor による per-key lag 例
```csharp
// 例: OSS では RowMonitor は IF。必要に応じて自前実装/DI で差し替え。
using var sub = ctx.SubscribeRowsMonitor("<base>_1s_rows", async evt =>
{
    var lag = DateTimeOffset.UtcNow - evt.RecordTimestampUtc;
    metrics.Record(evt.KeyParts, lag);
    if (lag > TimeSpan.FromSeconds(5))
        logger.LogWarning("Lag high: {Lag}s key={Key}", lag.TotalSeconds, evt.KeyParts);
});
```

## Kafka/ksqlDB の確認ポイント
- Kafka group lag の把握
  - `kafka-consumer-groups.sh --describe --group <group>`
- ksqlDB クエリの状態
  - `SHOW QUERIES;` で RUNNING/REBALANCING などを確認
  - 必要に応じて `TERMINATE`/再作成、クエリの並列度や分割設計を見直す

## 調整の目安（ガイド）
- Lag が N 秒以上継続する場合:
  - まずは Kafka 側のスループット（パーティション数、ブローカー負荷、ACK 設定）を確認
  - アプリの並列度（インスタンス数、スレッド数）や Pod/VM の CPU/メモリ枠を増強
  - state.dir（RocksDB）の IO が飽和していないか確認し、ディスク帯域やストレージ階層を見直し
- 断続的なスパイクの場合:
  - バースト吸収のためのバッファや、CTAS/集約の窓サイズ/グレース期間の見直し
  - `rows_last` など Pull 系の参照頻度/重さ（返却行数やフィルタ）を調整

## 運用 Tips
- 観測イベントを活用して RUNNING/WAIT 状態をフックし、Lag 増大時の通知/自動調整（スケール）を検討
- RowMonitor の集計はメトリクス基盤（Prometheus 等）に送り、ダッシュボード化する
- メンテナンス: ローカル状態の肥大化は [Streamiz-Clear](Streamiz-Clear) の手順で適宜クリーンアップ

## 背景知識（簡易）
- Streamiz（Kafka Streams.NET）
  - ワーカースレッド/タスク単位で処理し、スケーラブルに拡張
  - ローカル状態は RocksDB。再構築/再ウォームが前提
- Kafka
  - consumer group lag、パーティション、ブローカー/ネットワークのヘルスがスループットのボトルネックに
  - トピック設定（retention, compaction, partitions）と workload の適合が重要

## 関連
- 観測ストリームとイベント: [Observation-Events](Observation-Events)
- 起動手順: [Operations-Startup](Operations-Startup)
- ローカル状態のメンテ: [Streamiz-Clear](Streamiz-Clear)
