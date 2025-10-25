Appsettings の要点を簡潔にまとめます。まず「適用順（オーバーライド順）」を把握してください。

## 適用順（オーバーライド順）
- コードでの明示指定（Builder/Fluent API）
- 環境変数（`DOTNET_`/`KsqlDsl__...` など）
- `appsettings.{Environment}.json`
- `appsettings.json`
- 既定値（ライブラリのデフォルト）

メモ: .NET 構成は AddJsonFile/AddEnvironmentVariables/AddCommandLine の追加順にマージされます。最後に追加したものが優先されます。`KsqlContextBuilder` に渡す前に、意図した順序で構成を作ってください。

## 最小構成（短い例）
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

## 主なキー（抜粋）
- `KsqlDsl.Common.*`: Kafka Producer/Consumer の基本（`BootstrapServers` など）
- `KsqlDsl.SchemaRegistry.Url`: Schema Registry の URL
- `KsqlDsl.KsqlDbUrl`: ksqlDB REST の URL
- `KsqlDsl.DlqTopicName`, `KsqlDsl.DeserializationErrorPolicy`: DLQ 関連
- `KsqlDsl.Topics.<name>.Creation.*`: トピック作成（パーティション、レプリケーション、保持期間など）
- `KsqlDsl.Topics.<name>.Consumer|Producer.*`: Consumer/Producer の上書き

## クラウド Kafka（SASL_SSL）の短い例
```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "<broker1>:9092,<broker2>:9092",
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

## Table/TimeBucket のステートストア（RocksDB）
- 説明と設定の詳細は Tumbling 側に移動しました → [Tumbling-State-Store](Tumbling-State-Store)

## 参照
- Kafka 接続オプションの詳細: [Appsettings-Kafka](Appsettings-Kafka)
- 全設定の網羅リファレンス: [Configuration-Reference](Configuration-Reference)

