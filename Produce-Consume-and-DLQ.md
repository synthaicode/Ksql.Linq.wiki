**送信と受信、DLQ**

- 送信は `AddAsync`、受信は `ForEachAsync` を基本に統一。失敗時はエラー方針や DLQ を組み合わせて安全に運用します。

**はじめに（位置づけ）**
- DSL/POCO で宣言した型を Kafka へ送受信します。ksqlDB の DDL/永続クエリは別途適用されます。
- 本ページは「運用時の受信制御と DLQ 実務」にフォーカス。全体図は [Overview](Overview) と [Sequence-and-Observation](Sequence-and-Observation)。

**送信（Produce）**
```csharp
await ctx.Set<BasicMessage>().AddAsync(new BasicMessage
{
  Id = 1,
  CreatedAt = DateTime.UtcNow,
  Text = "Hello"
});
```

**DLQ からの再処理フロー（元トピック参照）**
- 目的: DLQ レコードで対象を特定し、「元トピック」から当該データ本体を取り出して再処理する。
- 手順（例）
  1) `ctx.Dlq.ReadAsync()` で `SourceTopic`/エラーメタ/相関ヘッダ（例: `cid`）を特定。
  2) 検証用に別 `GroupId` + `AutoOffsetReset=Earliest` で元トピックを読み、条件で抽出。
  3) 原因を修正後、再送（AddAsync）または補正ロジックで吸収。
- .NET の簡易抽出例（条件でフィルタ）
```csharp
await ctx.Set<ProblemMessage>()
  .WithGroupId("reprocess-group")
  .WithAutoOffsetReset(AutoOffsetReset.Earliest)
  .ForEachAsync((m, h, meta) =>
  {
    if (h.GetValueOrDefault("cid") == failedCid)
    {
      // 再処理ロジック
    }
    return Task.CompletedTask;
  });
```
- kcat での抽出例（簡易）
```bash
kcat -b <broker:9092> -t <source-topic> -C -o beginning -e \
  | grep '<failed-cid>'
```
- 注意: 検証は専用 `GroupId` を用意し、本番コンシューマのオフセットに影響しないようにする（[Consumption-Rules](Consumption-Rules), [Appsettings](Appsettings)）。

**ベストプラクティス（受信ハンドラ）**
- 冪等性: 同一キーの重複に耐える処理（外部更新は upsert 指向）。
- 例外分類: リトライで改善するもの（ネットワーク/一時的）と DLQ 行き（入力不正）を分ける。
- 相関子: `cid` などのヘッダを付与し、DLQ 調査と再処理の突合に使う（[Messaging-Model](Messaging-Model)）。
- タイムアウト: ハンドラは短く保ち、長処理は別ワーカーへ委譲。

**受信（Consume）**
```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
await ctx.Set<BasicMessage>().ForEachAsync(m =>
{
  Console.WriteLine($"{m.Id} {m.CreatedAt:o} {m.Text}");
  return Task.CompletedTask;
}, cancellationToken: cts.Token);
```

**受信時の制御（DLQ を含む）**
- エラー方針: `.OnError(...)` で `Skip`/`Retry`/`DLQ` を選択可能。
- リトライ: `.WithRetry(count, interval)` または `.WithRetryWhen(predicate, ...)` を使用。
- DLQ の参照: `ctx.Dlq.ReadAsync()` や `ctx.Dlq.ForEachAsync(...)` で死活調査・再処理の足がかりに。

```csharp

```
await foreach (var rec in ctx.Dlq.ReadAsync())
{
  Console.WriteLine(rec.RawText); // 原因調査
}
**運用上の制約（DLQ の扱い）**
- DLQ には「問題のデータ本体」は格納しません（主にエラーの要約/メタ情報）。
- 再処理や詳細調査は、DLQ 情報で対象を特定したうえで「元のトピック」から当該レコードを取り出して行います。
- 実運用では、キーや発生時刻、ログの相関情報を手掛かりに元トピックを参照・抽出します（例: 運用ツールや `kcat`、検証用コンシューマを利用）。

