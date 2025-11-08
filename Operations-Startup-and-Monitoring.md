Purpose: From an operations perspective, this summarizes the startup sequence and key points for event monitoring, plus how to verify only DDL without connecting to Schema Registry (optional settings/steps).

## Startup Sequence (Overview)
- Phase 0: Establish model (register `Set<T>()`, inject dynamic types)
- Phase 1: Schema registration (Schema Registry)
  - Register Avro key/value schemas for all entities
  - Log details on exceptions (including validations such as decimal)
- Phase 2: DDL for simple entities (KSQL)
  - Create Kafka topics (apply NumPartitions/ReplicationFactor) → warm up ksqlDB → `CREATE STREAM/TABLE`
- Phase 3: DDL for query-defined entities (KSQL)
  - Generate/issue `CREATE TABLE AS SELECT` or `CREATE STREAM` + `INSERT INTO`
  - Wait for persistent queries to be RUNNING and verify topic configurations
- Auxiliary: CTAS for rows_last (create-if-missing)
  - After detecting/creating `<base>_1s_rows`, automatically provision `<base>_1s_rows_last` if missing
- Monitoring/warm-up
 - Register cache target TABLEs, check Kafka/ksqlDB reachability, and start Startup Fill as needed

Related: `KsqlContext.Orchestrator.Schema` / `Runtime.Schema.SchemaRegistrar`

## Event Monitoring (Observation)
- 1-second rows (`*_1s_rows`): source observation stream per second.
- rows_last (`*_1s_rows_last`): TABLE for pull of the most recent record (latest/existence check, anchor for backfill).
- Live (`*_live` TABLE): final rows after continuation fill. Main subscription target for applications.
- Operational basics
  - Initial checks: `SHOW STREAMS;` / `SHOW TABLES;` / `DESCRIBE ...` / `SELECT ... EMIT CHANGES LIMIT 1;`
  - Confirm the latest/existence with a rows_last pull, then switch to live subscription.

Details: [Observation-Events](Observation-Events)

## Lag Monitoring and Resource Tuning
- Purpose: quantify ingestion lag and use it to guide allocation of CPU/memory (or replicas/pod count/threads).
- Recommended monitoring points:
  - Difference between `RecordTimestampUtc` in Hub row-monitor events (RowMonitorEvent) and the current time
  - Kafka consumer group lag (external command: `kafka-consumer-groups.sh --describe`)

Example (pseudo code: collect per-key lag via RowMonitor)
```csharp
// Note: In current OSS, RowMonitor subscription is an internal interface. Public interface is under consideration.
using var sub = ctx.SubscribeRowsMonitor("<base>_1s_rows", async evt =>
{
    var lag = DateTimeOffset.UtcNow - evt.RecordTimestampUtc;
    metrics.Record(evt.KeyParts, lag);
    if (lag > TimeSpan.FromSeconds(5))
        logger.LogWarning("Lag high: {Lag}s key={Key}", lag.TotalSeconds, evt.KeyParts);
});
```

Scale decision guidelines
- Sustained average lag exceeding N seconds → increase CPU limits/requests or pod replicas
- Persistent high memory usage → increase pod memory allocation; also review RocksDB state.dir IO/capacity

Use external measurements as well
- Check group lag with `kafka-consumer-groups.sh --describe --group <g>`
- Use ksqlDB `SHOW QUERIES;` and logs to confirm persistent queries are RUNNING and restarts

## Monitoring Streamiz/Kafka
- Streamiz (Kafka Streams.NET)
  - Reflect thread/task state, rebalances, and unhandled exceptions in logs/metrics
  - Define recovery strategy (retry/process restart) in the operations runbook
- Kafka
  - Consumer group lag, partition skew, broker reachability/error rate
  - Whether topic partition/replication settings match expectations (harmonize via startup Ensure)

## Boot-time Event Interface (RowMonitorCoordinator)
- Purpose: Start/stop monitoring of derived entities (including Hub/rows_last synchronization) in bulk at startup.
- Mechanism: `IRowMonitorCoordinator.StartForResults(results, ct)` / `StopAsync()`
  - References: `src/Runtime/Monitor/IRowMonitorCoordinator.cs`, `RowMonitorCoordinator.cs`
- Replacement: Inject a custom coordinator via `KsqlContextBuilder.WithRowMonitorCoordinator(...)`
- Related diffs: `diff_ksqlcontext_refactor_20251020.md`, `diff_ksqlcontext_refactor_20251021.md`

## Runtime Events (Unified)
- Purpose: Observe events related to startup, stabilization, and monitoring (Streamiz, Hub/rows_last, DDL/CTAS, Schema Registry, TimeBucket reads, DLQ, etc.) in a unified format.
- Minimal setup
```csharp
using Ksql.Linq.Events;
RuntimeEventBus.SetSink(new ConsoleSink());
public sealed class ConsoleSink : IRuntimeEventSink
{
  public Task PublishAsync(RuntimeEvent e, CancellationToken ct = default)
    => Console.Out.WriteLineAsync($"[{e.TimestampUtc:O}] {e.Name}:{e.Phase} entity={e.Entity} topic={e.Topic} app={e.AppId} state={e.State} ok={e.Success} msg={e.Message}");
}
```
- Representative events
  - `streamiz.state {running|error|not_running}` / `streamiz.wait {timeout}`
  - `hub.consumer.leader {elected|lost}`
  - `rows_last.ready {exists|done|fail}` (CTAS/existence of `*_1s_rows_last`)
  - `ddl.simple.{retry|fail}` (retry/failure of simple CREATE)
  - `query.run {start|done|timeout}` (execution of CTAS)
  - `schema.register {done|fail}` (SR registration)
  - `timebucket.read {fallback|timeout}` (pull due to cache miss, etc.)
  - `dlq.enqueue {handler_error|enumerator_error}`
