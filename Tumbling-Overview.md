Purpose: This page provides a high‑level overview of Tumbling (time‑windowed) aggregation in Ksql.Linq and how it is produced and consumed. See the linked pages for details.

## Summary
- From a tick/stream of events, generate fixed‑size time windows (e.g., 1m/5m) and compute OHLC or other aggregates.
- Ksql.Linq translates a LINQ DSL into KSQL (CSAS/CTAS) and materializes state via Kafka Streams/Streamiz with a local RocksDB store.

## Concepts
- Window: the time bucket (e.g., 1m, 5m, 15m, 60m, 1d)
- Continuation: carry the last Close across gaps so windows remain continuous
- Live vs Base: hot layer (`*_live`) for current windows, and base topics for retained history
- rows_last: snapshot table of latest per key derived from 1s rows (see [Tumbling-Schedule-Last](Tumbling-Schedule-Last))

## Operational notes
- Consumer groups and leaders: live consumption typically runs with one consumer group per live stream; use stable `GroupId` and consider manual/auto commit policies to avoid disruptive rebalances.
- 1s rows hub: `<base>_1s_rows` acts as a hub of 1‑second ticks; optionally maintain `rows_last` for quick checks. Keep `_live` small via retention; rely on idempotent re‑hydration to rebuild state when needed.

## Page map
- Definition (LINQ): [Tumbling-Definition](Tumbling-Definition)
- Consumption: [Tumbling-Consumption](Tumbling-Consumption)
- Topics/config: [Tumbling-Topics-Config](Tumbling-Topics-Config)
- State store: [Tumbling-State-Store](Tumbling-State-Store)
- Schedule/rows_last: [Tumbling-Schedule-Last](Tumbling-Schedule-Last)
- Migration/backfill: [Tumbling-Migration](Tumbling-Migration)

Related: [Streams-and-Tables](Streams-and-Tables), [Sequence-and-Observation](Sequence-and-Observation)
