目的: 運用（Operations）観点で、起動シーケンスとイベント監視の要点、さらに Schema Registry に接続せず DDL のみを確認する方法（オプション設定/手順）をまとめます。

## 起動シーケンス（概要）
- フェーズ0: モデル確立（`Set<T>()` 登録、動的型の注入）
- フェーズ1: スキーマ登録（Schema Registry）
  - すべてのエンティティの Avro キー/値スキーマを登録
  - 例外時はログに詳細を出力（decimal などの検証を含む）
- フェーズ2: シンプルエンティティの DDL（KSQL）
  - Kafka トピック作成（NumPartitions/ReplicationFactor 適用）→ ksqlDB ウォームアップ → `CREATE STREAM/TABLE`
- フェーズ3: クエリ定義エンティティの DDL（KSQL）
  - `CREATE TABLE AS SELECT` もしくは `CREATE STREAM` + `INSERT INTO` を生成・発行
  - 永続クエリの RUNNING 待機、トピック構成の検証
- 付帯: rows_last の CTAS（create-if-missing）
  - `<base>_1s_rows` の検出/作成後に `<base>_1s_rows_last` を自動整備（存在しない場合）
- 監視/ウォームアップ
 - キャッシュ対象 TABLE の登録、Kafka/ksqlDB の到達性チェック、必要に応じた Startup Fill の起動

関連: `KsqlContext.Orchestrator.Schema` / `Runtime.Schema.SchemaRegistrar`

## イベント監視（Observation）
- 1秒行（`*_1s_rows`）: ソースの秒ごとの観測ストリーム。
- rows_last（`*_1s_rows_last`）: 直近1件の Pull 用 TABLE（最新/存在チェック、バックフィルのアンカー）。
- Live（`*_live` TABLE）: 連続化（Continuation）後の最終行。アプリ側の主な購読対象。
- 運用上の基本
  - 初期確認: `SHOW STREAMS;` / `SHOW TABLES;` / `DESCRIBE ...` / `SELECT ... EMIT CHANGES LIMIT 1;`
  - rows_last の Pull で最新1件/存在を確認してからライブ購読へ移行。

詳説: [Observation-Events](Observation-Events)

## Lag 監視とリソース調整
- 目的: lag（取り込み遅延）を定量化し、CPU/メモリ（ないしはレプリカ/Pod数/スレッド）配分の根拠にする。
- 推奨監視ポイント:
  - Hub 行監視イベント（RowMonitorEvent）の `RecordTimestampUtc` と現在時刻の差分
  - Kafka consumer group lag（外部コマンド: `kafka-consumer-groups.sh --describe`）

例（擬似コード: RowMonitor 経由で per-key lag を収集）
```csharp
// 注: 現行 OSS では RowMonitor 購読は内部 IF。将来公開 IF を検討中。
using var sub = ctx.SubscribeRowsMonitor("<base>_1s_rows", async evt =>
{
    var lag = DateTimeOffset.UtcNow - evt.RecordTimestampUtc;
    metrics.Record(evt.KeyParts, lag);
    if (lag > TimeSpan.FromSeconds(5))
        logger.LogWarning("Lag high: {Lag}s key={Key}", lag.TotalSeconds, evt.KeyParts);
});
```

スケール判断の目安
- 平均 lag が N 秒を越える状態が連続 → CPU の上限/要求や Pod レプリカを増やす
- メモリ使用率が高止まり → RocksDB state.dir の IO/容量と合わせて Pod メモリ割り当てを増やす

外部計測の併用
- `kafka-consumer-groups.sh --describe --group <g>` で group lag を確認
- ksqlDB `SHOW QUERIES;` とログで永続クエリ RUNNING 状態・再起動を確認

## Streamiz/Kafka の監視
- Streamiz（Kafka Streams.NET）
  - スレッド/タスク状態、リバランス、未処理例外の検出をログ/メトリクスに反映
  - 例外時に復旧戦略（リトライ/プロセス再起動）を運用 Runbook に定義
- Kafka
  - consumer group lag, partition 偏り、ブローカー到達性・エラー率
  - トピックのパーティション/レプリケーション設定が期待値と一致するか（起動時の Ensure で整合）

## ブート時イベント IF（RowMonitorCoordinator）
- 目的: 起動時に派生エンティティ監視（Hub/rows_last 同期含む）を一括開始/停止する。
- 仕組み: `IRowMonitorCoordinator.StartForResults(results, ct)` / `StopAsync()`
  - 参照: `src/Runtime/Monitor/IRowMonitorCoordinator.cs`, `RowMonitorCoordinator.cs`
- 差し替え: `KsqlContextBuilder.WithRowMonitorCoordinator(...)` で独自 Coordinator を注入可能
- 関連 diff: `diff_ksqlcontext_refactor_20251020.md`, `diff_ksqlcontext_refactor_20251021.md`

## ランタイムイベント（統合）
- 目的: 起動・安定化・監視に関わるイベント（Streamiz、Hub/rows_last、DDL/CTAS、Schema Registry、TimeBucket 読み取り、DLQ など）を統一フォーマットで観測する。
- セットアップ（最小）
```csharp
using Ksql.Linq.Events;
RuntimeEventBus.SetSink(new ConsoleSink());
public sealed class ConsoleSink : IRuntimeEventSink
{
  public Task PublishAsync(RuntimeEvent e, CancellationToken ct = default)
    => Console.Out.WriteLineAsync($"[{e.TimestampUtc:O}] {e.Name}:{e.Phase} entity={e.Entity} topic={e.Topic} app={e.AppId} state={e.State} ok={e.Success} msg={e.Message}");
}
```
- 代表イベント
  - `streamiz.state {running|error|not_running}` / `streamiz.wait {timeout}`
  - `hub.consumer.leader {elected|lost}`
  - `rows_last.ready {exists|done|fail}`（`*_1s_rows_last` の CTAS/存在）
  - `ddl.simple.{retry|fail}`（単純 CREATE のリトライ/失敗）
  - `query.run {start|done|timeout}`（CTAS/CSAS の実行）
  - `schema.register {done|fail}`（SR 登録）
  - `timebucket.read {fallback|timeout}`（キャッシュ失敗による Pull など）
  - `dlq.enqueue {handler_error|enumerator_error}`