- Patterns
  - Wait for rows_last to be ready → switch to live subscription
  - Confirm Streamiz RUNNING → start StateStore access
- Field summary: `Name`, `Phase`, `Entity/Topic/Timeframe/Role`, `SqlPreview/QueryId`, `AppId/State`, `Success/Message/Exception`, `TimestampUtc`

## Monitoring Timing (aligned with startup sequence)
- Phase 0 (model establishment)
  - No monitoring target (optionally just initial app logs)
- Phase 1 (schema registration)
  - `schema.register {done|fail}` (success/failure of key/value schema registration)
- Phase 2 (simple-entity DDL)
  - `ddl.simple.{retry|fail}` (retry/failure of CREATE STREAM/TABLE)
- Phase 3 (query-defined entity DDL)
  - `query.run {start|done|timeout}` (start/complete/wait-timeout of CTAS)
  - Expect to reach `streamiz.state {running}` soon after (if not, observe `streamiz.wait {timeout}` / `streamiz.state {not_running|error}`)
- Alongside (provisioning rows_last)
  - `rows_last.ready {exists|done|fail}` (existence/creation/failure of `*_1s_rows_last`)
- RowMonitor startup and assignments (Hub/row streams)
  - `hub.consumer.leader {elected|lost}` (leader election/loss for row monitoring)
  - `consumer.assignment {assigned|revoked}` (partition assignment changes)
- After going live (reads/backfill)
  - `timebucket.read {fallback|timeout}` (fallback to pull on cache miss / wait timeout)
  - Error handling: `dlq.enqueue {handler_error|enumerator_error}`

Example: typical startup sequence (simplified)
- schema.register → ddl.simple → query.run(start) → query.run(done) → streamiz.state(running)
- After confirming rows_last.ready(exists|done), switch to live subscription and backfill

## Verify Only DDL (without Schema Registry)
Purpose: Options for validating only DDL (KSQL) without performing schema registration.

- Approach A (validate with ksqlDB only)
  - Do not connect to SR; run `SHOW/DESCRIBE` and, if needed, `CREATE ...` interactively against ksqlDB.
  - Representative commands:
    - `SHOW STREAMS;` / `SHOW TABLES;`
    - `DESCRIBE <BASE>_1S_ROWS;` / `DESCRIBE <BASE>_<TF>_LIVE;`
    - `CREATE TABLE <BASE>_1S_ROWS_LAST AS SELECT ... FROM <BASE>_1S_ROWS GROUP BY ...;`

- Approach B (skip SR registration in the app and generate DDL only)
  - Derive the Context and skip SR registration (also suppress automatic DDL execution).
    ```csharp
    public class AppContext : KsqlContext
    {
        protected override bool SkipSchemaRegistration => true; // Skip SR registration and linked DDL
        public AppContext(IConfiguration cfg, ILoggerFactory? lf = null) : base(cfg, lf) { }
    }
    ```
  - Example options (SR client instance is still required, even if dummy; do not register)
    ```csharp
    var options = new KsqlContextOptions()
        .UseSchemaRegistry(new SchemaRegistryConfig { Url = "http://unused" })
        .ConfigureValidation(autoRegister: false, failOnErrors: false);
    ```
  - Preview DDL strings (generate only)
    ```csharp
    // Generate CREATE STREAM/TABLE for a simple entity
    var gen = new Ksql.Linq.Query.Pipeline.DDLQueryGenerator();
    var model = ctx.ModelRegistry.Get(typeof(BasicMessage)); // example
    var provider = new EntityModelDdlAdapter(model);
    var ddl = model.StreamTableType == StreamTableType.Table
        ? gen.GenerateCreateTable(provider)
        : gen.GenerateCreateStream(provider);
    Console.WriteLine(ddl);

    // Generate DDL for query-defined entity (CTAS/INSERT)
    var ddl2 = KsqlCreateStatementBuilder.Build(
        model.GetTopicName(), model.QueryModel!, model.KeySchemaFullName, model.ValueSchemaFullName,
        t => ctx.ResolveTopicName(t));
    Console.WriteLine(ddl2);
    ```
  - Notes
    - In this setup, SR registration/validation is not performed, and DDL execution is manual (review generated strings, then issue as needed).
    - Due to Context validation logic, an SR client instance itself is required (dummy URL is fine).

## Related
- First operational steps for the app: [Observation-Events](Observation-Events)
- Observation/monitoring: [Observation-Events](Observation-Events)
- Configuration: [Appsettings](Appsettings), [Configuration-Reference](Configuration-Reference)


## Initial warm-up (wait and order)
- On first run, CTAS/internal topic creation may take time. Use a generous timeout for WaitForEntityReady (e.g., 60s).
- Confirm ows_last readiness (exists/READY) before switching to live subscription. With compose, start via physicalTests/up.ps1 and wait some seconds.

