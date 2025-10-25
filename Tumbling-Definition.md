目的: Tumbling の最小定義と LINQ DSL の要点。

## 最小の定義（短い）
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

## オプション
- Window 幅: `new Windows { Minutes = new[] { 1, 5, 15 } }`
- Continuation（carry-forward）: `continuation: true`
- スケジュール制約（取引時間帯など）: `TimeFrame<MarketSchedule>(...)` を併用

関連: [Tumbling-Overview](Tumbling-Overview), [KSQL-API](KSQL-API)

