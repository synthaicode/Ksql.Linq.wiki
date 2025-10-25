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

## コンシューマグループとリーダー（運用）
- 各パーティションに1コンシューマが割り当て。グループ内でリーダーが再均衡（rebalance）を調整。
- 安定した `GroupId` を用意し、横展開はパーティション数と同数以下に制御。
- ハンドラは短時間で返す（重処理は別キューへ）。再均衡時の二重処理に備え冪等実装を徹底。

## コミット戦略（autoCommit vs 手動）
自動コミットは実装が簡単。処理の確実性を上げたい場合は手動コミットを選ぶ。

自動コミット（既定）
```csharp
await ctx.Set<Bar1m>().ForEachAsync(bar =>
{
  Process(bar); // 軽量・例外を外へ投げない
  return Task.CompletedTask;
});
```

手動コミット（トランザクション境界を明確化）
```csharp
await ctx.Set<Bar1m>().ForEachAsync((bar, headers, meta) =>
{
  ProcessWithRetry(bar);
  ctx.Set<Bar1m>().Commit(bar); // 同一 Set<T> でコミット
  return Task.CompletedTask;
}, autoCommit: false);
```

冪等化のヒント
- メッセージキー（複合キー推奨）で一意にし、処理済みキーを短期キャッシュに保持。
- もしくはヘッダにコリレーションIDを付与し、重複検出を行う。

## 1s ハブ処理（hub パターン）
目的: `<base>_1s_rows` を取り込み、最新値やライブ系列へ反映する常駐ワーカー。

概念コード（集約と軽量な投影のみ）
```csharp
await ctx.Set<Tick1s>().ForEachAsync(async (tick, headers, meta) =>
{
  // 最新値キャッシュを更新（rows_last 相当の用途）
  await cache.SetAsync((tick.Broker, tick.Symbol), tick, ttl: TimeSpan.FromMinutes(10));

  // 必要に応じてダウンストリームへ転送（ライブ監視用の別トピックなど）
  await ctx.Set<NowPriceLive>().AddAsync(new NowPriceLive
  {
    Broker = tick.Broker,
    Symbol = tick.Symbol,
    Price = tick.Bid,
    At = tick.TimestampUtc
  });
});
```

推奨
- 1s 系列は保持短め（5〜30分）。長期参照は 1m/5m/1h のベースで行う。
- ハブは冪等（同じキーは上書き）にし、停止/再起動でも整合性が保たれるようにする。
