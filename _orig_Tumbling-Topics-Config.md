Purpose: Summary of topic naming and retention (recommended values) for tumbling series.

## Naming rules (examples)
- 1s rows (raw data compaction): `<base>_1s_rows`
- Latest of 1s rows: `<base>_1s_rows_last`
- 1m/5m live: `<base>_<tf>_live` (e.g., `bar_1m_live`)
- 1m/5m base: `<base>_<tf>` (e.g., `bar_1m`)

## Retention (guidelines)
- `_live`: 10–30 minutes (e.g., 900000–1800000 ms)
- `<base>_1m`: 7–30 days (e.g., 604800000–2592000000 ms)
- `<base>_5m`: 14–60 days (e.g., 1209600000–5184000000 ms)
- `_1s_rows`: 5–30 minutes (for observation/validation)

## appsettings (excerpt)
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

Related: [Appsettings](Appsettings), [Tumbling-Consumption](Tumbling-Consumption)
