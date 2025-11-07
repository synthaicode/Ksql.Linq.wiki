Purpose: Explain minimal and secure appsettings for Kafka/Schema Registry/ksqlDB connections, with practical variants.

**One-line Summary**: Shows minimal `appsettings.json` for connecting to Kafka/ksqlDB and safer variations.

**What You Can Achieve**
- Connect to local Kafka/Schema Registry/ksqlDB with minimal settings.
- Connect securely with SASL_SSL (e.g., Confluent Cloud).
- Diagnose configuration issues independently.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Connect with Minimal Configuration**
- Three required keys: `KsqlDsl:Common:BootstrapServers`, `KsqlDsl:SchemaRegistry:Url`, `KsqlDsl:KsqlDbUrl`.
- `ClientId` is optional but recommended.

```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "127.0.0.1:39092",
      "ClientId": "my-app"
    },
    "SchemaRegistry": {
      "Url": "http://127.0.0.1:18081"
    },
    "KsqlDbUrl": "http://127.0.0.1:18088"
  }
}
```

Notes:
- The OSS reads the `KsqlDsl` section (default section name).
- If `SchemaRegistry.Url` is set, an unset `KsqlDbUrl` is inferred as the same host:8088. Explicitly setting it is recommended.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Connect Securely with SASL_SSL**
- Example: Confluent Cloud (SASL_SSL + PLAIN).
- Override secrets via `dotnet user-secrets`, environment variables, or `appsettings.Production.json`.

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
    "SchemaRegistry": {
      "Url": "https://<sr-host>:8081"
    },
    "KsqlDbUrl": "https://<ksqldb-host>:8088"
  }
}
```

Tips:
- If certificate validation is required on Windows/Linux, use `Common.SslCaLocation`, etc.
- Additional Kafka client settings can be passed via `Common.AdditionalProperties` as key/value pairs.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Connect to SSL with Self-signed Certificates**

```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "kafka.internal:9093",
      "ClientId": "my-app",
      "SecurityProtocol": "Ssl",
      "SslCaLocation": "/etc/ssl/certs/ca.pem",
      "SslCertificateLocation": "/etc/ssl/certs/client.pem",
      "SslKeyLocation": "/etc/ssl/private/client.key",
      "SslKeyPassword": "${SSL_KEY_PASS}"
    },
    "SchemaRegistry": { "Url": "https://sr.internal:8081" },
    "KsqlDbUrl": "https://ksqldb.internal:8088"
  }
}
```

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Common Additional Settings (as needed)**
- `Topics.{topic}.Creation.*`: Auto-create topics (partitions/retention, etc.).
- `DlqTopicName` and `DlqOptions.*`: DLQ topic settings.
- `Entities` (local cache): only when needed; otherwise omit.

All keys correspond one-to-one with class definitions in `Configuration-Reference`.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Self-diagnose Issues**
- Connectivity checks
  - Verify reachability to `KsqlDsl:Common:BootstrapServers` using `kcat -b` (or `docker exec ... kafka-topics.sh --list`).
  - Confirm `SchemaRegistry.Url` and `KsqlDbUrl` return 200/JSON via browser/`curl`.
- For 401/403
  - Recheck SASL/cert settings, user privileges, and ACLs.
- For timeouts
  - Check firewall/NAT/proxy and hostname resolution (`/etc/hosts`).
- Type/serialization failures
  - Verify Schema Registry compatibility/registration and Avro mapping (annotations/attributes) of target entities.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Success Checklist**
- Application starts with `dotnet run` and initializes without exceptions.
- Can access ksqlDB REST (`KsqlDbUrl`).
- After producing, consumer handlers like `ForEachAsync()` run.
- DLQ topic auto-created and errors forwarded when applicable.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


Notes (implementation facts)
- The core binds the `KsqlDsl` section to `KsqlDslOptions`.
- `Common.*` is Kafka client settings; `SchemaRegistry.Url` is required; `KsqlDbUrl` is the REST endpoint.
- Currently, Schema Registry auth details (e.g., Basic auth) exist as options but the client creation uses only `Url/MaxCachedSchemas/RequestTimeoutMs`.

---
NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.

NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 / 18081 / 18088 を使用します。サンプル設定はこのポートに揃えています。外部のKafka/ksqlDB/SRを使う場合は各URLを環境に合わせて変更してください。


**Control Tumbling/Windowing Topics**
- Purpose: Assign partitions and retention in bulk to generated timeframe topics (e.g., `bar_1m_live`).
- Mechanism: `KsqlDsl:Topics` key matching searches “full name → shortened to base by underscores” (e.g., `bar_1m_live` → `bar_1m`).
- Note: `.pub` and `.int` inherit structural settings from the base name. You cannot specify `Creation` on `.pub`/`.int` themselves.

Example 1) Specify the 1m series (`bar_1m`) together (1-hour retention)
```json
"KsqlDsl": {
  "Topics": {
    "bar_1m": {
      "Creation": {
        "NumPartitions": 3,
        "ReplicationFactor": 1,
        "Configs": {
          "retention.ms": "3600000",
          "cleanup.policy": "delete"
        }
      }
    }
  }
}
```
- Applied to: topics in the same series based on `bar_1m`, such as `bar_1m_live`.

Example 2) Override live only (2 partitions, 5-minute retention)
```json
"KsqlDsl": {
  "Topics": {
    "bar_1m": { "Creation": { "NumPartitions": 3 } },
    "bar_1m_live": {
      "Creation": {
        "NumPartitions": 2,
        "Configs": { "retention.ms": "300000" }
      }
    }
  }
}
```


Notes:
- Manage Kafka retention with `Creation.Configs.retention.ms` (Kafka setting). Set `cleanup.policy` as needed.
- ksqlDB DDL may also include `RETENTION_MS` (default 7 days for row streams). Topic retention is controlled via `Configs.retention.ms` above.
- `.pub`/`.int` indicate public/internal roles; structure (partitions/replication/configs) follows the base name’s `Creation`.





