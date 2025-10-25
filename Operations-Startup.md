# Operations-Startup

目的: Ksql.Linq アプリを安全に立ち上げるための手順をフェーズ別に整理します。Schema Registry 登録と初期 DDL の実行までをカバーします（監視や Lag 調整は別ページ）。

## フェーズ概要（手順）
- フェーズ0: モデル登録（`Set<T>()` 登録、型定義の整備）
- フェーズ1: スキーマ登録（Schema Registry）
  - すべてのエンティティの Avro キー/値スキーマを登録
  - 注意: 互換性や型のマッピング（例: `decimal`）に留意
- フェーズ2: 基本 DDL（KSQL）
  - Kafka トピック作成（`num.partitions`/`replication.factor` 等）
  - ksqlDB への `CREATE STREAM/TABLE` 実行
- フェーズ3: 実行系 DDL（KSQL）
  - `CREATE TABLE AS SELECT`（CTAS）または `CREATE STREAM` + `INSERT INTO` を作成・実行
  - 実行状態（RUNNING）と対象トピックの流量/レコード確認
- 補足（rows_last の初期化）
  - `<base>_1s_rows` があれば、必要に応じて `<base>_1s_rows_last` を create-if-missing で作成

確認コマンド（例）
- `SHOW STREAMS;` / `SHOW TABLES;`
- `DESCRIBE <name>;`
- `SELECT * FROM <name> EMIT CHANGES LIMIT 1;`

## 起動時の考え方（Startup Fill）
- 監視対象 TABLE を明示登録し、Kafka/ksqlDB の疎通・権限・基本 DDL の正当性を確認
- 必要に応じて初回の「埋め戻し（Fill）」や rows_last の作成を行う

## Schema Registry をスキップする構成（オプション）
- SR を運用外にする場合、Context 側で登録をスキップ可能
```csharp
public class AppContext : KsqlContext
{
    protected override bool SkipSchemaRegistration => true; // SR登録と関連DDLをスキップ
    public AppContext(IConfiguration cfg, ILoggerFactory? lf = null) : base(cfg, lf) { }
}
```
- 追加オプション例
```csharp
var options = new KsqlContextOptions()
    .UseSchemaRegistry(new SchemaRegistryConfig { Url = "http://unused" })
    .ConfigureValidation(autoRegister: false, failOnErrors: false);
```

## DDL 生成の例（参考）
- simple entity の `CREATE STREAM/TABLE` を生成
```csharp
var gen = new Ksql.Linq.Query.Pipeline.DDLQueryGenerator();
var model = ctx.ModelRegistry.Get(typeof(BasicMessage));
var provider = new EntityModelDdlAdapter(model);
var ddl = model.StreamTableType == StreamTableType.Table
    ? gen.GenerateCreateTable(provider)
    : gen.GenerateCreateStream(provider);
Console.WriteLine(ddl);
```
- 実行系 DDL（CTAS/INSERT）の生成
```csharp
var ddl2 = KsqlCreateStatementBuilder.Build(
    model.GetTopicName(), model.QueryModel!, model.KeySchemaFullName, model.ValueSchemaFullName,
    t => ctx.ResolveTopicName(t));
Console.WriteLine(ddl2);
```

注意
- この構成では SR 登録/検証を実施しないため、実行前に対象の存在や互換性の確認が別途必要
- Context の検証ロジックや SR クライアントの初期化は最小限（ダミーURL など）で十分

## 関連
- 観測/監視: [Observation-Events](Observation-Events)
- 監視と調整（Lag）: [Lag-Monitoring-and-Tuning](Lag-Monitoring-and-Tuning)
- 初期運用フロー: [Ksql-First-Operations](Ksql-First-Operations)
