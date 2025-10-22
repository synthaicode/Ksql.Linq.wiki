# Kafka.Ksql.Linq ユーザーガイド（総合版）

このガイドは「大きな視点 → 実装の細部」までを体系立てて解説します。まずは構成全体を掴み、その後に POCO/DSL、メッセージング、ビュー、運用（DLQ/監視）、そして appsettings.json の実践例（Tumbling などの特殊トピック設定を含む）を示します。

---

## 10,000 フィートの全体像

1) 共有 POCO を定義し、`KsqlContext` に `Entity<T>()` 登録
2) Schema Registry にスキーマ登録（自動）/ ksqlDB に DDL 反映（自動）
3) `AddAsync` で送信、`ForEachAsync` で受信（Push/Pull 併用）
4) 永続ビューは `ToQuery` で宣言（KSQL に最適化）
5) 失敗は DLQ を起点に調査（本体は DLQ ではなく“元トピック”で再取得）
6) Tumbling/ライブ系はトピック構成・保持期間・RocksDB の状態量に注意

関連ページ: [Overview](Overview.md), [Messaging-Model](Messaging-Model.md), [Tumbling（時間足）](Tumbling.md), [KSQL の API 対応](KSQL-API.md)

---

## POCO と DSL（基礎）

### エンティティと属性
- `[KsqlTopic]`, `[KsqlTimestamp]`, `[KsqlTable]`, 必要に応じて `[KsqlKey]`, `[KsqlDecimal]`
- 共有 POCO プロジェクトで定義し、各アプリは参照のみ（変更は集約リポジトリで）

```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}

[KsqlTable("hourly-counts")]
public class HourlyCount
{
  [KsqlKey] public int Hour { get; set; }
  public long Count { get; set; }
}

public class MyAppContext : KsqlContext
{
  public EventSet<BasicMessage> BasicMessages { get; set; } = null!;
  public EntitySet<HourlyCount> HourlyCounts { get; set; } = null!;
}
```

### ビュー DSL（`ToQuery`）
`From/Join/Where/Select` を連鎖して永続ビュー（CSAS/CTAS 相当）を定義します。

---

## メッセージング（送受信）

### 送信/受信の最小例

```csharp
await ctx.BasicMessages.AddAsync(new BasicMessage
{
  Id = Random.Shared.Next(),
  CreatedAt = DateTime.UtcNow,
  Text = "Basic Flow"
});

await ctx.BasicMessages.ForEachAsync(async m =>
{
  Console.WriteLine($"Consumed: {m.Text}");
  await Task.CompletedTask;
});
```

ヘッダ・メタの扱い、手動コミット（`autoCommit: false`）の切替も可能です。

```csharp
var headers = new Dictionary<string, string> { ["source"] = "api" };
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

await ctx.BasicMessages.AddAsync(
  new BasicMessage { Id = 1, CreatedAt = DateTime.UtcNow, Text = "With header" },
  headers,
  cts.Token);

await ctx.BasicMessages.ForEachAsync(
  (m, h, meta) =>
  {
    Console.WriteLine($"{meta.Topic}:{meta.Offset} => {h["source"]}");
    ctx.BasicMessages.Commit(m);
    return Task.CompletedTask;
  },
  timeout: TimeSpan.FromSeconds(10),
  autoCommit: false);
```

---

## ビュー/クエリ（ToQuery）

永続ビューは `ToQuery` で宣言し、`From/Join/Where/Select` を組み立てます。

```csharp
modelBuilder.Entity<OrderSummary>().ToQuery(q => q
  .From<Order>()
  .Join<Customer>((o, c) => o.CustomerId == c.Id)
  .Where((o, c) => c.IsActive)
  .Select((o, c) => new OrderSummary { OrderId = o.Id, CustomerName = c.Name }));
```

Tumbling + 集計の例:

```csharp
modelBuilder.Entity<HourlyCount>().ToQuery(q => q
  .From<BasicMessage>()
  .Tumbling(m => m.CreatedAt, new Windows { Hours = new[] { 1 } })
  .GroupBy(m => m.CreatedAt.Hour)
  .Select(g => new HourlyCount { Hour = g.Key, Count = g.Count() }));
```

---

## 失敗時の扱い（DLQ）

- `.OnError(ErrorAction.DLQ)` で失敗を DLQ へ。`ctx.Dlq.ReadAsync/ForEachAsync` で確認。
- 運用制約: DLQ にはデータ本体は入りません（要約/メタ情報）。本体は「元トピック」から抽出して再処理します。

```csharp
await ctx.BasicMessages
  .OnError(ErrorAction.DLQ)
  .ForEachAsync(_ => throw new Exception("fail"));

await ctx.Dlq.ForEachAsync(r => { Console.WriteLine(r.RawText); return Task.CompletedTask; });
```

---

## appsettings.json（実践）

### 最小構成
少なくとも `BootstrapServers` / `SchemaRegistry.Url` / `KsqlDbUrl` を設定します。

```json
{
  "KsqlDsl": {
    "Common": { "BootstrapServers": "localhost:9092", "ClientId": "app" },
    "SchemaRegistry": { "Url": "http://localhost:8085" },
    "KsqlDbUrl": "http://localhost:8088",
    "DlqTopicName": "dead-letter-queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

### トピックごとの上書き（Producer/Consumer/Creation）
エンティティ/トピック単位でプロパティを上書きします。セクションは `KsqlDsl:Topics.<name>.*` を使用します。

```json
{
  "KsqlDsl": {
    "Topics": {
      "basic-produce-consume": {
        "Producer": { "Acks": "All" },
        "Consumer": { "GroupId": "custom-group", "AutoOffsetReset": "Earliest" },
        "Creation": { "NumPartitions": 3, "ReplicationFactor": 1 }
      }
    }
  }
}
```

### Tumbling を利用する場合の設定（重要）
Tumbling/ライブ系はトピック構成が通常と異なります。ベース（確定値）とライブ（速報）、場合により 1 秒行の“行ストリーム”を分離します。

例: 1 分足ベース `bar_1m`、ライブ `bar_1m_live` の併用（保持期間を分離）

```json
{
  "KsqlDsl": {
    "Topics": {
      "bar_1m": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": {
            "retention.ms": "3600000",
            "cleanup.policy": "delete"
          }
        }
      },
      "bar_1m_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "300000" }
        }
      }
    }
  }
}
```

- ベース（`bar_1m`）は長めに保持、ライブ（`bar_1m_live`）は短期保持で速報に特化。
- 1 秒行（`<base>_1s_rows`）を併用する場合は短期保持で十分（検証/観測用途）。
- RocksDB（内部ステート）サイズ増に注意。キー数/保持期間/同時ウィンドウ数で増減します（詳細は [Tumbling](Tumbling.md)）。

SASL_SSL や環境別設定の例は [Appsettings](Appsettings.md) を参照してください。

---

## 運用・拡張

- DI/Logging 連携、バリデーション/タイムアウトの調整、メトリクス/ヘルスチェックは既存の .NET 構成に統合可能です。
- Schema Registry の互換性ポリシー（FORWARD/STRICT）を遵守し、変更は共有 POCO プロジェクトで管理します。

---

## 参照・サンプル

- 機能マップ: [KSQL の API 対応](KSQL-API.md)
- 時間足/Tumbling: [Tumbling](Tumbling.md)
- サンプル一覧: [Examples](Examples.md)
- 設定リファレンス: [Configuration-Reference](Configuration-Reference.md), [Appsettings](Appsettings.md)
