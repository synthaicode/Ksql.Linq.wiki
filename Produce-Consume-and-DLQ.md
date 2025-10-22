**送信と受信、DLQ**

- 送信は `AddAsync`、受信は `ForEachAsync` を基本に統一。失敗時はエラー方針や DLQ を組み合わせて安全に運用します。

**送信（Produce）**
```csharp
await ctx.Set<BasicMessage>().AddAsync(new BasicMessage
{
  Id = 1,
  CreatedAt = DateTime.UtcNow,
  Text = "Hello"
});
```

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
await foreach (var rec in ctx.Dlq.ReadAsync())
{
  Console.WriteLine(rec.RawText); // 原因調査
}
```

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

**参考**
- API 概要/例外処理: `docs/api_reference.md`
- 詳細設定: `docs/configuration_reference.md`
