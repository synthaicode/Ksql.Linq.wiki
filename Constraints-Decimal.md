# Decimal Usage Constraints (Ksql.Linq + ksqlDB/Streamiz)

Purpose: Document requirements and caveats when using `decimal` for streaming aggregations (tumbling windows) so pipelines remain stable and reproducible.

- Require explicit precision/scale
  - Annotate every `decimal` field with `[KsqlDecimal(precision, scale)]`.
  - Example: `[KsqlDecimal(18,4)] public decimal Bid { get; set; }` and the same for OHLC fields.
  - Rationale: Schema Registry needs Avro logical type `decimal` with `precision/scale`. Without it, SerDes/schema negotiation fails and stream apps may stop (NOT_RUNNING).

- Schema Registry compatibility
  - If a subject (e.g., `deduprates-value` or bar views) was previously registered as `double`, switching to `decimal` can violate compatibility.
  - Options in test/dev:
    - Use a fresh topic/subject for decimal (e.g., `deduprates_dec`).
    - Temporarily relax compatibility (e.g., NONE) and re-register.
    - Delete conflicting subjects in a disposable environment.
  - Always verify SR is reachable and configured: `KsqlDsl.SchemaRegistry.Url`.

- SerDes expectations
  - Ensure Schema Registry-backed SerDes are active in the context (this repo’s default wiring uses SR when `SchemaRegistry.Url` is set).
  - Mismatch symptoms in logs: streams flip from CREATED → PENDING_SHUTDOWN → NOT_RUNNING with earlier state-store/type errors.

- Window materialization checks
  - Buckets may normalize `BucketStart` to second precision. Match rows by membership (start ≤ BucketStart < start+span) rather than exact tick equality.
  - Keep OHLC comparisons strict (exact decimal literals) to preserve determinism.

- Test reproducibility
  - Fix base time (e.g., `2025-01-01T12:00:00Z`) to stabilize expected bucket counts and values.
  - If duplicates are produced, ensure aggregation is deterministic; counts should match the expected unique window starts.

- Quick checklist
  - [ ] All decimal fields are decorated with `[KsqlDecimal(…)]` (precision/scale decided).
  - [ ] Topics/subjects are compatible with decimal schemas (or new topics used).
  - [ ] Schema Registry URL configured and reachable.
  - [ ] Window row selection uses range matching; OHLC asserted with decimal literals.

