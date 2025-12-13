# Hopping runtime usage

This page focuses on consuming hopping results (pull by key + time range) and operational hints.

## Pull results by key and time range

Use `ReadHoppingAsync<T>()` (where `T` implements `IWindowedRecord`) to query a hopping table:

```csharp
var rows = await ctx.ReadHoppingAsync<UserTransactionStat>(
  key: new { UserId = "user_demo" },
  from: DateTime.UtcNow.AddMinutes(-5),
  to: DateTime.UtcNow.AddMinutes(5),
  limit: 10,
  timeout: TimeSpan.FromSeconds(5));
```

## Practical guidance

- Prefer `DateTime.UtcNow` for `from/to` to avoid timezone drift.
- Start with a small `limit` and a short `timeout` while tuning.
- If your result type includes `WindowStart`/`WindowEnd` properties, the runtime can populate them using the windowed key.

