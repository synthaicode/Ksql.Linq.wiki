このページは API の辞書（カタログ）です。手順やチュートリアルは省き、用途別に API を引けるように整理しています。実装の流れは API-Workflow に移動しました。

- 目的（辞書の役割）: 必要な属性・API・設定キー・型・KSQL 生成の要点を最短で引けるようにする
- ワークフロー: ガイド形式は `API-Workflow` を参照 → [API-Workflow](API-Workflow)

---

## 属性
- `[KsqlTopic(name)]`: エンティティを Kafka トピックへバインド
  - 引数: `name` 必須（トピック名）
  - 追加プロパティ: `PartitionCount` 既定 1, `ReplicationFactor` 既定 1
  - 例: `[KsqlTopic("orders")]`, `[KsqlTopic("orders", PartitionCount=3, ReplicationFactor=2)]`
- `[KsqlTimestamp]`: イベント時刻のプロパティとして扱う（KSQL TIMESTAMP）
  - 対象型: `DateTime` / `DateTimeOffset`（UTC 想定）
- `[KsqlDecimal(precision, scale)]`: 小数の桁精度を指定
  - 引数: `precision` 総桁, `scale` 小数桁
  - 例: `[KsqlDecimal(18, 4)]`
  - 参考: 小数利用時の制約は [Constraints-Decimal](Constraints-Decimal)
- `[KsqlKey(order)]`: 複合キー内の順序を指定（小さい順に並ぶ）
- `[KsqlIgnore]`: スキーマとメッセージ対象から除外
- `[KsqlTable]`: エンティティをテーブルとして扱う（既定はストリーム）

## Builder API
- `KsqlContextBuilder.Create()`
- `.UseConfiguration(IConfiguration cfg)`
- `.UseSchemaRegistry(string url)`
- `.EnableLogging(ILoggerFactory lf)`
- `.BuildContext<TContext>() -> IKsqlContext`

## Fluent/LINQ API
- `ModelBuilder.Entity<T>(readOnly=false, writeOnly=false)` 型を登録
- `.ToQuery(Func<IQueryBuilder,IQueryBuilder> build)` ビュー定義
- `From<TSource>()`, `Join<TRight>(expr)`, `Where(expr)`, `Select(selector)`
- 実行時の一時フィルタ: `ctx.Set<T>().Where(...).ForEachAsync(...)`

## イベント操作
- `IKsqlContext.Set<T>() -> IEventSet<T>` 型付きセットの取得
- `IEventSet<T>.AddAsync(T entity, CancellationToken? ct=null)` 送信
- `IEventSet<T>.ForEachAsync(Func<T,Task> handler, CancellationToken? ct=null)` 消費
- 付随機能: `.OnError(...)`, `.WithRetry(...)`, `Commit(...)`（手動コミット）

## TimeBucket
- 取得: `TimeBucket.ReadAsync<T>(ctx, Period.Minutes(n), string[] keys, CancellationToken ct)`
- 書込: `TimeBucket.WriteAsync<T>(ctx, Period.Minutes(n), T row, CancellationToken ct = default)`
- 備考: 粒度は 1s/1m/5m/… 等。1s はベースストリーム（`{topic}_1s_rows`）に保持


keys フィルタの指定方法（ReadAsync/ToListAsync 共通）
- 形式: 主キーの並び順に合わせた配列（またはリスト）で指定する。
  - 例: 主キーが `[BROKER, SYMBOL]` の場合、特定銘柄は `new[] { "X", "USDJPY" }`
  - ブローカー単位での接頭一致は `new[] { "X" }`（主キーの「前方一致」フィルタ）
- 省略/空配列: フィルタなし（全キー対象）。
- 値の型: すべて文字列として渡す。数値や Guid などは文字列化して指定する。
- �S��: keys �̐�Ԃ� POCO �̊��L�[�w��ˑ����ɂ��邱�ƁB
  - ��L�[�ˑ��́u�v���p�e�B�
����ˑ��v�܂��� `[KsqlKey(order)]` �ɂ���（Architecture-Overview/Primary-key rules）�B
  - ���Ԃ��Ⴂ�����Ӗ�����Ȃ��B`[BROKER,SYMBOL]` �Ȃ� `new[]{ broker, symbol }` ����A`new[]{ symbol, broker }` �͍s�B
- �O����一致: �ʑ��t�B���^�͍左�����̐�镶����ǉ������B����/�Ō�݂݂̂̂̃w�b�_�͎w�肵�Ȃ���B
- 注意: keys は主キー列にのみ対応。時刻列（`BucketStart` など）でのフィルタは含めない。
- 同等仕様: `TimeBucket.Get<T>(ctx, period).ToListAsync(keys, ct)` も同じフィルタ仕様。
- Order: keys must follow the POCO primary-key order (property declaration order or [KsqlKey(order)]).
- Prefix rule: partial filters must be a left-to-right prefix of the key tuple; middle or suffix-only filters are not supported.
- 補助: 既定キー/トークンを束ねたい場合は `TimeBucket.Get<T>(ctx, period).WithKeys(keys).ToListAsync()` のようにスコープを利用できる.
## コアインターフェース
- `IKsqlContext`: KSQL 連携のコンテキスト
- `IEventSet<T>`: 型付き送受信 API
- `IDlqClient`: DLQ の読み取り
- `ITableCache<T>`: テーブルキャッシュ

## 設定キー（appsettings.json）
- `KsqlDsl.Common.BootstrapServers`: Kafka ブートストラップサーバー
- `KsqlDsl.SchemaRegistry.Url`: Schema Registry URL
- `KsqlDsl.KsqlDbUrl`: ksqlDB URL
- `KsqlDsl.DlqTopicName`: DLQ トピック名
- `KsqlDsl.DeserializationErrorPolicy`: デシリアライズ失敗時の方針

## DLQ レコード
```csharp
public sealed class DlqRecord
{
  public string SourceTopic { get; init; } = "";
  public string ErrorCode  { get; init; } = "";
  public string RawText    { get; init; } = "";
}
```
- 調査手順: `RawText` を確認 → 原因切り分け → `SourceTopic` で出所を特定

## KSQL 生成例
```csharp
modelBuilder.Entity<OrderView>().ToQuery(q => q
  .From<Order>()
  .Where(o => o.Amount > 0)
  .Select(o => new OrderView { Id = o.Id, Amount = o.Amount }));
```
概念的な出力:
```
CREATE STREAM OrderView AS
SELECT Id, Amount
FROM Order
WHERE Amount > 0;
```

---

関連: [API-Workflow](API-Workflow), [Appsettings](Appsettings), [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ), [Tumbling-Overview](Tumbling-Overview)
