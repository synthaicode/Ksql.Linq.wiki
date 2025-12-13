# Hopping definition

This page describes the DSL, generated KSQL shape, and recommended modeling patterns for hopping windows.

## DSL

```csharp
q.From<T>()
 .Hopping(t => t.Timestamp,
          windowSize: TimeSpan.FromMinutes(5),
          hopInterval: TimeSpan.FromMinutes(1),
          grace: null)
 .GroupBy(t => new { t.Key1 })
 .Select(g => new {
   g.Key.Key1,
   WindowStart = g.WindowStart(),
   WindowEnd   = g.WindowEnd(),
   Cnt         = g.Count(),
   Total       = g.Sum(x => x.Value),
 })
```

## Generated KSQL (high-level)

- `Hopping(...)` translates to a `WINDOW HOPPING ( SIZE ... , ADVANCE BY ... )` clause.
- The statement is built as a windowed aggregate table (CTAS).
- Window bounds are carried by the windowed key; value projection can stay lean.

## Modeling recommendations

### Use a windowed record model

If you want to treat the output as a windowed table entity in the runtime, implement `IWindowedRecord`:

```csharp
public sealed class Stat : IWindowedRecord
{
  [KsqlKey(1)] public string Key1 { get; set; } = string.Empty;
  public DateTime WindowStart { get; set; }
  public DateTime WindowEnd { get; set; }
  public long Cnt { get; set; }
  DateTime IWindowedRecord.WindowStart => WindowStart;
  DateTime IWindowedRecord.WindowEnd => WindowEnd;
}
```

### Keep window start/end out of the value schema (by default)

The builder intentionally avoids emitting `WINDOWSTART AS ...` into the value projection to keep payloads small.
Use runtime helpers to query by key and time range instead of relying on window bounds in the value.

## Validation guards

There is a unit-test guard that fixes the intended DDL shape (including “WindowStart is not projected as value”):
- `tests/Query/Builders/HoppingSampleDdlTests.cs` (main repository)

