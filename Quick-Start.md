NOTE: In this repo docker-compose test environment, use 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB). Samples below are aligned to these ports. If you use external services, adjust the URLs accordingly.
Purpose: Provide the minimal steps and configuration to produce/consume with Ksql.Linq in a local/dev setup.


NOTE: 本リポの docker compose 検証環境では 127.0.0.1:39092 (Kafka) / 18081 (Schema Registry) / 18088 (ksqlDB) を使用します。以下の設定例はそれに合わせています。physicalTests/up.ps1 で起動した場合も同様です。127.0.0.1:39092/8081/8088 を使う外部環境では適宜読み替えてください。

## Prerequisites
- .NET 8 SDK
- Kafka / Schema Registry / ksqlDB running

## What you will do
- Load configuration (BootstrapServers / SchemaRegistry.Url / KsqlDbUrl) and create `KsqlContext`
- Register entities with `Entity<T>()` and register Avro schemas in Schema Registry
- Apply required KSQL DDL via `CREATE / CREATE IF NOT EXISTS`
- Produce with `AddAsync` and consume with `ForEachAsync` (Push)

## Minimal appsettings.json
```json
{
  "KsqlDsl": {
    "Common": { "BootstrapServers": "127.0.0.1:39092", "ClientId": "app" },
    "SchemaRegistry": { "Url": "http://127.0.0.1:18081" },
    "KsqlDbUrl": "http://127.0.0.1:18088",
    "DlqTopicName": "dead_letter_queue",
    "DeserializationErrorPolicy": "DLQ"
  }
}
```

## Minimal code (produce/consume)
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

## Run
1) Save `appsettings.json`
2) Put the code into `Program.cs`
3) `dotnet run`

## Next steps
- Error handling and DLQ: [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)
- Configuration details: [Appsettings](Appsettings)
- Overview and concepts: [Overview](Overview)



