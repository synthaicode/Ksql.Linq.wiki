Purpose: Summarize how to monitor lag and tune behavior. Details of observation streams live on a separate page (Observation-Events). This page focuses on lag monitoring (e.g., RowMonitor) and practical tuning.

## What to monitor
- Consumer group lag (topic/partition delay)
- Per-key lag (row-level; difference between now and `RecordTimestampUtc`)
- Node resources (CPU/memory/disk IO) and local state size (state.dir/RocksDB)

## Per-key lag with RowMonitor
```csharp
// Note: In OSS, RowMonitor is an interface. Provide your own or wire via DI.
using var sub = ctx.SubscribeRowsMonitor("<base>_1s_rows", async evt =>
{
    var lag = DateTimeOffset.UtcNow - evt.RecordTimestampUtc;
    metrics.Record(evt.KeyParts, lag);
    if (lag > TimeSpan.FromSeconds(5))
        logger.LogWarning("Lag high: {Lag}s key={Key}", lag.TotalSeconds, evt.KeyParts);
});
```

## Kafka/ksqlDB checks
- Kafka group lag
  - `kafka-consumer-groups.sh --describe --group <group>`
- ksqlDB query state
  - `SHOW QUERIES;` to confirm RUNNING/REBALANCING
  - If needed, `TERMINATE`/recreate, and review query parallelism/partitioning

## Tuning guide (practical)
- Sustained high lag (seconds/minutes):
  - Check Kafka throughput first (partitions, broker load, ACKs)
  - Increase app parallelism (instances/threads) and Pod/VM CPU/memory
  - Verify RocksDB IO is not saturated; adjust disk bandwidth/storage tier
- Intermittent spikes:
  - Add buffering for bursts; revisit CTAS/aggregation window size/grace period
  - For Pull/readers like `rows_last`, tune frequency and payload (limits/filters)

## Ops tips
- Use observation events to hook RUNNING/WAIT and trigger notifications or autoscaling on lag increase
- Export RowMonitor metrics to your telemetry (e.g., Prometheus) and dashboard
- Maintenance: control local state growth with [Streamiz-Clear](Streamiz-Clear)

## Background
- Streamiz (Kafka Streams.NET)
  - Processes with worker threads/tasks; scales horizontally
  - Local state lives in RocksDB; rebuild/warm-up is expected
- Kafka
  - Consumer group lag, partitions, broker/network health often bound throughput
  - Topic settings (retention, compaction, partitions) must fit workload

## Related
- Observation streams/events: [Observation-Events](Observation-Events)
- Startup ops: [Operations-Startup](Operations-Startup)
- Local state maintenance: [Streamiz-Clear](Streamiz-Clear)