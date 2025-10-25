## 概要 — Kafka メッセージ送受信の統一モデル

Ksql.Linq では、送信（AddAsync）と受信（ForEachAsync）を統一された非同期モデルで扱います。送信失敗時はエラー方針と DLQ（Dead Letter Queue）を組み合わせ、安全なリカバリを実現します。

- 送信（Produce）: DTO（POCO）を Kafka に送出。DLQ は別トピックで連携
- 受信（Consume）: トピックを購読し、メッセージごとにハンドラ実行
- DLQ 処理: 失敗レコードを再抽出し、修正後に再投入

目的: アプリケーションが例外で停止しない Kafka 処理系を、1 行の AddAsync / ForEachAsync で統一的に扱うこと。

### 送信（Produce）
```csharp
await ctx.Set<BasicMessage>().AddAsync(new BasicMessage
{
    Id = 1,
    CreatedAt = DateTime.UtcNow,
    Text = "Hello"
});
```

POCO 構造（BasicMessage）は自動的に Avro へシリアライズされます。エラー発生時は DLQ 方針（ErrorAction.DLQ）や `.WithRetry(...)` を併用して回復可能です。

### 受信（Consume）
```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));

await ctx.Set<BasicMessage>()
    .ForEachAsync(m =>
    {
        Console.WriteLine($"{m.Id}: {m.Text}");
        return Task.CompletedTask;
    }, cts.Token);
```

トピックから自動で POCO を復元し、ハンドラに渡します。長時間実行タスクでは CancellationToken を活用して安全に終了可能です。

## エラー制御（DLQ を含む）
- エラー方針: `.OnError(ErrorAction.Skip|ErrorAction.DLQ)`
- リトライ: `.WithRetry(count, interval)` または `.WithRetryWhen(predicate, ...)`
- DLQ の参照: `ctx.Dlq.ReadAsync()` / `ctx.Dlq.ForEachAsync(...)`

## DLQ からの再処理（元トピック復帰）
DLQ は失敗したレコードを退避し、後で再投入できる仕組みです。

手順（例）
1) `ctx.Dlq.ReadAsync()` で `SourceTopic` や相関ヘッダ（例: `cid`）から対象を特定
2) 検証用に別 `GroupId` + `AutoOffsetReset=Earliest` で元トピックを読み、条件で抽出
3) 原因修正後、再送（AddAsync）または補正ロジックで復旧

サンプルコード（.NET）
```csharp
await ctx.Set<ProblemMessage>()
  .WithGroupId("reprocess-group")
  .WithAutoOffsetReset(AutoOffsetReset.Earliest)
  .ForEachAsync((m, headers, meta) =>
  {
      if (headers.GetValueOrDefault("cid") == failedCid)
      {
          return ctx.Set<BasicMessage>().AddAsync(m);
      }
      return Task.CompletedTask;
  });
```

参考（kcat での抽出）
```bash
kcat -b broker:9092 -t <source-topic> -C -o beginning -e | grep '<failed-cid>'
```

補足: 再処理時は専用 GroupId を使用し、既存コンシューマのオフセットへ影響しないようにする（[Consumption-Rules](Consumption-Rules) 参照）。

## 設定（抜粋）
```json
{
  "KsqlDsl": {
    "DlqTopicName": "dead_letter_queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

## ベストプラクティス（運用ルール）
- 冪等性: 同一キーの重複に耐える処理（外部更新は upsert 指向）
- 例外分類: 一過性（Retry）と入力不正（DLQ）を明確に分ける
- 相関子: `cid` などのヘッダを付与し、DLQ 調査と再処理の突合に使う
- タイムアウト: ハンドラは短く保ち、長処理は別ワーカーへ委譲

## サンプル
- 最小の送受信: `/examples/basic-produce-consume/Program.cs`（README 併読推奨）
- Hello World（待機→受信の流れ）: `/examples/hello-world/Program.cs`
- 手動コミット（autoCommit: false）: `/examples/manual-commit/Program.cs` / `README.md`
- エラー処理と DLQ: `/examples/error-handling-dlq/Program.cs` / `README.md`
- 条件付き再試行（OnError + WithRetry）: `/examples/retry-onerror/Program.cs`

## 関連
- 設定（DLQ/Consumer）: [Appsettings](Appsettings)
- 設定（トピック単位の上書き）: [Configuration-Reference — 1.2 Topics (per-topic settings)](Configuration-Reference#12-topics-per-topic-settings)

## トラブルシュート
- 受信しない/遅い: group lag を確認（kafka-consumer-groups.sh --describe）。Ready 条件（DDL 反映/内部トピック安定/観測イベント）を満たすか確認
- 取りこぼし: コンシューマ開始順序と AutoOffsetReset を見直し（Earliest で検証用グループ）
- DLQ が増える: 入力不正か一過性かを分類（WithRetryWhen で一過性を吸収、恒常的なものは DLQ へ）

