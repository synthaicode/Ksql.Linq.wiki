目的: Tumbling 系列のトピック命名と保持（retention）・推奨値のまとめ。

## 命名規則（例）
- 1s rows（生データ圧縮）: `<base>_1s_rows`
- 1s rows の最新: `<base>_1s_rows_last`
- 1m/5m ライブ: `<base>_<tf>_live`（例: `bar_1m_live`）
- 1m/5m ベース: `<base>_<tf>`（例: `bar_1m`）

## 保持期間（目安）
- `_live`: 10〜30 分（例: 900000〜1800000 ms）
- `<base>_1m`: 7〜30 日（例: 604800000〜2592000000 ms）
- `<base>_5m`: 14〜60 日（例: 1209600000〜5184000000 ms）
- `_1s_rows`: 5〜30 分（観測/検証用途）

## appsettings（抜粋）
```json
{
  "KsqlDsl": {
    "Topics": {
      "bar_1m": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "604800000" }
        }
      },
      "bar_1m_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "900000" }
        }
      }
    }
  }
}
```

関連: [Appsettings](Appsettings), [Tumbling-Consumption](Tumbling-Consumption)

