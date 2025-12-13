# Hopping overview

Hopping windows (a.k.a. sliding windows) aggregate events into overlapping time windows (e.g. “last 5 minutes”, advanced every 1 minute).

Related pages:
- [Hopping-Definition](Hopping-Definition)
- [Hopping-Runtime](Hopping-Runtime)
- [Hopping-Constraints](Hopping-Constraints)

Sample entry point:
- `examples/Hopping/HoppingSample.cs` (main repository)

## When to use

- You need a rolling view such as `5m` window updated every `1m`.
- You want table-like results keyed by business keys + window bounds.

## DSL shape

Minimal shape:

```csharp
q.From<T>()
 .Hopping(t => t.Timestamp, windowSize: TimeSpan.FromMinutes(5), hopInterval: TimeSpan.FromMinutes(1), grace: null)
 .GroupBy(t => new { t.Key1, t.Key2 })
 .Select(g => new {
   g.Key.Key1,
   WindowStart = g.WindowStart(),
   WindowEnd   = g.WindowEnd(),
   Cnt         = g.Count(),
   Total       = g.Sum(x => x.Value),
 })
```

Notes:
- `Hopping(...)` requires `GroupBy(...)`.
- `WindowStart()` / `WindowEnd()` represent the window bounds for the current row.
- The generated DDL uses `WINDOW HOPPING ( SIZE ... , ADVANCE BY ... )`.

## Result model (recommended)

Implement `IWindowedRecord` if you want the runtime helpers to treat the entity as a windowed table row:

```csharp
public sealed class UserTransactionStat : IWindowedRecord
{
  [KsqlKey(1)] public string UserId { get; set; } = string.Empty;
  public DateTime WindowStart { get; set; }
  public DateTime WindowEnd { get; set; }
  public long TransactionCount { get; set; }
  DateTime IWindowedRecord.WindowStart => WindowStart;
  DateTime IWindowedRecord.WindowEnd => WindowEnd;
}
```

## Pull results (by key + time range)

Use the runtime extension (example):

```csharp
var rows = await ctx.ReadHoppingAsync<UserTransactionStat>(
  key: new { UserId = "user_demo" },
  from: DateTime.UtcNow.AddMinutes(-5),
  to: DateTime.UtcNow.AddMinutes(5),
  limit: 10,
  timeout: TimeSpan.FromSeconds(5));
```

## Join constraints (guarded by UT)

Hopping with joins is validated as a pipeline rule:
- Supported: Stream-to-Table join (lookup) followed by `Hopping` and `GroupBy`.
- Rejected: `Hopping` before join, and Stream-to-Stream join for this pipeline.

See the join ordering pattern in the sample: `examples/Hopping/HoppingSample.cs` (main repository).
