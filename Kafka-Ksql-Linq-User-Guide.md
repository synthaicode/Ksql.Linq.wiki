This guide walks you from zero to a working setup with POCO/DSL, messaging, viewing, operations (DLQ/monitoring), and appsettings (including Tumbling topic settings).

---

## POCO and DSL (Basics)

### Entities and attributes
- `[KsqlTopic]`, `[KsqlTimestamp]`, `[KsqlTable]`, and where needed: `[KsqlKey]`, `[KsqlDecimal]`
- Define POCOs in your project and keep application logic separate (immutability optional)

```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}

[KsqlTable("hourly-counts")]
public class HourlyCount
{
  [KsqlKey] public int Hour { get; set; }
  public long Count { get; set; }
}

public class MyAppContext : KsqlContext
{
  public EventSet<BasicMessage> BasicMessages { get; set; }
  public EventSet<HourlyCount> HourlyCounts { get; set; }
}
```

### View DSL (`ToQuery`)
Express CTAS queries with a LINQ projection:

```csharp
modelBuilder.Entity<OrderSummary>().ToQuery(q => q
  .From<Order>()
  .Join<Customer>((o, c) => o.CustomerId == c.Id)
  .Where((o, c) => c.IsActive)
  .Select((o, c) => new OrderSummary { OrderId = o.Id, CustomerName = c.Name }));
```

Tumbling + aggregation example:

```csharp
modelBuilder.Entity<HourlyCount>().ToQuery(q => q
  .From<BasicMessage>()
  .Tumbling(m => m.CreatedAt, new Windows { Hours = new[] { 1 } })
  .GroupBy(m => m.CreatedAt.Hour)
  .Select(g => new HourlyCount { Hour = g.Key, Count = g.Count() }));
```

Stream/Stream join with time window:

```csharp
modelBuilder.Entity<OrderWithPayment>().ToQuery(q => q
  .From<Order>()
  .Join<Payment>((o, p) => o.OrderId == p.OrderId)
  .Within(TimeSpan.FromMinutes(5))
  .Select((o, p) => new OrderWithPayment 
  { 
    OrderId = o.OrderId, 
    Amount = o.Amount, 
    Paid = p.Paid 
  }));
```

---

## Messaging (Produce/Consume)

### Minimal produce/consume
```csharp
await ctx.BasicMessages.AddAsync(new BasicMessage
{
  Id = Random.Shared.Next(),
  CreatedAt = DateTime.UtcNow,
  Text = "Basic Flow"
});

await ctx.BasicMessages.ForEachAsync(async m =>
{
  Console.WriteLine($"Consumed: {m.Text}");
  await Task.CompletedTask;
});
```

Header/metadata + manual commit (`autoCommit: false`):

```csharp
var headers = new Dictionary<string, string> { ["source"] = "api" };
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

await ctx.BasicMessages.AddAsync(
  new BasicMessage { Id = 1, CreatedAt = DateTime.UtcNow, Text = "With header" },
  headers,
  cts.Token);

await ctx.BasicMessages.ForEachAsync(
  (m, h, meta) =>
  {
    Console.WriteLine($"{meta.Topic}:{meta.Offset} => {h["source"]}");
    ctx.BasicMessages.Commit(m);
    return Task.CompletedTask;
  },
  timeout: TimeSpan.FromSeconds(10),
  autoCommit: false);
```

---

## Viewing / Queries (`ToQuery`)

Define views using `ToQuery`, and use `From/Join/Where/Select` idioms:

```csharp
modelBuilder.Entity<OrderSummary>().ToQuery(q => q
  .From<Order>()
  .Join<Customer>((o, c) => o.CustomerId == c.Id)
  .Where((o, c) => c.IsActive)
  .Select((o, c) => new OrderSummary { OrderId = o.Id, CustomerName = c.Name }));
```

Tumbling with aggregation:

```csharp
modelBuilder.Entity<HourlyCount>().ToQuery(q => q
  .From<BasicMessage>()
  .Tumbling(m => m.CreatedAt, new Windows { Hours = new[] { 1 } })
  .GroupBy(m => m.CreatedAt.Hour)
  .Select(g => new HourlyCount { Hour = g.Key, Count = g.Count() }));
```

---

## DLQ and error handling
- Use `.OnError(ErrorAction.DLQ)` to route failures to DLQ; verify via `ctx.Dlq.ReadAsync/ForEachAsync`
- Note: DLQ stores raw payloads; for transactional/stateful cases, combine with topic design and retries

```csharp
await ctx.BasicMessages
  .OnError(ErrorAction.DLQ)
  .ForEachAsync(_ => throw new Exception("fail"));

await ctx.Dlq.ForEachAsync(r => { Console.WriteLine(r.RawText); return Task.CompletedTask; });
```

---

## appsettings.json

### Minimal
Set at least `BootstrapServers` / `SchemaRegistry.Url` / `KsqlDbUrl`.

```json
{
  "KsqlDsl": {
    "Common": { "BootstrapServers": "127.0.0.1:39092", "ClientId": "app" },
    "SchemaRegistry": { "Url": "http://localhost:8085" },
    "KsqlDbUrl": "http://127.0.0.1:18088",
    "DlqTopicName": "dead_letter_queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

### Topic policies (Producer/Consumer/Creation)
Use `KsqlDsl:Topics.<name>.*` to customize producers/consumers and topic creation.

```json
{
  "KsqlDsl": {
    "Topics": {
      "basic-produce-consume": {
        "Producer": { "Acks": "All" },
        "Consumer": { "GroupId": "custom-group", "AutoOffsetReset": "Earliest" },
        "Creation": { "NumPartitions": 3, "ReplicationFactor": 1 }
      }
    }
  }
}
```

### Tumbling topic examples
Base topics retain long history; live topics keep short windows.

```json
{
  "KsqlDsl": {
    "Topics": {
      "bar_1m": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": {
            "retention.ms": "3600000",
            "cleanup.policy": "delete"
          }
        }
      },
      "bar_1m_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "300000" }
        }
      }
    }
  }
}
```

- Base (`bar_1m`) retains; Live (`bar_1m_live`) is short‑retention for current windows
- If using 1s rows (`<base>_1s_rows`), it is typically short‑retention (for check/monitoring)
- Local state (RocksDB) is used for tables/time buckets; see [Tumbling](Tumbling.md)

For SASL_SSL and other advanced settings, see [Appsettings](Appsettings.md).

---

## Notes
- DI/Logging, cancellation/timeouts, scaling, and health checks follow standard .NET practices
- For Schema Registry compatibility (FORWARD/STRICT), manage changes via POCO definitions

## Next
- API and capabilities: [KSQL-API](KSQL-API.md)
- Tumbling basics: [Tumbling](Tumbling.md)
- Examples: [Examples](Examples.md)
- Configuration: [Configuration-Reference](Configuration-Reference.md), [Appsettings](Appsettings.md)

