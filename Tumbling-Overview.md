Purpose: This page provides a high‑level overview of Tumbling (time‑windowed) aggregation in Ksql.Linq and how it is produced and consumed. See the linked pages for details.

## Summary
- From a tick/stream of events, generate fixed‑size time windows (e.g., 1m/5m) and compute OHLC or other aggregates.
- Ksql.Linq translates a LINQ DSL into KSQL (CTAS and CREATE STREAM/TABLE) and materializes state via Kafka Streams/Streamiz with a local RocksDB store.
 - A hub layer coordinates 1‑second base rows and LINQ‑driven transformations, then fans out to live timeframe topics.

## Concepts
- Window: the time bucket (e.g., 1m, 5m, 15m, 60m, 1d)
- Continuation: carry the last Close across gaps so windows remain continuous
- Live vs Base: hot layer (`*_live`) for current windows, and base topics for retained history
- rows_last: snapshot table of latest per key derived from 1s rows (see [Tumbling-Schedule-Last](Tumbling-Schedule-Last))

## Hub LINQ Processing
- The hub executes the LINQ‑declared plan in the application layer:
  - Apply `TimeFrame<MarketSchedule>(...)` to anchor business‑day/week boundaries (optional).
  - Declare windows with `Tumbling(...)` (minutes/hours/days/months together) and grace.
  - Aggregate in `GroupBy(...).Select(...)` using `EarliestByOffset/LatestByOffset/Max/Min` for OHLC and standard aggregates.
  - For gap filling, enable continuation with `Tumbling(..., continuation: true)` to carry the last Close across gaps during active sessions.
- The hub emits KSQL (CTAS and CREATE STREAM/TABLE) and coordinates 1‑second base rows → higher timeframe live topics; state is materialized by Streamiz.

## Architecture
```mermaid
flowchart TB
  subgraph App["CSharp App - LINQ DSL Hub"]
    TF[TimeFrame]
    Tumble[Tumbling]
    Agg[GroupBy_Select_OHLC]
    TF --> Tumble
    Tumble --> Agg
  end

  subgraph KSQL["ksqlDB - persistent queries"]
    ctas[CTAS]
  end

  subgraph Kafka["Kafka topics"]
    rows1s[&lt;base&gt;_1s_rows]
    live1m[&lt;base&gt;_1m_live]
    live5m[&lt;base&gt;_5m_live]
    live1h[&lt;base&gt;_1h_live]
    lived1[&lt;base&gt;_1d_live]
  end

  subgraph State["Streamiz RocksDB"]
    timebucket[(TimeBucket)]
  end

  App -->|DDL CTAS| KSQL
  KSQL --> live1m
  KSQL --> live5m
  KSQL --> live1h
  KSQL --> lived1
  %% No CTAS flow to 1s rows
  rows1s -.-> live1m
  rows1s -.-> live5m
  rows1s -.-> live1h
  rows1s -.-> lived1
  Kafka --> State
  State --> timebucket
```

## Sequence
```mermaid
sequenceDiagram
  participant App as Application
  participant Ctx as KsqlContext (Hub)
  participant SR as Schema Registry
  participant KSQL as ksqlDB
  participant Kafka as Kafka

  App->>Ctx: Build model (TimeFrame/Tumbling/GroupBy/Select)
  Ctx->>SR: Register Avro key/value schemas
  Ctx->>KSQL: Emit DDL (CREATE STREAM/TABLE, CTAS)
  KSQL->>Kafka: Create internal/output topics
  App->>Kafka: Consume live topics (ForEachAsync)
  App->>App: Pull rows_last / table reads (ToListAsync)
```

## Update Cadence (1‑Second Base)
- The base hub stream `<base>_1s_rows` updates at 1‑second granularity.
- Higher timeframe live topics (e.g., `<base>_1m_live`) update as 1‑second rows arrive and aggregate into windows.
- Keep `_live` retention short; rely on idempotent re‑hydration from base for recovery.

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
See also: [Expression-Support-Tumbling-vs-General](Expression-Support-Tumbling-vs-General)
