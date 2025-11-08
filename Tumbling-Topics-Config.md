Purpose: Summary of topic naming and retention for tumbling series.

## Naming Rules (minute/hour/day)
- 1s rows (raw data compaction): `<base>_1s_rows`
- Latest of 1s rows: `<base>_1s_rows_last`
- Minute (1m/5m/15m ...)
  - Live: `<base>_<tf>_live` (e.g., `bar_1m_live`)
  - Base: `<base>_<tf>` (e.g., `bar_1m`)
- Hour (1h/6h/12h ...)
  - Live: `<base>_<tf>_live` (e.g., `bar_1h_live`, `bar_6h_live`)
  - Base: `<base>_<tf>` (e.g., `bar_1h`, `bar_6h`)
- Day (1d)
  - Live: `<base>_1d_live`
  - Base: `<base>_1d`

General rules
- `<base>` is the logical name of the series (e.g., `bar`, `ohlc`, `agg_price`).
- `<tf>` is the width with unit (e.g., `1m`, `5m`, `15m`, `1h`, `6h`, `12h`, `1d`).
- Live (`_live`) has short retention for subscriptions; Base has long retention for reference and restoration.

## Retention (guidelines)
- `_live` (minute/hour): 10–120 minutes (e.g., 900000–7200000 ms)
- `<base>_1m`: 7–30 days (e.g., 604800000–2592000000 ms)
- `<base>_5m`: 14–60 days (e.g., 1209600000–5184000000 ms)
- `<base>_1h`: 30–180 days (e.g., 2592000000–15552000000 ms)
- `<base>_1d`: 180–730 days (e.g., 15552000000–63072000000 ms)
- `_1s_rows`: 5–30 minutes (for observation/validation)

## appsettings (excerpt)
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

Related: [Appsettings](Appsettings), [Tumbling-Consumption](Tumbling-Consumption)

## Notes (operational tips)
- Intermediate granularities: e.g., `3h`/`12h` follow the same pattern: `<base>_3h`, `<base>_3h_live`, `<base>_12h`, `<base>_12h_live`.
- Naming normalization: recommend all lowercase, alphanumeric and underscores only (for Kafka topic compatibility).
- Versioning: when specs change, add a version prefix to base like `<base>_v2_1m` to make migration explicit.
- Time zone/date boundaries: `1d` assumes UTC boundaries. If aligning with market days, provide a dayKey via `TimeFrame` and treat `1d` as an upper aggregation.
- cleanup.policy: Aggregated tumbling series usually use `delete`. Consider `compact` for things like `rows_last` depending on use.
- Partition count guideline: `_live` 2–4, base 3+ (tune for restoration performance and traffic).


## Retention notes
- Avoid too-short etention.ms on input sources (e.g., deduprates), which can disrupt ingestion/re-aggregation. Keep sources longer, _live short (subscriptions), and <base>_<tf> long enough for recovery/reference.