- パターン
  - rows_last の ready 待ち → ライブ購読へ移行
  - Streamiz RUNNING の確認 → StateStore 参照開始
- フィールド要約: `Name`, `Phase`, `Entity/Topic/Timeframe/Role`, `SqlPreview/QueryId`, `AppId/State`, `Success/Message/Exception`, `TimestampUtc`

## 監視タイミング（起動シーケンス対応）
- フェーズ0（モデル確立）
  - 監視対象なし（任意でアプリ初期ログのみ）
- フェーズ1（スキーマ登録）
  - `schema.register {done|fail}`（key/value スキーマ登録の成否）
- フェーズ2（シンプルエンティティ DDL）
  - `ddl.simple.{retry|fail}`（CREATE STREAM/TABLE のリトライ・失敗）
- フェーズ3（クエリ定義エンティティ DDL）
  - `query.run {start|done|timeout}`（CTAS/CSAS の開始・完了・待機タイムアウト）
  - 直後に `streamiz.state {running}` へ到達することを期待（未到達は `streamiz.wait {timeout}`/`streamiz.state {not_running|error}` を観測）
- 伴走（rows_last の整備）
  - `rows_last.ready {exists|done|fail}`（`*_1s_rows_last` の存在・作成・失敗）
- RowMonitor 起動と割当て（Hub/行ストリーム）
  - `hub.consumer.leader {elected|lost}`（行監視のリーダー／喪失）
  - `consumer.assignment {assigned|revoked}`（パーティション割当ての変化）
- 稼働後（読取・バックフィル）
  - `timebucket.read {fallback|timeout}`（キャッシュ未反映時の Pull へのフォールバック・待機タイムアウト）
  - エラー処理系: `dlq.enqueue {handler_error|enumerator_error}`

例: 代表的な起動時系列（簡略）
- schema.register → ddl.simple → query.run(start) → query.run(done) → streamiz.state(running)
- rows_last.ready(exists|done) を確認後、ライブ購読・バックフィルへ移行

## DDL のみ確認（Schema Registry なし）
目的: スキーマ登録を行わず、DDL（KSQL）だけを確認/検証したい場合の選択肢。

- 方式A（ksqlDB だけで検証）
  - SR 接続は行わず、ksqlDB に対して `SHOW/DESCRIBE`、必要なら `CREATE ...` を対話的に実行。
  - 代表コマンド:
    - `SHOW STREAMS;` / `SHOW TABLES;`
    - `DESCRIBE <BASE>_1S_ROWS;` / `DESCRIBE <BASE>_<TF>_LIVE;`
    - `CREATE TABLE <BASE>_1S_ROWS_LAST AS SELECT ... FROM <BASE>_1S_ROWS GROUP BY ...;`

- 方式B（アプリで SR 登録をスキップして DDL 生成のみ）
  - Context を継承し、SR 登録をスキップ（DDL 自動実行も抑止）。
    ```csharp
    public class AppContext : KsqlContext
    {
        protected override bool SkipSchemaRegistration => true; // SR登録と連動DDLをスキップ
        public AppContext(IConfiguration cfg, ILoggerFactory? lf = null) : base(cfg, lf) { }
    }
    ```
  - オプション例（SR クライアントはダミーでも必須。登録は行わない）
    ```csharp
    var options = new KsqlContextOptions()
        .UseSchemaRegistry(new SchemaRegistryConfig { Url = "http://unused" })
        .ConfigureValidation(autoRegister: false, failOnErrors: false);
    ```
  - DDL 文字列のプレビュー（生成のみ）
    ```csharp
    // simple entity の CREATE STREAM/TABLE を生成
    var gen = new Ksql.Linq.Query.Pipeline.DDLQueryGenerator();
    var model = ctx.ModelRegistry.Get(typeof(BasicMessage)); // 例
    var provider = new EntityModelDdlAdapter(model);
    var ddl = model.StreamTableType == StreamTableType.Table
        ? gen.GenerateCreateTable(provider)
        : gen.GenerateCreateStream(provider);
    Console.WriteLine(ddl);

    // クエリ定義エンティティ（CTAS/INSERT）の生成
    var ddl2 = KsqlCreateStatementBuilder.Build(
        model.GetTopicName(), model.QueryModel!, model.KeySchemaFullName, model.ValueSchemaFullName,
        t => ctx.ResolveTopicName(t));
    Console.WriteLine(ddl2);
    ```
  - 備考
    - この構成では SR 登録/検証を行わず、DDL 実行も手動です（生成文字列を確認してから必要に応じて発行）。
    - Context の検証ロジック上、SR クライアントのインスタンス自体は必要です（ダミー URL で可）。

## 関連
- アプリ最初の運用手順: [Ksql-First-Operations](Ksql-First-Operations)
- 観測/監視: [Observation-Events](Observation-Events)
- 設定: [Appsettings](Appsettings), [Configuration-Reference](Configuration-Reference)
