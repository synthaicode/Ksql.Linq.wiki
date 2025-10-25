目的: MarketSchedule（取引スケジュール）と rows_last（最新1秒行）の役割と注意点をまとめます。

## MarketSchedule と TimeFrame
- 役割: 営業時間内のみ集計したい場合に、イベントとスケジュールを結合して時間帯を制約する。
- 定義例: `TimeFrame<MarketSchedule>(join 条件, dayKey: s => s.MarketDate)`
  - join 条件の例: `r.Broker == s.Broker && r.Symbol == s.Symbol && s.OpenTimeUtc <= r.TimestampUtc && r.TimestampUtc < s.CloseTimeUtc`
  - dayKey: 集計日（市場日）をキー化。UTC 日と異なる場合はここで正規化する。
- 境界の考え方:
  - `OpenTimeUtc/CloseTimeUtc` の半開区間で扱い、Close ちょうどは翌スロットへ。
  - `1d` は通常 UTC 起点。市場日に合わせたい場合は TimeFrame で日境界を与えた上で、`1d` は「上位集計」として扱う。
- Continuation との関係:
  - `continuation: true` の場合、スケジュール内の欠損は前回 Close を carry-forward（繰り越し）。休場や時間外には carry-forward しない。

## MarketSchedule のデータ設定（例）
POCO（C#）の例
```csharp
[KsqlTable("market_schedule")]
public class MarketSchedule
{
  [KsqlKey(0)] public string Broker { get; set; } = string.Empty;
  [KsqlKey(1)] public string Symbol { get; set; } = string.Empty;
  public DateOnly MarketDate { get; set; }          // 市場日（ローカル定義）
  public DateTime OpenTimeUtc  { get; set; }        // UTC
  public DateTime CloseTimeUtc { get; set; }        // UTC
  public DateTime? BreakStartUtc { get; set; }      // 省略可（昼休み等）
  public DateTime? BreakEndUtc   { get; set; }      // 省略可
}
```

KSQL（概念）
```sql
CREATE TABLE market_schedule (
  Broker STRING KEY,
  Symbol STRING KEY,
  MarketDate DATE,
  OpenTimeUtc TIMESTAMP,
  CloseTimeUtc TIMESTAMP,
  BreakStartUtc TIMESTAMP,
  BreakEndUtc TIMESTAMP
);
```

設定の要点
- Open/Close/Break は UTC で保持。MarketDate は市場カレンダーに合わせる。
- TimeFrame では `dayKey: s => s.MarketDate` を指定し、09:00-15:00 など時間帯外の Tick は除外する。
- 休場日は行を持たない（または Open=Close の同値）ことで丸ごと除外。

## rows_last（最新1秒行）
- 目的: 1秒粒度の生行から「最新のみ」を参照したい用途向けの補助テーブル。
- 典型 DDL（概念）:
  - `CREATE TABLE <base>_1s_rows_last AS SELECT LATEST_BY_OFFSET(*) FROM <base>_1s_rows GROUP BY keys;`
- 利用場面:
  - 「いまの値」を確認（UI/監視）、またはベース再計算の初期値として参照。
- 注意:
  - compact（cleanup.policy）を使うと最新のみ保持に向くが、用途に応じて delete との組合せを検討。
  - 1秒 rows 自体の保持は短く（5〜30分）し、長期はベース系列で保持。

### Continuation との関係
- Continuation は「同一スケジュール内で前回 Close を繰り越す」仕組み。rows_last はその日の最新値キャッシュとして参照し得るが、休場や時間外をまたいで繰り越してはいけない。
- 再起動後に継続する際、直前の Close を rows_last で補助的に復元する場合は、rows_last のタイムスタンプが「当該 TimeFrame（営業時間帯）内」であることを必ず確認する。
- スケジュール外の rows_last は Continuation の種には使わない（開始時はその枠の最初の tick が入るまで Open/Close を確定しない）。

### TimeBucket.WriteAsync との関係
- `TimeBucket.WriteAsync<T>` は確定済みのベース行（例: `<base>_1m`, `<base>_1h`）を「書き足す」ための API。rows_last は 1s rows から生成されるため、WriteAsync でベースを更新しても rows_last は自動では変わらない。
- rows_last を一貫させたい場合は、1s rows を正しく供給する（または rows_last を再構築する）のが原則。WriteAsync でのベース更新はベース参照側の整合性のみを担保する。

### 移行データ作成時の rows_last 更新方法
選択肢は環境に合わせて次のいずれか。

1) CTAS で rows_last を再構築（推奨）
```sql
-- 1s rows が揃っていることを前提に Earliest から再計算
DROP TABLE IF EXISTS <base>_1s_rows_last;
CREATE TABLE <base>_1s_rows_last AS
SELECT LATEST_BY_OFFSET(*)
FROM <base>_1s_rows
GROUP BY <keys>;
```
- 特徴: 1s rows の再読込で最新が再計算される。アプリ側の介入が少なく安全。

