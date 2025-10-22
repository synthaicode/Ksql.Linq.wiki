**appsettings.json との関係**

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
- 設定ひな形と解説: `C:\dev\Ksql.Linq\examples\configuration\README.md`
- 基本 appsettings: `C:\dev\Ksql.Linq\examples\configuration\appsettings.json`
- 環境別設定例: `C:\dev\Ksql.Linq\examples\configuration\appsettings.Development.json`, `appsettings.Production.json`
- 拡張マッピング設定: `C:\dev\Ksql.Linq\examples\configuration-mapping\appsettings.json`

**ステートストア（RocksDB）の保存先**
- テーブルキャッシュ等の RocksDB ルートは `KsqlDsl:Entities[].BaseDirectory` で指定できます。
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
- Tumbling 等での内部ステート（RocksDB）自体はランタイム依存ですが、コンテナでは永続ボリュームへマウントし、[Tumbling](Tumbling) の Dockerfile セクションを参考にディレクトリを指定してください。
