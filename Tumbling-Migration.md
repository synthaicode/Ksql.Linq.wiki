目的: 移行データ（1m/5m/1h 等）を TimeBucket.WriteAsync で投入した後、rows_last を安全に整備・更新する手順をまとめます。

## 役割分担（Write と rows_last）
- ベース（`<base>_1m`/`_5m`/`_1h`）の移行は `TimeBucket.WriteAsync<T>` で実施。
- rows_last（`<base>_1s_rows_last`）は 1s rows 由来の「最新値」テーブル。WriteAsync では更新されないため、以下の手段で整合させる。

## rows_last TABLE の存在確保（推奨 API）
移行直後に rows_last TABLE を create-if-missing で整備します。

TimeBucket から呼ぶ（粒度別に実施）
先に、足の履歴データは TimeBucket IF で投入します（例: 1分足）。
```csharp
await TimeBucket.WriteAsync<Bar1m>(ctx, Period.Minutes(1), new Bar1m {
  Broker = broker,
  Symbol = symbol,
  Open = o,
  High = h,
  Low = l,
  Close = c,
  Volume = v,
  TimestampUtc = ts
});
```

次に、rows_last（<base>_1s_rows_last）を create-if-missing で確保します。
```csharp
await ctx.EnsureRowsLastTableAsync<Bar>();
// Note: Pass the base entity (e.g., Bar), not timeframe types.
// 5m/1h など他の粒度があれば同様に
```

### 注意（ベース型の指定と自動 CTAS）
- EnsureRowsLastTableAsync<T> の T には基本形（ベース）クラスを指定してください（例: Bar）。Bar1m/Bar5m/Bar1h などの時間足型は指定しません。
- rows_last は `<base>_1s_rows_last` が対象です。時間足に依存しません（1 回の確保で全足に効きます）。
- `KsqlContext.SchemaRegistration` は `<base>_1s_rows` 検出/作成後に `*_1s_rows_last` の CTAS を create-if-missing で自動整備します。明示呼び出しは移行時や個別制御のために利用します。

### 移行チェックリスト
- [ ] 履歴（1m/5m/1h など）を TimeBucket.WriteAsync で投入した
- [ ] `EnsureRowsLastTableAsync<Base>` を実行し rows_last の存在を確認した
- [ ] 必要なら CTAS または 1s rows 初回投入で rows_last を最新化した
- [ ] Continuation（連続化）を有効にしてライブ購読/バックフィルを開始した

## Appsettings の適用順（オーバーライド順）
- コードでの明示設定（Builder/Fluent API）
- 環境変数（`KsqlDsl__...` など）/ コマンドライン
- `appsettings.{Environment}.json`
- `appsettings.json`
- 既定値（[DefaultValue] 属性。未設定時のみ適用）

メモ
- .NET の IConfiguration は「追加順にマージ、後勝ち」です。構成ビルダーでの追加順に注意してください。

KsqlContext から直接呼ぶ場合
```csharp
await ctx.EnsureRowsLastTableAsync<Bar>();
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
2) `await ctx.EnsureRowsLastTableAsync<Bar>();`
3) 必要なら `CTAS 再構築` または `1s rows へ最小挿入` で rows_last を最新化
4) ライブ購読/バックフィルを開始

関連: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Schedule-Last](Tumbling-Schedule-Last), [Tumbling-Topics-Config](Tumbling-Topics-Config)
