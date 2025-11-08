Purpose: Describe how to use MarketSchedule with TimeFrame to limit tumbling windows to trading hours, and how `rows_last` (latest 1s snapshot) fits in.

## MarketSchedule with TimeFrame
- Use case: only aggregate during market hours (e.g., 09:00–15:00 UTC), skipping off‑hours.
- Syntax: `TimeFrame<MarketSchedule>(join, dayKey: s => s.MarketDate)`
  - Example join: `r.Broker == s.Broker && r.Symbol == s.Symbol && s.OpenTimeUtc <= r.TimestampUtc && r.TimestampUtc < s.CloseTimeUtc`
  - `dayKey`: key used to group per trading day. If your schedule’s day is not UTC calendar day, use a field such as `MarketDate`.
- Notes:
  - Treat `OpenTimeUtc`/`CloseTimeUtc` as inclusive/exclusive respectively; Close is typically exclusive.
  - A pure `1d` window is UTC‑based. When day boundaries differ, prefer TimeFrame to align business day windows; treat `1d` as a generic baseline only.
- Relation to Continuation:
  - With `continuation: true`, the next window’s open carries the previous Close across gaps (carry‑forward). Outside the schedule, carry‑forward does not apply.

## MarketSchedule schema
POCO (C#)
```csharp
[KsqlTable("market_schedule")]
public class MarketSchedule
{
  [KsqlKey(0)] public string Broker { get; set; } = string.Empty;
  [KsqlKey(1)] public string Symbol { get; set; } = string.Empty;
  public DateOnly MarketDate { get; set; }          // Trading day (local business definition)
  public DateTime OpenTimeUtc  { get; set; }        // UTC
  public DateTime CloseTimeUtc { get; set; }        // UTC
  public DateTime? BreakStartUtc { get; set; }      // Optional
  public DateTime? BreakEndUtc   { get; set; }      // Optional
}
```

KSQL (DDL)
```sql
CREATE TABLE market_schedule (
  Broker STRING KEY,
  Symbol STRING KEY,
  MarketDate DATE,
  OpenTimeUtc TIMESTAMP,
  CloseTimeUtc TIMESTAMP,
  BreakStartUtc TIMESTAMP,
  BreakEndUtc TIMESTAMP
);
```

Guidelines
- Store Open/Close/Break in UTC; keep `MarketDate` as your business day key.
- In TimeFrame, set `dayKey: s => s.MarketDate`; ticks outside 09:00–15:00 (per schedule) are ignored.
- Holidays/closed days can be represented with Open=Close.

## rows_last (latest 1s snapshot)
- Purpose: auxiliary table that keeps only the latest 1‑second record per key.
- DDL (idea):
  - `CREATE TABLE <base>_1s_rows_last AS SELECT LATEST_BY_OFFSET(*) FROM <base>_1s_rows GROUP BY keys;`
- Usage:
  - For UI/ops checks and as a quick presence/health indicator.
- Retention:
  - If using compaction (`cleanup.policy=compact`), snapshot keeps only latest; combine with `delete` as needed.
  - 1s rows are usually short‑retained (e.g., 5–30 minutes), while base frames retain longer.

### Continuation interplay
- Continuation carries the last Close across windows during active schedule; `rows_last` simply reflects the latest tick per key and does not itself apply carry‑forward.
- If you re‑create rows_last during live continuation, ensure its timing aligns with the TimeFrame to avoid gaps or stale Close.
- Do not use rows_last as the driver for continuation; let windows open from ticks per schedule.

## Example (ticks → 1m windows)
Setup
- MarketSchedule: 2025‑01‑15, open 09:00:00 UTC, close 15:00:00 UTC; mid‑day break 11:30–12:30 UTC
- `continuation=true`, key Broker=BRK, Symbol=AAA

Ticks (excerpt)
```
08:59:58  AAA 100.0   # off‑hours
09:00:05  AAA 100.5   # start of session; first tick
09:00:20  AAA 101.0
09:00:50  AAA 100.8
09:01:40  AAA 100.7
11:29:50  AAA 101.2
12:10:00  AAA 101.3   # within break (ignored)
12:30:10  AAA 101.1   # session resumes
15:00:00  AAA 101.0   # at close (exclusive)
```

Resulting 1m windows (illustrative)
```
09:00:00–09:01:00  O=100.5 H=101.0 L=100.5 C=100.8
09:01:00–09:02:00  O=100.8 H=100.8 L=100.7 C=100.7   # 09:01 open uses previous Close
...
11:30:00–12:30:00  break (no bars)
12:30:00–12:31:00  O=101.1 H=101.1 L=101.1 C=101.1
```

Notes
- With `continuation=false`, the 09:01 Open would not backfill from 09:00 Close.
- The close timestamp is exclusive; treat bars as half‑open intervals.

Related: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Topics-Config](Tumbling-Topics-Config)

## 5‑minute example
Consider whether to compute native 5‑minute bars or derive from 1‑minute bars.
- Native 5m: aggregate source ticks per 5‑minute window directly.
- Derived: resample from 1m bars; ensure alignment and semantics match your needs.

LINQ DSL (native 5m)
```csharp
modelBuilder.Entity<Bar5m>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>(/* join */, dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Minutes = new[] { 5 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar5m {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  });
```

Topics/retention (example)
- Topics: `bar_5m_live`, `bar_5m`
- Retention: keep `_live` short (e.g., 10–30 min), `_5m` longer (e.g., 14–60 days). See [Tumbling-Topics-Config](Tumbling-Topics-Config).

## 1‑hour example
Points
- TimeFrame enforces active session; off‑session ticks are ignored.
- With `continuation=true`, gaps within session carry the last Close forward.
- If no ticks occur within an hour window, that bar may be absent.

LINQ DSL (1h)
```csharp
modelBuilder.Entity<Bar1h>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>(/* join */, dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Hours = new[] { 1 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar1h {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  });
```

Topics/retention (example)
- Topics: `bar_1h_live`, `bar_1h`
- Retention: `_live` 10–120 min, `_1h` 30–180 days. See [Tumbling-Topics-Config](Tumbling-Topics-Config).

## Aggregation vs resampling (practical note)
- When computing multiple frames (1m/5m/1h), using native aggregation per frame ensures window‑aligned Open/Close taken from the first/last tick in the window.
- Resampling coarser frames from finer bars may miss intra‑window extremes; prefer native aggregation when correctness matters.