**サンプル参照（ローカルパス）**
- 最小の送受信: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`（README 併読推奨）
- Hello World（待機→受信の流れ）: `C:\dev\Ksql.Linq\examples\hello-world\Program.cs`
- 手動コミット（autoCommit: false）: `C:\dev\Ksql.Linq\examples\manual-commit\Program.cs` / `README.md`
- エラー処理と DLQ: `C:\dev\Ksql.Linq\examples\error-handling-dlq\Program.cs` / `README.md`
- 条件付き再試行（OnError + WithRetry）: `C:\dev\Ksql.Linq\examples\retry-onerror\Program.cs`

**関連**
- 設定（DLQ/Consumer）: [Appsettings](Appsettings)
- 運用注意の要点: [Ops-Cautions-Summary](Ops-Cautions-Summary)

**Tumbling を使用する場合の注意**
- 固定幅ウィンドウ（TUMBLING）で集計を行うと、内部状態（キー×ウィンドウごとの集計値）が保持されます。
- この内部状態は Kafka Streams 互換のステートストアで管理され、実装として RocksDB が用いられます。
- そのため、キー種類が多い・ウィンドウ保持が長い・同時に扱うウィンドウが多い場合、RocksDB のデータサイズが増大します。
- 運用上のポイント:
  - キーのカーディナリティ（種類数）を意識して設計する（必要に応じて正規化・集約）。
  - ウィンドウ/ライブ系の保持期間は最小限に調整し、不要な派生は作り過ぎない。
  - ステートストア（RocksDB）のディスク使用量を監視し、必要に応じて専用ディスク/ディレクトリを用意する。
  - 再起動時は changelog からの再構築が走るため、復元時間と changelog の保持・スループットにも注意する。
- 参考: `C:\dev\Ksql.Linq\examples\windowing\README.md`（TUMBLING/HOPPING/SESSION の要点）、`C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`（ライブ系の読み出し）

**設定（抜粋）**
```json
{
  "KsqlDsl": {
    "DlqTopicName": "dead-letter-queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

**エラー方針（OnError）の考え方**
- Skip: ハンドラ例外をスキップして次へ進む（要冪等性・欠落許容）。
- Retry: `.WithRetry(...)` と併用し、一過性エラーを局所吸収（回数/バックオフ設計）。
- DLQ: 入力不正や復旧不能なケースを転送（本体は DLQ へは入れない。再処理は元トピック参照）。
- 代表例（分類して再試行/転送）
```csharp
await ctx.Set<Input>()
  .OnError(ErrorAction.DLQ)
  .WithRetryWhen(ex => ex is HttpRequestException, 3, TimeSpan.FromMilliseconds(200))
  .ForEachAsync(ProcessAsync);
```

**手動コミットの流れ（autoCommit: false）**
- 目的: 成功したものだけオフセットを進める（外部I/Oを伴う処理で有効）。
- 基本: try 成功後に `Commit(entity)`、catch で未コミットのまま例外処理（Retry/DLQ/Skip）。
```csharp
await ctx.Orders.ForEachAsync(async (o, h, meta) =>
{
  await HandleAsync(o);
  ctx.Orders.Commit(o);
}, autoCommit: false);
```

**Backpressure/タイムアウト**
- `timeout:` パラメータや `CancellationToken` を渡し、長期ブロッキングを避ける。
- ハンドラは短時間で返す。重い処理はキュー/ワーカーへ委譲。

**GroupId/開始位置の指針**
- 本番処理: 固定 `GroupId` + `AutoOffsetReset=Latest`。
- 検証/再処理: 別 `GroupId` + `AutoOffsetReset=Earliest`（本番と分離）。
- ロールアウト: 1Podずつ切替（rebalance 抑制）。Ready 条件を満たしてからトラフィック合流（詳細は [Consumption-Rules](Consumption-Rules) と [Sequence-and-Observation](Sequence-and-Observation)）。

**順序性/冪等性**
- パーティション内の順序は維持される前提で設計。複数パーティションの相互順序は保証されない。
- 冪等な外部更新（upsert/重複ガード）を徹底する。キー設計と idempotency キーの付与を推奨（`cid` ヘッダ等）。

**参考**
- API 概要/例外処理: `docs/api_reference.md`
- 詳細設定: `docs/configuration_reference.md`
## 概要
- AddAsync/ForEachAsync による送受信を統一し、OnError と DLQ で安全に運用します。
- GroupId/AutoOffsetReset の使い分けと、手動コミット/リトライ/再処理（元トピック参照）が要点です。

## 目次
- 概要
- クイックスタート（送信と受信）
- 設定
- 基本操作（受信制御・DLQ）
- 応用・運用（再処理/手動Commit/順序性など）
- Tumbling の注意
- トラブルシュート
- サンプル
- 関連

## クイックスタート（送信と受信）
