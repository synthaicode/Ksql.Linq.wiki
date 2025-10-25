Purpose: Minimal LINQ DSL needed to define Tumbling windows and aggregates.

## Basic definition (LINQ → KSQL)
```csharp
modelBuilder.Entity<Bar>().ToQuery(q => q.From<Tick>()
  .Tumbling(r => r.TimestampUtc, new Windows { Minutes = new[] { 1, 5 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar
  {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  }));
```

## Options
- Window sizes: `new Windows { Minutes = new[] { 1, 5, 15 } }` (also supports `Hours`, `Days`)
- Continuation (carry‑forward): `continuation: true`
- Scheduling (e.g., market hours): use `TimeFrame<MarketSchedule>(...)` where supported

Related: [Tumbling-Overview](Tumbling-Overview), [KSQL-API](KSQL-API)
