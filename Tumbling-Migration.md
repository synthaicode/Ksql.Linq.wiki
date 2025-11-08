Purpose: Document how to backfill historical datasets (e.g., 1m/5m/1h) via `TimeBucket.WriteAsync` and ensure/refresh the `rows_last` snapshot table.

## Overview (Write then rows_last)
- Backfill base frames (`<base>_1m`/`_5m`/`_1h`) using `TimeBucket.WriteAsync<T>`
- `rows_last` (`<base>_1s_rows_last`) is a snapshot table built from 1s rows; it is not updated by WriteAsync, so handle it separately as below

## Ensure rows_last table (create-if-missing)
If missing, create the `rows_last` table automatically.

TimeBucket backfill (typical for historical data):
```csharp
await TimeBucket.WriteAsync<Bar1m>(ctx, Period.Minutes(1), new Bar1m {
  Broker = broker,
  Symbol = symbol,
  Open = o,
  High = h,
  Low = l,
  Close = c,
  Volume = v,
  TimestampUtc = ts
});
```

Then ensure `<base>_1s_rows_last` exists:
```csharp
await ctx.EnsureRowsLastTableAsync<Bar>();
// Note: Pass the base entity (e.g., Bar). Do not pass timeframe types like Bar1m/Bar5m.
```

### Notes (base type and CTAS)
- EnsureRowsLastTableAsync<T> expects the base entity type (e.g., `Bar`), not timeframe types
- Snapshot table name is `<base>_1s_rows_last`; it is independent of window frames
- `KsqlContext.SchemaRegistration` prepares `<base>_1s_rows`, and CTAS for `*_1s_rows_last` can be created on demand (create‑if‑missing) if needed for checks/monitoring

### Backfill checklist
- [ ] Write historical frames (1m/5m/1h, etc.) via `TimeBucket.WriteAsync`
- [ ] `EnsureRowsLastTableAsync<Base>` to verify/create `rows_last`
- [ ] If needed, CTAS or rehydrate `rows_last` from 1s rows
- [ ] Start/verify continuation (live read/monitoring/backfill)

## Appsettings overlays (optional)
- Configure via code (builder/fluent API) or environment variables (`KsqlDsl__...`) or command line
- Use `appsettings.{Environment}.json` over `appsettings.json`
- Defaults via `[DefaultValue]` apply when not overridden

If a `KsqlContext` already exists:
```csharp
await ctx.EnsureRowsLastTableAsync<Bar>();
```

Notes
- `*_1s_rows_last` can be created via CTAS (create‑if‑missing). This is helpful to support continuation/live warm‑up and backfill.

## 3 ways to refresh rows_last
1) CTAS rebuild (full)
```sql
DROP TABLE IF EXISTS <base>_1s_rows_last;
CREATE TABLE <base>_1s_rows_last AS
SELECT LATEST_BY_OFFSET(*)
FROM <base>_1s_rows
GROUP BY <keys>;
```
- Scan 1s rows from earliest and recompute latest records per key. Heavy on large histories.

2) Append a fresh record into 1s rows (per key)
```csharp
await ctx.Set<Tick1s>().AddAsync(new Tick1s
{
  Broker = broker,
  Symbol = symbol,
  Bid = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- Ensures latest key exists. If used for continuation flows, ensure timeframe handling is consistent.

3) Update rows_last directly (only if your policy allows)
```csharp
await ctx.Set<RowsLast>().AddAsync(new RowsLast
{
  Broker = broker,
  Symbol = symbol,
  Price = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- Caution: Prefer CTAS rebuild for correctness; direct updates depend on compaction/retention and table design.

## Continuation vs rows_last (important)
- Continuation = live continuation of windows; it uses live topics and can backfill via warm‑up
- If you re‑create rows_last during continuation, confirm timeframe logic to avoid gaps/overlaps

## Quick recipe (only 1m frame)
1) Backfill `TimeBucket.WriteAsync<Bar1m>`
2) `await ctx.EnsureRowsLastTableAsync<Bar>();`
3) Refresh rows_last via CTAS or new 1s records as needed
4) Start/verify live read and backfill

See also: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Schedule-Last](Tumbling-Schedule-Last), [Tumbling-Topics-Config](Tumbling-Topics-Config)
