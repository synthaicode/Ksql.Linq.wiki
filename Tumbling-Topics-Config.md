目的: Tumbling 系列のトピック命名と保持（retention）のまとめ。

## 命名規則（分・時・日）
- 1s rows（生データ圧縮）: `<base>_1s_rows`
- 1s rows の最新: `<base>_1s_rows_last`
- 分（1m/5m/15m ...）
  - ライブ: `<base>_<tf>_live`（例: `bar_1m_live`）
  - ベース: `<base>_<tf>`（例: `bar_1m`）
- 時（1h/6h/12h ...）
  - ライブ: `<base>_<tf>_live`（例: `bar_1h_live`, `bar_6h_live`）
  - ベース: `<base>_<tf>`（例: `bar_1h`, `bar_6h`）
- 日（1d）
  - ライブ: `<base>_1d_live`
  - ベース: `<base>_1d`

一般ルール
- `<base>` は系列の論理名（例: `bar`, `ohlc`, `agg_price`）。
- `<tf>` は単位付きの幅（例: `1m`, `5m`, `15m`, `1h`, `6h`, `12h`, `1d`）。
- ライブ（`_live`）は購読向けの短期保持、ベースは参照・復元向けの長期保持。

## 保持期間（目安）
- `_live`（分・時）: 10〜120 分（例: 900000〜7200000 ms）
- `<base>_1m`: 7〜30 日（例: 604800000〜2592000000 ms）
- `<base>_5m`: 14〜60 日（例: 1209600000〜5184000000 ms）
- `<base>_1h`: 30〜180 日（例: 2592000000〜15552000000 ms）
- `<base>_1d`: 180〜730 日（例: 15552000000〜63072000000 ms）
- `_1s_rows`: 5〜30 分（観測/検証用途）

## appsettings（抜粋）
```json
{
  "KsqlDsl": {
    "Topics": {
      "bar_1h": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "15552000000" }
        }
      },
      "bar_1h_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "3600000" }
        }
      },
      "bar_1d": {
        "Creation": {
          "NumPartitions": 6,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "31536000000" }
        }
      },
      "bar_1d_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "86400000" }
        }
      }
    }
  }
}
```

関連: [Appsettings](Appsettings), [Tumbling-Consumption](Tumbling-Consumption)

## 補足（実運用のヒント）
- 中間粒度の例: `3h`/`12h` なども同様に `<base>_3h`, `<base>_3h_live`, `<base>_12h`, `<base>_12h_live`。
- 命名規約の正規化: すべて小文字、英数字とアンダースコアのみ推奨（Kafka topic の互換性確保）。
- バージョニング: 仕様変更時は `<base>_v2_1m` のように base にバージョン接頭辞を付与して移行を明確化。
- タイムゾーン/日付境界: `1d` は UTC 境界を前提。市場日に合わせる場合は `TimeFrame` で dayKey を与え、`1d` は上位集計として扱う。
- cleanup.policy: 集約済みの tumbling 系列は通常 `delete`。`rows_last` などは用途により `compact` を検討。
- パーティション数の目安: `_live` は 2〜4、ベースは 3 以上（復元性能とトラフィックで調整）。
