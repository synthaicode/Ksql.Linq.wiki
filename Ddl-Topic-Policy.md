One-line summary: Kafka topics “create-if-missing”; ksqlDB objects use “CREATE or CREATE OR REPLACE” depending on purpose.

Purpose
- Clarify creation policies for safe and stable initialization during redeploys/restarts.

Kafka topic creation (create-if-missing)
- Method: Check metadata with AdminClient and create if absent.
- Apply settings: use `KsqlDsl:Topics.<name>.Creation.{ NumPartitions, ReplicationFactor, Configs }`.
- RF adjustment: If `ReplicationFactor` exceeds the number of brokers, round down to 1 and retry.
- .pub/.int: Structure inherits `Creation` from the base name (cannot set `Creation` on derived).
  
- Implementation reference: `Infrastructure/Admin/KafkaAdminService.{EnsureTopicExistsAsync,CreateDbTopicAsync,FindCreation}`.

ksqlDB object DDL
- Live surfaces (final public surface for timeframes)
  - Policy: `CREATE OR REPLACE TABLE ... EMIT CHANGES` (replace safely when existing).
  - Basis: In the Live role of `DerivedTumblingPipeline`, rewrite to `CREATE OR REPLACE`.
- 1-second row streams (e.g., `*_1s_rows`, row streams for derivation)
  - Policy: `CREATE STREAM ...` (first-time creation). On reruns, skip if existing; avoid duplicates by design.
- Simple entities (basic STREAM/TABLE without View/ToQuery)
  - Policy: `CREATE STREAM` / `CREATE TABLE` (initial creation + retry).
  - Retry: Exponential backoff considering ksqlDB warm-up.
- Notes
  - For a full drop-and-recreate, manually `DROP <STREAM|TABLE>` and then reinitialize.
  - Internal topics (repartition/changelog): after existence check, optionally assist-create with `create-if-missing`.

Operational guidance
- Idempotency: Live uses `CREATE OR REPLACE` for robust reinitialization. Others are effectively idempotent via “existence check → create”.
- Start consumers first: use `AutoOffsetReset=Earliest`; start monitoring before producing to avoid misses.
- Configure by base name: Recommend `<base>_<tf>` (e.g., `bar_1m`), which cascades to `<base>_<tf>_live`, etc. Override a specific topic by full name (e.g., `bar_1m_live`).

Example (cascade and override)
```json
"KsqlDsl": {
  "Topics": {
    "bar_1m": {                  // ベース（系列に波及）
      "Creation": { "NumPartitions": 3, "Configs": { "retention.ms": "3600000" } }
    },
    "bar_1m_live": {             // ライブだけ個別上書き
      "Creation": { "NumPartitions": 2 }
    }
  }
}
```

Operational policy (updates)
- Prioritize stability; default to `CREATE` / `CREATE IF NOT EXISTS` for ksqlDB DDL.
- Do not use `CREATE OR REPLACE`. When schema/logic changes are needed, follow a planned `DROP <STREAM|TABLE>` → `CREATE ...` procedure.