2) 1s rows に合成レコードを投入（最小限の更新）
```csharp
// 直近の last を 1s rows に 1 レコードだけ追加して rows_last を更新
await ctx.Set<Tick1s>().AddAsync(new Tick1s
{
  Broker = broker,
  Symbol = symbol,
  Bid = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- 特徴: 該当キーの rows_last が即時更新される。大量移行には不向き（必要キーのみ）。
- 注意: Continuation の種として使うなら、スケジュール内かつ妥当な時刻であることを確認。

3) rows_last をアプリ側テーブルとして直接維持している場合（設計次第）
```csharp
// 直接 TABLE に書く設計の場合のみ（CTAS で生成している場合は不可）
await ctx.Set<RowsLast>().AddAsync(new RowsLast
{
  Broker = broker,
  Symbol = symbol,
  Price = lastPrice,
  TimestampUtc = DateTime.UtcNow
});
```
- 注意: 推奨は CTAS による自動生成。直書きはスキーマ整合や compact 設定との整合が必要。

補足: ベース（1m/5m/1h）の移行は `TimeBucket.WriteAsync` で行い、rows_last は「1s 系列の再供給 or 再構築」で整合させる、という役割分担にすると混乱が少ない。

### 移行後の rows_last 更新 API（確保）
- API で rows_last TABLE の存在を確保できます（CTAS の create-if-missing を実行）。

TimeBucket から呼び出す例（推奨）
```csharp
// 1m ベース移行後に rows_last TABLE を確保（存在しなければ CTAS）
await TimeBucket.Set<Bar1m>(ctx, Period.Minutes(1)).EnsureRowsLastAsync();
```

KsqlContext から直接呼び出す例
```csharp
await ctx.EnsureRowsLastTableAsync<Bar1m>();
```

注意:
- いずれも TABLE の存在を確保する API です。内容（最新値）は 1s rows の供給により更新されます。必要に応じて上記「CTAS 再構築」または「1s rows への最小挿入」で rows_last を最新化してください。

重要（移行データがある場合の指針）
- TimeBucket.WriteAsync で 1m/5m/1h のベースに移行データを投入した後は、必ず上記の EnsureRowsLastAsync を呼び出してください。
- これにより、`*_1s_rows_last` TABLE が create-if-missing で整備され、継続（Continuation）や起動時バックフィルのアンカーとして参照できる状態が保証されます。

## 対応例（Tick → 1分足の生成）
前提
- MarketSchedule: 2025-01-15 の 09:00:00–15:00:00（UTC）を営業、昼休み 11:30–12:30（UTC）
- continuation=true、対象は Broker=BRK, Symbol=AAA

Tick（一部）
```
08:59:58  AAA 100.0   ← 時間外（除外）
09:00:05  AAA 100.5   ← 営業開始後、最初の約定
09:00:20  AAA 101.0
09:00:50  AAA 100.8
09:01:40  AAA 100.7
11:29:50  AAA 101.2
12:10:00  AAA 101.3   ← 昼休み（除外）
12:30:10  AAA 101.1   ← 営業再開後
15:00:00  AAA 101.0   ← Close ちょうどは次スロット扱い（除外）
```

生成される 1分足（概念）
```
09:00:00–09:01:00  O=100.5 H=101.0 L=100.5 C=100.8
09:01:00–09:02:00  O=100.8 H=100.8 L=100.7 C=100.7   （09:01の最初が欠けても継続: O は前足の C）
…
11:30:00–12:30:00  休止（行なし。continuation でも休場に carry-forward しない）
12:30:00–12:31:00  O=101.1 H=101.1 L=101.1 C=101.1
```

メモ
- continuation=false の場合は、09:01 の最初が無ければその足は生成されず欠番になる。
- Close ちょうどのタイムスタンプは半開区間のため次枠扱い＝当日の最終足には含めない。

関連: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Topics-Config](Tumbling-Topics-Config)

## 対応例（5分足）
考え方
- 直接 5 分で集計するか（推奨）、1 分足から再集計するかの2通りがあります。
- 再集計はソースの 1 分足が「生の tick から忠実に OHLC を出したもの」である前提が必要です。

LINQ DSL（直接 5 分）
```csharp
modelBuilder.Entity<Bar5m>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>(/* join */, dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Minutes = new[] { 5 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar5m {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  }));
```

命名と保持（例）
- トピック: `bar_5m_live`, `bar_5m`
- 保持目安: `_live` は 10〜30 分、`_5m` は 14〜60 日（詳細は [Tumbling-Topics-Config](Tumbling-Topics-Config)）

## 対応例（1時間足）
ポイント
- TimeFrame で市場時間に制約しているため、1 時間窓に昼休みが跨っていても、休場中の tick は除外されます。
- continuation=true の場合でも休場時間帯は carry-forward しません（休場は非連続）。
- 1 時間窓内に有効 tick が一件もなければ、その窓の足は生成されません。

LINQ DSL（1 時間）
```csharp
modelBuilder.Entity<Bar1h>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>(/* join */, dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Hours = new[] { 1 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar1h {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  }));
```

命名と保持（例）
- トピック: `bar_1h_live`, `bar_1h`
- 保持目安: `_live` は 10〜120 分、`_1h` は 30〜180 日（詳細は [Tumbling-Topics-Config](Tumbling-Topics-Config)）

## 連鎖集計 vs 直接集計（注意点）
- 1m→5m→1h のように下位足から再集計する場合、各足の Open/Close が「最初/最後の tick」由来であることが重要です。
- 中間でフィルタや再サンプリングを挟むと、5m/1h の High/Low/Close が歪む可能性があります。可能なら各粒度で直接集計する設計を推奨します。
