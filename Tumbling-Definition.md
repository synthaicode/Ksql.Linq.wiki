Purpose: Minimal LINQ DSL needed to define Tumbling windows and aggregates.

## Options
- Window sizes: `new Windows { Minutes = new[] { 1, 5, 15 } }` (also supports `Hours`, `Days`)
- Continuation (carry‑forward): `continuation: true`
- Scheduling (e.g., market hours): use `TimeFrame<MarketSchedule>(...)` where supported

Related: [Tumbling-Overview](Tumbling-Overview), [KSQL-API](KSQL-API)


## WindowStart policy
- g.WindowStart() maps to DTO BucketStart, but is not injected as a value column in CTAS (reconstruct from windowed key).
- For pull queries that specify a window boundary, use WHERE WINDOWSTART=<millis> (do not project it).

