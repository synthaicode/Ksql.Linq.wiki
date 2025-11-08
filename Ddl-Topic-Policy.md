One-line summary: Kafka topics “create-if-missing”; ksqlDB objects use “CREATE” and “CTAS” (no CREATE OR REPLACE).
Purpose: Define creation/update policies for Kafka topics and ksqlDB objects (CTAS/CREATE), with guidance on live tables and safe redeploys.


Purpose
- Clarify creation policies for safe and stable initialization during redeploys/restarts.

Kafka topic creation (create-if-missing)
- Method: Check metadata with AdminClient and create if absent.
- Apply settings: use `KsqlDsl:Topics.<name>.Creation.{ NumPartitions, ReplicationFactor, Configs }`.
- RF adjustment: If `ReplicationFactor` exceeds the number of brokers, round down to 1 and retry.
- .pub/.int: Structure inherits `Creation` from the base name (cannot set `Creation` on derived).
  
- Implementation reference: `Infrastructure/Admin/KafkaAdminService.{EnsureTopicExistsAsync,CreateDbTopicAsync,FindCreation}`.

- ksqlDB object DDL
- Live surfaces (final public surface for timeframes)
  - Policy: Use `CREATE TABLE AS SELECT` (CTAS). Do not use `CREATE OR REPLACE`.
  - For updates that require changes, plan `DROP TABLE` followed by `CTAS`.
- 1-second row streams (e.g., `*_1s_rows`, row streams for derivation)
  - Policy: `CREATE STREAM ...` (first-time creation). On reruns, skip if existing; avoid duplicates by design.
- Simple entities (basic STREAM/TABLE without View/ToQuery)
  - Policy: `CREATE STREAM` / `CREATE TABLE` (initial creation + retry).
  - Retry: Exponential backoff considering ksqlDB warm-up.
- Notes
  - For a full drop-and-recreate, manually `DROP <STREAM|TABLE>` and then reinitialize.
  - Internal topics (repartition/changelog): after existence check, optionally assist-create with `create-if-missing`.

Operational guidance
- Idempotency: Use existence checks + `CREATE` for base objects. For live tables, re-create with planned `DROP` → `CTAS` as needed.
- Start consumers first: use `AutoOffsetReset=Earliest`; start monitoring before producing to avoid misses.
- Configure by base name: Recommend `<base>_<tf>` (e.g., `bar_1m`), which cascades to `<base>_<tf>_live`, etc. Override a specific topic by full name (e.g., `bar_1m_live`).

Example (cascade and override)
```json
"KsqlDsl": {
  "Topics": {
    "bar_1m": {                  // base series settings
      "Creation": { "NumPartitions": 3, "Configs": { "retention.ms": "3600000" } }
    },
    "bar_1m_live": {             // live override
      "Creation": { "NumPartitions": 2 }
    }
  }
}
```

Operational policy (updates)
- Prioritize stability; default to `CREATE` / `CREATE IF NOT EXISTS` for ksqlDB DDL.
- Do not use `CREATE OR REPLACE`. When schema/logic changes are needed, follow a planned `DROP <STREAM|TABLE>` → `CREATE ...` procedure.


## Live CTAS (projection policy and WindowStart)
- Live (*_live) projects only aggregate columns on the value side (CTAS). Non-aggregate (computed) columns are evaluated in the C# hub and, if needed, written into _1s_rows.
- Do not inject WINDOWSTART as a value column. Reconstruct BucketStart (etc.) from the windowed key on reads.
- When narrowing by window boundary in pull queries, use WHERE WINDOWSTART=<millis>; do not project WINDOWSTART in SELECT.
- ksqlDB restrictions/reserved names may reject WINDOWSTART projection; reconstruct from the key per this policy.


