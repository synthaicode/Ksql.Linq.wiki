# ksql function compatibility (20251212)

This note documents the compatibility changes made on 2025-12-12 to keep generated KSQL working across a stricter ksqlDB runtime.

## Why this change happened

In physical tests, several queries failed when running against hub rows inputs (`*_1s_rows`) and/or a ksqlDB runtime that does not accept some function shapes.

Typical failures:
- nested aggregates inside wrappers (e.g. `ROUND(AVG(...), 1)`) did not get hub overrides applied, resulting in unresolved columns
- `WindowStartRaw = new DateTimeOffset(...).ToUnixTimeMilliseconds()` leaked into KSQL, causing syntax/type errors
- `EXTRACT(...)` date-part shapes failed on this runtime
- `UPPER/LOWER` were not available (function not found)

## Mapping changes (C# → KSQL)

### String casing

| C# | Old | New |
| --- | --- | --- |
| `s.ToUpper()` | `UPPER(s)` | `UCASE(s)` |
| `s.ToLower()` | `LOWER(s)` | `LCASE(s)` |

### Date parts (epoch-millis inputs)

On this runtime, `TIMESTAMPTOSTRING` expects `BIGINT epochMilli` for window-bound timestamps (e.g. `WINDOWSTART`), so date parts are emitted as:

| Function | Old (example) | New (example) |
| --- | --- | --- |
| `Year(dt)` | `EXTRACT(YEAR FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'yyyy', 'UTC') AS INT)` |
| `Month(dt)` | `EXTRACT(MONTH FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'MM', 'UTC') AS INT)` |
| `Day(dt)` | `EXTRACT(DAY FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'dd', 'UTC') AS INT)` |
| `Hour(dt)` | `EXTRACT(HOUR FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'HH', 'UTC') AS INT)` |
| `Minute(dt)` | `EXTRACT(MINUTE FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'mm', 'UTC') AS INT)` |
| `Second(dt)` | `EXTRACT(SECOND FROM CAST(dt AS TIMESTAMP))` | `CAST(TIMESTAMPTOSTRING(CAST(dt AS BIGINT), 'ss', 'UTC') AS INT)` |

## Hub rows CTAS policy notes

### Nested aggregate overrides (hub rows inputs)

For hub rows (`*_1s_rows`), the builder applies “hub overrides” so aggregate arguments use hub columns like `SUMBID`, `CNT`, etc.

This was extended to cover wrappers such as:
- `ROUND(AVG(x), 1)`
- other non-aggregate wrappers that contain aggregates as arguments

So the inner aggregate also receives the override, and a compatible shape like below is produced:
- `ROUND(AVG(<qualified hub column>), 1)` or
- `ROUND(SUM(<hubSumCol>)/SUM(CNT), 1)` (when `SUM* + CNT` columns exist)

### `WindowStartRaw` exclusion

`WindowStartRaw` is treated as a logical column restored from the windowed key/bucket on the client side (TimeBucket/TableCache policy).
For hub flows it is excluded from CTAS projection to prevent invalid KSQL.

## Typical impact patterns

- Queries that use `ToUpper()` / `ToLower()` in SELECT / GROUP BY / ORDER BY
- Queries that apply `SqlFuncs.Year/Month/...` to window-bound timestamps (`WindowStart()` / `WINDOWSTART`-like values)
- Hub rows flows (`*_1s_rows`) that contain nested aggregates inside wrappers (e.g. `ROUND(AVG(...), 1)`)

