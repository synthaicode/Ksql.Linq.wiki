This page catalogs commonly used APIs. It is not exhaustive, but aims to make core APIs discoverable quickly. For a step‑by‑step flow, see API-Workflow.

- Purpose: list key attributes, builder, fluent DSL, messaging, time buckets, and core interfaces
- Quick start path: see [API-Workflow](API-Workflow)

---

## Attributes
- `[KsqlTopic(name)]`: Bind an entity to a Kafka topic
  - Params: `name` (required topic name)
  - Optional: `PartitionCount` (default 1), `ReplicationFactor` (default 1)
  - Examples: `[KsqlTopic("orders")]`, `[KsqlTopic("orders", PartitionCount=3, ReplicationFactor=2)]`
- `[KsqlTimestamp]`: Mark the event time (maps to KSQL TIMESTAMP)
  - Types: `DateTime` / `DateTimeOffset` (use UTC)
- `[KsqlDecimal(precision, scale)]`: Avro decimal mapping
  - Example: `[KsqlDecimal(18, 4)]`
  - See also: [Constraints-Decimal](Constraints-Decimal)
- `[KsqlKey(order)]`: Mark primary‑key properties (use `order` for composite keys)
- `[KsqlIgnore]`: Exclude a property from schema/message
- `[KsqlTable]`: Treat the entity as a TABLE (default is STREAM)

## Builder API
- `KsqlContextBuilder.Create()`
- `.UseConfiguration(IConfiguration cfg)`
- `.UseSchemaRegistry(string url)`
- `.EnableLogging(ILoggerFactory lf)`
- `.BuildContext<TContext>() -> IKsqlContext`

## Fluent/LINQ API
- `ModelBuilder.Entity<T>(readOnly=false, writeOnly=false)` register entity
- `.ToQuery(Func<IQueryBuilder,IQueryBuilder> build)` declare a view
- Query methods: `From<TSource>()`, `Join<TRight>(expr)`, `Where(expr)`, `Select(selector)`
- Streaming handler: `ctx.Set<T>().Where(...).ForEachAsync(...)`

## Messaging APIs
- `IKsqlContext.Set<T>() -> IEventSet<T>` get an event set
- `IEventSet<T>.AddAsync(T entity, CancellationToken? ct = null)` produce
- `IEventSet<T>.ForEachAsync(Func<T,Task> handler, CancellationToken? ct = null)` consume (push)
- Handler helpers: `.OnError(...)`, `.WithRetry(...)`, `.Commit(...)` (for manual commit)

## TimeBucket
- Read: `TimeBucket.ReadAsync<T>(ctx, Period.Minutes(n), string[] keys, CancellationToken ct)`
- Write: `TimeBucket.WriteAsync<T>(ctx, Period.Minutes(n), T row, CancellationToken ct = default)`
- Notes: common frames are 1s/1m/5m/etc. 1s rows are stored in the base rows topic (e.g., `{topic}_1s_rows`).

Key filter rules (ReadAsync/ToListAsync)
- Order matters: keys must follow the POCO primary‑key order (declaration order or `[KsqlKey(order)]`).
  - Example: if the key is `[BROKER, SYMBOL]`, provide keys as `new[] { "X", "USDJPY" }`.
  - Prefix filters: you may pass a left‑prefix only, e.g., `new[] { "X" }` to select by the first key only.
- Full scan: passing no keys selects all keys (use with care).
- Types: provide strings that map predictably to your key parts (avoid binary/opaque formats).
- Prefix rule: partial filters must be left‑to‑right prefixes; middle or suffix‑only filters are not supported.
- Convenience: `TimeBucket.Get<T>(ctx, period).WithKeys(keys).ToListAsync()` is available to build and execute reads fluently.

## Core interfaces
- `IKsqlContext`: application context for KSQL operations
- `IEventSet<T>`: produce/consume APIs for events
- `IDlqClient`: read access to DLQ
- `ITableCache<T>`: local table cache (when enabled)

## Configuration keys (appsettings.json)
- `KsqlDsl.Common.BootstrapServers`: Kafka bootstrap servers
- `KsqlDsl.SchemaRegistry.Url`: Schema Registry URL
- `KsqlDsl.KsqlDbUrl`: ksqlDB URL
- `KsqlDsl.DlqTopicName`: DLQ topic name
- `KsqlDsl.DeserializationErrorPolicy`: policy for deserialization failures

## DLQ record shape
```csharp
public sealed class DlqRecord
{
  public string SourceTopic { get; init; } = "";
  public string ErrorCode  { get; init; } = "";
  public string RawText    { get; init; } = "";
}
```
- Typical usage: inspect `RawText`, correlate with `ErrorCode`, and track origin using `SourceTopic`.

