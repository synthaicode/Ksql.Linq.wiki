**appsettings.json とその位置づけ

- 最低限必要な接続設定は Kafka/Schema Registry/ksqlDB の 3 点です。DLQ やリトライ等の運用設定も合わせて管理します。

**最小構成（例）**
```json
{
  "KsqlDsl": {
    "Common": { "BootstrapServers": "localhost:9092", "ClientId": "my-app" },
    "SchemaRegistry": { "Url": "http://localhost:8081" },
    "KsqlDbUrl": "http://localhost:8088",
    "DlqTopicName": "dead-letter-queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

**代表的なキー**
- `KsqlDsl.Common.*`: Kafka Producer/Consumer の共通設定（`BootstrapServers`, 認証など）。
- `KsqlDsl.SchemaRegistry.Url`: Schema Registry のエンドポイント。
- `KsqlDsl.KsqlDbUrl`: ksqlDB REST エンドポイント。
- `KsqlDsl.DlqTopicName`/`KsqlDsl.DeserializationErrorPolicy`: DLQ とデシリアライズエラー方針。
- `KsqlDsl.Topics.<name>.Creation.*`: トピック自動作成（partition/replication/retention）。

**リトライ関連（例）**
- Producer: `KsqlDsl:Common:Retries`, `RetryBackoffMs`
- ksqlDB DDL: `KsqlDslOptions.KsqlDdlRetryCount`, `KsqlDdlRetryInitialDelayMs`
- DLQ: `DlqOptions.MaxRetryAttempts`, `DlqOptions.RetryInterval`

**SASL_SSL（クラウド接続の一例）**
```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "<broker1>:9092,<broker2>:9092",
      "ClientId": "my-app",
      "SecurityProtocol": "SaslSsl",
      "SaslMechanism": "Plain",
      "SaslUsername": "${CLOUD_API_KEY}",
      "SaslPassword": "${CLOUD_API_SECRET}"
    },
    "SchemaRegistry": { "Url": "https://<sr-host>:8081" },
    "KsqlDbUrl": "https://<ksqldb-host>:8088"
  }
}
```

**参考**
- 接続設定ガイド: `docs/appsettings_kafka.md`
- 総合設定リファレンス: `docs/configuration_reference.md`

**サンプル参照（ローカルパス）**
- 設定ひな形と解説: `/examples/configuration\README.md`
- 基本 appsettings: `/examples/configuration\appsettings.json`
- 環境別設定例: `/examples/configuration\appsettings.Development.json`, `appsettings.Production.json`
- 拡張マッピング設定: `/examples/configuration-mapping\appsettings.json`

**Table/TimeBucket のステートストア（RocksDB）の保存先**
- なぜ必要か（前提）
  - ksqlDB の TABLE は更新ログ（changelog）を Kafka に持ち、アプリ側では低レイテンシに読むためローカル RocksDB にマテリアライズ（キャッシュ）します。
  - これにより `ToListAsync()` やキー参照がネットワーク往復なしに高速化されます（整合は changelog 経由で保たれます）。
  - 起動時は changelog から復元、稼働中は追随更新されます（少しの遅延を伴う整合）。
  - 背景と挙動は [Streams-and-Tables](Streams-and-Tables) / [Tumbling](Tumbling) を参照。
- どのときに設定するか: 「アプリから Table を読み出す（ToListAsync/TimeBucket.ReadAsync など）」運用で、実体をローカルに保持したい場合にパスを指定します。
- 指定方法: `KsqlDsl:Entities[].BaseDirectory` で RocksDB のルートディレクトリを設定できます。
- 例:
```json
{
  "KsqlDsl": {
    "Entities": [
      {
        "Entity": "OrderEntity",
        "SourceTopic": "orders",
        "EnableCache": true,
        "StoreName": "orders_store",
        "BaseDirectory": "/var/lib/ksql_cache"
      }
    ]
  }
}
```
- 注意: Tumbling の内部ステート（Kafka Streams 側の RocksDB）はアプリの実行ランタイム依存です。コンテナでは永続ボリュームへマウントし、[Tumbling](Tumbling) の Dockerfile セクションを参考にディレクトリを指定してください。


---

**はじめに（アーキテクチャと設定の関係）**
- DSL → ksqlDB（DDL/CSAS/CTAS）→ Kafka トピック入出力 → Table/TimeBucket のローカル RocksDB → 障害時は DLQ を観測。
- 設定の対応: Common/SR/KsqlDbUrl（接続） / Topics.*（構成・保持） / Producer|Consumer（送受信） / Entities.BaseDirectory（Table キャッシュ） / Dlq*（障害対応）。
- 詳細図と流れ: [Overview](Overview), [Sequence-and-Observation](Sequence-and-Observation)。

---






## このページの目的
- ppsettings*.json と適用順（オーバーライド順）、および Ksql.Linq が解釈する代表キーを一覧化します。
- スキーマ/TimeBucket/Windowing の話題は別ページ（[Streams-and-Tables](Streams-and-Tables), [Tumbling](Tumbling)）に委譲します。

## 適用順（オーバーライド順）
高い → 低いの順に適用されます。

- 呼び出し時の API 指定
  - 例: .WithGroupId(...), .WithAutoOffsetReset(...), .WithRetry(...), ForEachAsync(..., autoCommit: false)`n- appsettings.json（KsqlDsl セクション）
  - 例: KsqlDsl:Topics.<name>.Consumer.GroupId, ...AutoOffsetReset, ...Producer.*, ...Creation.*, DlqTopicName, DeserializationErrorPolicy`n  - トピック名の解決は 完全名（<base>_<tf>_live）> 短縮（<base>_<tf>）> ベース（<base>）の優先順
- POCO 属性 / 既定
  - 例: [KsqlTopic], [KsqlKey], [KsqlTimestamp], [KsqlTable]`n- ランタイム既定値
  - 例: AutoOffsetReset=Latest, utoCommit=true, PartitionCount=1, ReplicationFactor=1`n
代表キー（例）
- 接続: KsqlDsl:Common:BootstrapServers, KsqlDsl:SchemaRegistry:Url, KsqlDsl:KsqlDbUrl`n- DLQ: KsqlDsl:DlqTopicName（推奨値: dead_letter_queue）, KsqlDsl:DeserializationErrorPolicy`n- Consumer: KsqlDsl:Topics.<name>.Consumer.GroupId, ...AutoOffsetReset`n- Producer: KsqlDsl:Topics.<name>.Producer.*`n- トピック作成: KsqlDsl:Topics.<name>.Creation.{ NumPartitions, ReplicationFactor, Configs }`n- Table キャッシュ: KsqlDsl:Entities[].BaseDirectory`

