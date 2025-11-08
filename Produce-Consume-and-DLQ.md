This page shows how to produce and consume messages with Ksql.Linq and how to handle errors using a Dead Letter Queue (DLQ).

- Produce: send POCOs to Kafka via `AddAsync` (Avro serialization handled for you)
- Consume: read from topics and process POCOs via `ForEachAsync`
- DLQ: capture failures for later analysis and selective reprocessing

## Produce
```csharp
await ctx.Set<BasicMessage>().AddAsync(new BasicMessage
{
    Id = 1,
    CreatedAt = DateTime.UtcNow,
    Text = "Hello"
});
```

Use `.OnError(...)` and `.WithRetry(...)` on the consuming side to control behavior; production errors surface as exceptions.

## Consume
```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));

await ctx.Set<BasicMessage>()
    .ForEachAsync(m =>
    {
        Console.WriteLine($"{m.Id}: {m.Text}");
        return Task.CompletedTask;
    }, cts.Token);
```

Handlers should be quick and non‑blocking. Use `CancellationToken`/timeouts for graceful shutdown.

## Error handling and DLQ
- Choose behavior: `.OnError(ErrorAction.Skip|Retry|DLQ)`
- Retries: `.WithRetry(count, backoff)` or `.WithRetryWhen(predicate, ...)`
- Read DLQ: `ctx.Dlq.ReadAsync()` / `ctx.Dlq.ForEachAsync(...)`

## DLQ reprocessing (example)
1) Inspect DLQ via `ctx.Dlq.ReadAsync()` (or filter by a header like `cid`)
2) Create a consumer with `GroupId` and `AutoOffsetReset=Earliest` to re‑read from the source
3) Re‑emit fixed records with `AddAsync`, or handle ad‑hoc in a repair job

```csharp
await ctx.Set<ProblemMessage>()
  .WithGroupId("reprocess-group")
  .WithAutoOffsetReset(AutoOffsetReset.Earliest)
  .ForEachAsync((m, headers, meta) =>
  {
      if (headers.GetValueOrDefault("cid") == failedCid)
          return ctx.Set<BasicMessage>().AddAsync(m);
      return Task.CompletedTask;
  });
```

CLI example (kcat):
```bash
kcat -b broker:9092 -t <source-topic> -C -o beginning -e | grep '<failed-cid>'
```

Tip: for one‑time reprocessing, use a throwaway `GroupId` and ensure offsets won’t disturb live consumers (see [Consumption-Rules](Consumption-Rules)).

## Minimal settings
```json
{
  "KsqlDsl": {
    "DlqTopicName": "dead_letter_queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

## Best practices
- Idempotency: design updates so replays are safe (upsert‑style writes)
- Failure segregation: combine retry (transient) with DLQ (terminal) consciously
- Traceability: include a correlation id (e.g., `cid`) in headers to link DLQ and source
- Timeouts: keep handlers bounded; route heavy work out of the loop

## Samples
- Basic produce/consume: `/examples/basic-produce-consume/Program.cs` (README alongside)
- Hello World: `/examples/hello-world/Program.cs`
- Manual commit (`autoCommit: false`): `/examples/manual-commit/Program.cs`
- Error handling + DLQ: `/examples/error-handling-dlq/Program.cs`
- Retry on error: `/examples/retry-onerror/Program.cs`

## Related
- Settings (DLQ/Consumer): [Appsettings](Appsettings)
- Topic options: [Configuration-Reference](Configuration-Reference)
