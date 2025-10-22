**Tumbling（時間足）機能の説明**

- 固定幅ウィンドウで集計（例: 1分、5分）。終値や高値安値など典型的なバー系列を生成します。
- 本 OSS では LINQ DSL で宣言し、KSQL（CSAS/CTAS）と Kafka Streams のステートストア（RocksDB）で実現します。

**代表的な宣言（抜粋）**
```csharp
modelBuilder.Entity<Bar>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>((r, s) =>
         r.Broker == s.Broker
      && r.Symbol == s.Symbol
      && s.OpenTimeUtc <= r.TimestampUtc && r.TimestampUtc < s.CloseTimeUtc,
      dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Minutes = new[] { 1, 5 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar
  {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  }));
```

**オプションとその効果**
- 対象列: `Tumbling(r => r.TimestampUtc, ...)`
  - ウィンドウ境界を決めるタイムスタンプ列を指定します。
- ウィンドウ長: `new Windows { Minutes = new[] { 1, 5, 15 } }`
  - 複数の足を同時に生成できます（例: 1分と5分）。
- 継続（carry-forward）: `continuation: true`
  - 入力が欠けた区間も「前回終値（Close）」を持ち越して連続した足を形成します（空足の補完）。
  - ライブ系では可視化や監視に有効。検証系では期待件数に注意（空足もカウントされる）。
- 毎秒の送信（ライブ反映）
  - ライブ読み出しは「毎秒の進捗」を反映するパターンを採用します。
  - 慣習: 1分足のライブは `<base>_1m_live`、1秒行は `<base>_1s_rows`。最終確定はベース `<base>_1m` に保持。
  - 例: サンプル `bar-1m-live-consumer`（毎秒の部分結果を購読）を参照。

**MarketSchedule（市場スケジュール）の機能と使い方**
- 目的: 営業時間・休場日・セッション境界に沿って足を区切るための参照データ。
- 使い方: `TimeFrame<MarketSchedule>(join 条件, dayKey: s => s.MarketDate)` で Tick とスケジュールを結合。
  - `OpenTimeUtc/CloseTimeUtc`: 取引時間の範囲
  - `MarketDate`: 営業日キー（集計の“日”単位を決める）
- 週の開始（例: 月曜スタート）
  - `MarketDate`（または週キー）を「月曜起点」で算出してスケジュールに格納します（ISO 週やローカル規則に合わせる）。
  - 例えば「金曜→月曜」またぎの足形成を避けるには、週キーを明示して時間軸を制御します。
- 運用ポイント
  - 祝日・短縮取引・サマータイムの反映（スケジュールの生成・配布を標準化）。
  - スケジュール変更時は `MarketDate`/セッション境界の互換性に注意（後方互換の原則）。
  - 監視: “足の欠落” と “過剰補完” を検知（Continuation=true の副作用を含めて確認）。

**RocksDB（内部ステート）の注意**
- Tumbling はキー×ウィンドウの状態を RocksDB に保持します。キー数・保持期間・同時ウィンドウ数に応じてサイズが増加。
- 推奨運用
  - キーのカーディナリティを意識した設計（不要なディメンションは落とす）。
  - ライブ系とベース系の保持設計を分離（`_live` は短期、ベースは適切な期間）。
  - ディスク監視（容量・IOPS）と changelog からの復元時間の把握。

**サンプル参照（ローカルパス）**
- スケジュール＋Tumbling＋継続: `C:\dev\Ksql.Linq\examples\whenempty-schedule\Program.cs`
- ライブ 1分バー購読: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`
- ウィンドウ/集約の要点: `C:\dev\Ksql.Linq\examples\windowing\README.md`

