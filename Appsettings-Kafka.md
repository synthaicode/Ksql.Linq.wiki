**1行サマリ**: Kafka/KsqlDB に接続するための `appsettings.json` 最小構成と安全なバリエーションを示します。

**達成できる結果**
- ローカルの Kafka/Schema Registry/ksqlDB へ最小設定で接続できる。
- SASL_SSL（Confluent Cloud 等）で安全に接続できる。
- 設定トラブルを自分で切り分けできる。

---

**最小構成で接続できる**
- 必須キーは3つ: `KsqlDsl:Common:BootstrapServers`, `KsqlDsl:SchemaRegistry:Url`, `KsqlDsl:KsqlDbUrl`。
- `ClientId` は任意だが設定を推奨。

```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "localhost:9092",
      "ClientId": "my-app"
    },
    "SchemaRegistry": {
      "Url": "http://localhost:8081"
    },
    "KsqlDbUrl": "http://localhost:8088"
  }
}
```

メモ:
- 本OSSは `KsqlDsl` セクションを読み込みます（既定セクション名）。
- `SchemaRegistry.Url` を指定すると、未設定時の `KsqlDbUrl` は同ホスト:8088 を推定します。明示指定を推奨。

---

**SASL_SSL で安全に接続できる**
- 代表例: Confluent Cloud（SASL_SSL + PLAIN）。
- 秘密情報は `dotnet user-secrets`・環境変数・`appsettings.Production.json` で上書きしてください。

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

ヒント:
- Windows/Linux の証明書検証を通す必要がある場合は `Common.SslCaLocation` 等を併用。
- 追加の Kafka クライアント設定は `Common.AdditionalProperties` にキー/値で渡せます。

---

**自己署名証明書の SSL に接続できる**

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

**よくある追加設定（必要な分だけ）**
- `Topics.{topic}.Creation.*`: トピックの自動作成（パーティション数/retention 等）。
- `DlqTopicName` と `DlqOptions.*`: DLQ（死活行き）トピック設定。
- `Entities`（ローカルキャッシュ）: 必要時のみ。不要なら設定不要。

いずれもキーは `docs/configuration_reference.md` のクラス定義と1対1で対応しています。

---

**トラブルを自己診断できる**
- 接続チェック
  - `KsqlDsl:Common:BootstrapServers` 宛に `kcat -b`（または `docker exec ... kafka-topics.sh --list`）で到達性を確認。
  - `SchemaRegistry.Url` と `KsqlDbUrl` はブラウザ/`curl` で 200/JSON 応答を確認。
- 401/403 の場合
  - SASL/証明書設定の漏れ、ユーザー権限、ACL を再確認。
- タイムアウトの場合
  - ファイアウォール/NAT/プロキシ、ホスト名解決（`/etc/hosts`）を確認。
- 型やシリアライズの失敗
  - Schema Registry の互換性/登録有無、対象エンティティの Avro マッピング（注釈/属性）を確認。

---

**成功確認のチェックリスト**
- `dotnet run` で起動し、例外なく初期化できた。
- ksqlDB の REST にアクセスできる（`KsqlDbUrl`）。
- Producer で送信後、Consumer で `ForEachAsync()` などのハンドラが実行された。
- 必要に応じ、DLQ トピックが自動生成され、エラーが転送された。

---

補足（実装の事実）
- 本体は `KsqlDsl` セクションを `KsqlDslOptions` にバインドします。
- `Common.*` は Kafka クライアント設定、`SchemaRegistry.Url` は必須、`KsqlDbUrl` は REST 接続先です。
- 現状、Schema Registry の認証詳細（Basic 認証等）はオプションとして定義済みですが、クライアント生成では `Url/MaxCachedSchemas/RequestTimeoutMs` のみを使用しています。

---

**Tumbling/Windowing のトピックを制御できる**
- 目的: 生成される時間枠トピック（例: `bar_1m_live` など）に対し、パーティション数や保持期間を一括で与える。
- 仕組み: `KsqlDsl:Topics` のキー一致は「完全名 → アンダースコア区切りでベースに短縮（例: `bar_1m_live` → `bar_1m`）」の順で検索。
- 注意: `.pub` と `.int` はベース名の構造設定を継承します。`.pub`/`.int` 自体に `Creation` は書けません。

例1）1m 系列（`bar_1m`）をまとめて指定（保持期間1時間）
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
- 適用先の例: `bar_1m_live` など、`bar_1m` をベースとする同系列トピックに波及します。

例2）ライブだけ上書き（2分割・保持5分）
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


メモ:
- Kafka の保持は `Creation.Configs.retention.ms`（Kafka設定）で管理します。必要に応じて `cleanup.policy` も設定してください。
- ksqlDB DDL 側にも `RETENTION_MS` が入るケースがあります（行ストリームの既定は7日）。Kafkaトピック側の保持は上記 `Configs.retention.ms` で統制可能です。
- `.pub`/`.int` は公開/内部の役割を示すサフィックスで、構造（パーティション/レプリカ/Configs）はベース名の `Creation` に従います。