## KSQL view example
```csharp
modelBuilder.Entity<OrderView>().ToQuery(q => q
  .From<Order>()
  .Where(o => o.Amount > 0)
  .Select(o => new OrderView { Id = o.Id, Amount = o.Amount }));
```
Generates roughly:
```
CREATE STREAM OrderView AS
SELECT Id, Amount
FROM Order
WHERE Amount > 0;
```

---

See also: [API-Workflow](API-Workflow), [Appsettings](Appsettings), [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ), [Tumbling-Overview](Tumbling-Overview)
<<<<<<< HEAD

---

# Usage Examples

## Build Context
```csharp
var configuration = new ConfigurationBuilder()
  .AddJsonFile("appsettings.json")
  .AddEnvironmentVariables()
  .Build();

var ctx = KsqlContextBuilder.Create()
  .UseConfiguration(configuration)
  .UseSchemaRegistry(configuration["KsqlDsl:SchemaRegistry:Url"]!)
  .EnableLogging(LoggerFactory.Create(b => b.AddConsole()))
  .BuildContext<MyAppContext>();
```

## Configuration Binding (DTOs)
```csharp
var opts = configuration.GetSection("KsqlDsl").Get<KsqlDslOptions>();
// Access topic-level settings
var topics = opts.Topics;
var common = opts.Common; // BootstrapServers, ClientId, ...
// KafkaSubscriptionOptions for consumer tuning
var sub = new Ksql.Linq.Configuration.Abstractions.KafkaSubscriptionOptions { GroupId = "my-group" };
```

## Produce / Consume with OnError
```csharp
await ctx.Set<MyEvent>().AddAsync(new MyEvent { Id = 1, Text = "hello" });

await ctx.Set<MyEvent>()
  .OnError(ErrorAction.Retry)
  .ForEachAsync(e => { Console.WriteLine(e.Text); return Task.CompletedTask; });
```

## View / ToQuery (LINQ ⇒ KSQL)
```csharp
modelBuilder.Entity<OrderView>().ToQuery(q => q
  .From<Order>()
  .Where(o => o.Amount > 0)
  .Select(o => new OrderView { Id = o.Id, Amount = o.Amount }));
```

## WindowStart in Projection
```csharp
.GroupBy(r => new { r.Broker, r.Symbol })
.Select(g => new Bar1m {
  Broker = g.Key.Broker, Symbol = g.Key.Symbol,
  BucketStart = g.WindowStart(), Close = g.LatestByOffset(x => x.Bid)
});
```

## TimeBucket Snapshots and Wait
```csharp
// Immediate snapshot
var rows = await Ksql.Linq.TimeBucket.ReadAsync<BarRow>(ctx, Runtime.Period.Minutes(1), new[] { "BRK", "SYM" }, CancellationToken.None);

// Wait for a specific bucket, then list
var ok = await Ksql.Linq.TimeBucket.WaitForBucketAsync<BarRow>(ctx, Runtime.Period.Minutes(1), new[] { "BRK", "SYM" }, bucketStartUtc, tolerance: TimeSpan.FromSeconds(1), timeout: TimeSpan.FromSeconds(30));
if (ok) {
  var list = await Ksql.Linq.Runtime.TimeBucket.Get<BarRow>(ctx, Runtime.Period.Minutes(1)).ToListAsync(CancellationToken.None);
}
```

## KsqlDbResponse (low-level execute)
```csharp
IKsqlDbClient client = new MyKsqlDbClient(...);
var exec  = new Ksql.Linq.Infrastructure.Ksql.KsqlExecutor(client);
var res   = await exec.ExecuteStatementAsync("CREATE STREAM ...;");
if (!res.IsSuccess) Console.WriteLine($"KSQL failed: {res.Message} (code={res.ErrorCode})");
```

## DLQ Read (IDlqClient)
```csharp
await foreach (var rec in ctx.Dlq.ReadAsync())
{ Console.WriteLine(rec.RawText); }
```

## Join (quick example)
```csharp
modelBuilder.Entity<OrderWithCustomer>().ToQuery(q => q
  .From<Order>()
  .Join<Customer>((o, c) => o.CustomerId == c.Id)
  .Select((o, c) => new OrderWithCustomer { OrderId = o.Id, CustomerName = c.Name }));
```

## Quick Checklist
- Build context (KsqlContextBuilder)
- Register model (OnModelCreating: b.Entity<T>())
- Produce (Set<T>().AddAsync)
- Consume (Set<T>().OnError(...).ForEachAsync)
- Define view (ToQuery)
- Read snapshots (TimeBucket.ReadAsync)
- Low-level execute (KsqlDbResponse)

## Minimal MyAppContext
```csharp
public sealed class MyAppContext : KsqlContext
{
  public MyAppContext(IConfiguration cfg, ILoggerFactory lf) : base(cfg, lf) {}
  protected override void OnModelCreating(IModelBuilder b)
    => b.Entity<MyEvent>();
}
```

See also: [Public API (complete list)](Public-API.md)
=======
>>>>>>> 45508548de158400df84cf74fe6cc1326d4acaef
