目的: 最小のコードで実装の流れを把握するためのチュートリアル（Build → Register → Send/Receive → View → DLQ）。詳細な API は API-Reference を参照してください。

## 1) コンテキストの構築（設定から開始）
```csharp
var configuration = new ConfigurationBuilder()
  .AddJsonFile("appsettings.json").Build();

var ctx = KsqlContextBuilder.Create()
  .UseConfiguration(configuration)
  .UseSchemaRegistry(configuration["KsqlDsl:SchemaRegistry:Url"]!)
  .EnableLogging(LoggerFactory.Create(b => b.AddConsole()))
  .BuildContext<MyAppContext>();
```

## 2) エンティティの登録（使う型を選ぶ）
```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}

protected override void OnModelCreating(IModelBuilder b)
  => b.Entity<BasicMessage>();
```

## 3) 送受信（Send & Receive）
```csharp
await ctx.Set<BasicMessage>().AddAsync(new BasicMessage
{
  Id = Random.Shared.Next(),
  CreatedAt = DateTime.UtcNow,
  Text = "Basic Flow"
});

await ctx.Set<BasicMessage>().ForEachAsync(m =>
{
  Console.WriteLine($"Consumed: {m.Text}");
  return Task.CompletedTask;
});
```

## 4) ビュー定義（ToQuery）
```csharp
modelBuilder.Entity<OrderSummary>().ToQuery(q => q
  .From<Order>()
  .Join<Customer>((o, c) => o.CustomerId == c.Id)
  .Where((o, c) => c.IsActive)
  .Select((o, c) => new OrderSummary { OrderId = o.Id, CustomerName = c.Name }));
```

## 5) DLQ の確認（失敗レコード）
```csharp
await foreach (var rec in ctx.Dlq.ReadAsync())
{
  Console.WriteLine(rec.RawText);
}
```

関連: 詳細な API は [API-Reference](API-Reference)、設定は [Appsettings](Appsettings)、送受信の補足は [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)

