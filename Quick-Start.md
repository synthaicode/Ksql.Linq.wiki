## Quick Start（最小サンプル実行）

前提
- .NET 8 SDK
- Kafka / Schema Registry / ksqlDB が起動済み

処理の概要（何が起きるか）
- 設定（BootstrapServers / SchemaRegistry.Url / KsqlDbUrl）を読み込み、`KsqlContext` を生成
- `Entity<T>()` でエンティティを登録し、Avro スキーマを Schema Registry に登録
- 必要な KSQL DDL を `CREATE / CREATE IF NOT EXISTS` で適用
- `AddAsync` で送信、`ForEachAsync` で受信（Push）。失敗は `OnError`/DLQ 方針で処理
- 伝播確認は rows_last/ライブ購読や `TimeBucket.ReadAsync` を利用

最小 appsettings.json
```json
{
  "KsqlDsl": {
    "Common": { "BootstrapServers": "localhost:9092", "ClientId": "app" },
    "SchemaRegistry": { "Url": "http://localhost:8081" },
    "KsqlDbUrl": "http://localhost:8088",
    "DlqTopicName": "dead-letter-queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

最小コード（送信→受信）
```csharp
using Ksql.Linq;
using Ksql.Linq.Core.Attributes;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

[KsqlTopic("quickstart-basic")]
public class Hello { public int Id { get; set; } public string Text { get; set; } = ""; }

public class AppCtx : KsqlContext
{
  public AppCtx(IConfiguration cfg, ILoggerFactory? lf=null) : base(cfg, lf) {}
  public EventSet<Hello> Hellos { get; set; }
  protected override void OnModelCreating(IModelBuilder b) => b.Entity<Hello>();
}

var cfg = new ConfigurationBuilder().AddJsonFile("appsettings.json").Build();
await using var ctx = new AppCtx(cfg, LoggerFactory.Create(b => b.AddConsole()));

await ctx.Hellos.AddAsync(new Hello { Id = 1, Text = "Hello Ksql.Linq" });
await ctx.Hellos.ForEachAsync(m => { Console.WriteLine(m.Text); return Task.CompletedTask; });
```

実行手順
1) appsettings.json を配置
2) 上記コードを `Program.cs` に配置
3) `dotnet run`

次のステップ
- 受信制御や DLQ の扱い: [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)
- 設定詳細: [Appsettings](Appsettings)
- 概要と構成: [Overview](Overview)
