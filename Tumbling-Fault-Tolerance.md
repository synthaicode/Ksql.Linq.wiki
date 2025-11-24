# Tumbling Pipelines — Fault Tolerance

## Goal
Run multiple pods with the same consumer group to keep tumbling pipelines alive when a pod fails, ensuring `_1s_rows` (and derived tables) continue to be produced.

## Pattern: HA via shared GroupId
- `GroupId` is inherited from the source entity/topic settings (POCO model or `KsqlDsl:Topics`). If all pods use the same config, they automatically form one consumer group.
- On failure, Kafka reassigns partitions to surviving pods; only the active consumer for each partition produces to `_1s_rows`.
- Add partitions (and replication) according to your HA/throughput target; no extra per-pod override is needed if configs are identical.

## Operational tips
- Stabilization wait: ensure `_1s_rows` CTAS is RUNNING before creating derived tables (rows_last, rollups). `KsqlDslOptions` wait settings apply (no env fallback in v0.9.7+).
- rows_last: keep retention/cleanup aligned with your SLA; consider `delete` policy, retention tuned to your replay window.
- Monitoring: watch consumer lag per partition to confirm reassignment after failover.
- Testing: kill -9 one pod and verify another pod takes over partitions and continues emitting `_1s_rows`.

## Caveats
- Shared GroupId means only one consumer per partition is active; ensure partitions are sized for throughput.
