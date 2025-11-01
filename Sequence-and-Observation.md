**Sequence and Observation Events**

- This page summarizes typical runtime sequences of the OSS and key points for propagation verification and lag monitoring.

**Execution Sequence (Overview)**
- App start → build `KsqlContext` (load settings, initialize logger)
- `OnModelCreating` → register `Entity<T>()` (build metadata from POCO/attributes)
- Register schemas (Schema Registry)
 - Generate/send DDL (ksqlDB): `CREATE` / `CREATE IF NOT EXISTS` / CSAS/CTAS
 - Operations policy: For stability, generally avoid replacement operations (`OR REPLACE`). If an object exists, keep it; when changes are required, plan a `DROP` → `CREATE` migration.
- Stabilize internal topics (assign/start repartition/changelog)
- Send `AddAsync` → deliver → receive `ForEachAsync`
- Use observation events (e.g., rows_last) to confirm output completeness and consistency

```mermaid
sequenceDiagram
  participant App as Application
  participant Ctx as KsqlContext
  participant SR as Schema Registry
  participant KSQL as ksqlDB
  participant Kafka as Kafka

  App->>Ctx: Build / OnModelCreating / Entity<T>()
  Ctx->>SR: Register schemas (Avro)
  Ctx->>KSQL: Send DDL (CREATE / CREATE IF NOT EXISTS / CSAS/CTAS)
  KSQL->>Kafka: Create internal topics
  App->>Kafka: AddAsync (produce)
  App->>Kafka: ForEachAsync (consume)
  App->>App: Observe rows_last / live topics
```

Note (handling of continuation=true)
- When continuation fill is enabled, intervals with no input still produce “empty bars,” which are included in counts. For verification, fix WindowStart/End and reconcile the latest row of rows_last (or `_live`) with the expected count.

**Observation Events (e.g., rows_last)**
- Purpose: Lightweight events to externally confirm completion of propagation (ksqlDB → Kafka → runtime ingestion).
- Convention: Split into stages such as 1-second rows `<base>_1s_rows`, live `<base>_1m_live`, and finalized `<base>_1m`.
- rows_last: Pull to confirm “output up to the latest point” (you can see the latest/current bucket).
- Caution: With `continuation: true`, empty bars are also counted; standardize your verification method to avoid mismatches with expectations.

**Ready Criteria (Checklist)**
- ksqlDB persistent queries are RUNNING (DDL is applied)
- Internal topics are assigned/created (both repartition and changelog)
- A small amount of produce→consume works in the runtime
- Minimal expected output is visible via rows_last (or live topics)

**Lag Observation Should Be Kafka-Based**
- Recommendation: Measure via Kafka consumer group metrics (avoid relying solely on in-app counters).
- Representative methods
  - `kafka-consumer-groups.sh --bootstrap-server ... --group <gid> --describe`
    - Check CURRENT-OFFSET / LOG-END-OFFSET / LAG for each partition
  - Use Kafka/Confluent monitoring (JMX/Exporter/Cloud Metrics) to visualize group/partition lag
  - Include internal topics (repartition/changelog) to understand recovery lag
- Operational points
  - Use distinct group IDs per environment. Manage temporary lag spikes due to rebalance during pod rollouts with acceptable thresholds.
  - Define thresholds (max lag / delay time) and alerts. Correlate with DLQ forwarding rate and processing latency.
  - When separating live/base, prioritize monitoring lag on `_live`, and periodically check backpressure on finalized (base) topics.

**Sample References (Local Paths)**
- Hello World (minimal start/wait/receive): `/examples/hello-world\Program.cs`
- Basic Produce/Consume: `/examples/basic-produce-consume\Program.cs`
- 1-minute live subscription: `/examples/bar-1m-live-consumer\Program.cs`
- whenempty + schedule (continuation fill/framework): `/examples/whenempty-schedule\Program.cs`

**Supplement: How continuation=true Appears**
- Even when the input is empty, an “imputed bar filled with the previous close” is output (empty-bar completion).
- For verification, fix the time boundaries (WindowStart/WindowEnd) and the expected count, then compare with the latest row in rows_last (or `_live`).
- When using a schedule (MarketSchedule), counts vary due to business-day boundaries, holidays, and shortened sessions. Evaluate together with the schedule definition (see Tumbling.md for details).

Related diagram: Tumbling architecture (end-to-end pipeline) → `Tumbling.md`
**Lag Measurement Command Examples**
- Check consumer group lag (use this as the monitoring baseline in production)
  ```bash
  kafka-consumer-groups.sh \
    --bootstrap-server <broker1:9092,broker2:9092> \
    --group <your-group-id> \
    --describe
  # → Check PARTITION / CURRENT-OFFSET / LOG-END-OFFSET / LAG
  ```
- Include internal topics as well (understand recovery lag for repartition/changelog)
  - Example: internal `*_repartition` / `*_changelog` of `<BASE>_<TF>_LIVE`
- In managed environments, use cloud/exporter metrics (group lag, records-lag-max, etc.).

**References**
- Detailed explanation of observation events: [Observation-Events](Observation-Events)
- Overview of time bars/Tumbling: [Tumbling](Tumbling)


