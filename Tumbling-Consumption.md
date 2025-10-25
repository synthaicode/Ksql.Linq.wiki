目的: ライブ購読と確定ベースの読み取り（TimeBucket）の使い分け。

## ライブ購読（_live）
```csharp
await ctx.Set<Bar1m>().ForEachAsync(bar =>
{
  Console.WriteLine($"{bar.Symbol}@{bar.BucketStart:o}: {bar.Close}");
  return Task.CompletedTask;
});
```

推奨設定
- Consumer の `AutoOffsetReset=Latest`（遅延を抑える）

## ベースの読み取り（base）
```csharp
var rows1m = await TimeBucket.ReadAsync<Bar1m>(
  ctx, Period.Minutes(1), new[] { broker, symbol }, CancellationToken.None);
```

推奨設定
- Consumer の `AutoOffsetReset=Earliest`（履歴から集計を復元）
- rows_last（1s rows の最新）を補助に使用する場合あり

関連: [Tumbling-Topics-Config](Tumbling-Topics-Config), [API-Reference](API-Reference)

