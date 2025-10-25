目的: 移行データ（1m/5m/1h 等）を TimeBucket.WriteAsync で投入した後、rows_last を安全に整備・更新する手順をまとめます。

## 役割分担（Write と rows_last）
- ベース（`<base>_1m`/`_5m`/`_1h`）の移行は `TimeBucket.WriteAsync<T>` で実施。
- rows_last（`<base>_1s_rows_last`）は 1s rows 由来の「最新値」テーブル。WriteAsync では更新されないため、以下の手段で整合させる。

## rows_last TABLE の存在確保（推奨 API）
移行直後に rows_last TABLE を create-if-missing で整備します。

TimeBucket から呼ぶ（粒度別に実施）
```csharp
await TimeBucket.Set<Bar1m>(ctx, Period.Minutes(1)).EnsureRowsLastAsync();
// 5m/1h など他の粒度があれば同様に
await TimeBucket.Set<Bar5m>(ctx, Period.Minutes(5)).EnsureRowsLastAsync();
await TimeBucket.Set<Bar1h>(ctx, Period.Hours(1)).EnsureRowsLastAsync();
```

KsqlContext から直接呼ぶ場合
```csharp
await ctx.EnsureRowsLastTableAsync<Bar1m>();
```

効果
- `*_1s_rows_last` TABLE を CTAS（create-if-missing）で用意。Continuation/起動時バックフィルのアンカー参照が可能になる。

## rows_last の最新化（3 つの手段）
1) CTAS 再構築（推奨）
```sql
DROP TABLE IF EXISTS <base>_1s_rows_last;
CREATE TABLE <base>_1s_rows_last AS
SELECT LATEST_BY_OFFSET(*)
FROM <base>_1s_rows
GROUP BY <keys>;
```
- 1s rows を Earliest から読み直して最新を再計算。大量移行後の安定策。

2) 1s rows に最小レコードを追加（対象キーだけ即時更新）
```csharp
await ctx.Set<Tick1s>().AddAsync(new Tick1s
{
  Broker = broker,
  Symbol = symbol,
  Bid = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- 少量のキーの補正に向く。Continuation の種に使う場合は TimeFrame（営業時間内）であることを確認。

3) rows_last を直書きする設計の場合のみ
```csharp
await ctx.Set<RowsLast>().AddAsync(new RowsLast
{
  Broker = broker,
  Symbol = symbol,
  Price = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- 注意: 推奨は CTAS 自動生成。直書き設計はスキーマ/compact 設定との整合に配慮。

## Continuation と rows_last の関係（移行時の注意）
- Continuation は「同一スケジュール内で前回 Close を繰り越す」。
- 再起動や移行直後に rows_last を参照する場合、そのタイムスタンプが対象 TimeFrame 内であることを必ず確認（休場/時間外は不可）。

## 推奨フロー（例: 1m のみ移行）
1) 移行データを `TimeBucket.WriteAsync<Bar1m>` で投入
2) `await TimeBucket.Set<Bar1m>(ctx, Period.Minutes(1)).EnsureRowsLastAsync();`
3) 必要なら `CTAS 再構築` または `1s rows へ最小挿入` で rows_last を最新化
4) ライブ購読/バックフィルを開始

関連: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Schedule-Last](Tumbling-Schedule-Last), [Tumbling-Topics-Config](Tumbling-Topics-Config)

