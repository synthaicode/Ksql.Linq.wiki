## 概要
- POCO のデータ注釈（Data Annotations）と DSL（コード）で、Kafka/Ksql.Linq のマッピングを宣言します。
- このページは「何をどの注釈/コードで指定できるか」を俯瞰し、型マッピングや既定値もまとめます。

## 目次
- 概要 / 目次
- データ注釈（Data Annotations）
- DSL（コード）での指定
- 型マッピング（要点）
- Key/Value と POCO の関係
- タイムスタンプ（時間）
- Stream と Table
- トピック命名と上書き（appsettings）
- 既定値（Defaults）
- 制約と注意
- サンプル / 関連

## データ注釈（Data Annotations）
- `[KsqlTopic(name)]`: エンティティとトピック名の紐付け。
  - 例: `[KsqlTopic("orders")]`
- `[KsqlKey(order?)]`: Key の順序（複合キー時）を指定。
  - 例: `[KsqlKey(0)] public string Broker { get; set; }`
- `[KsqlTimestamp]`: イベントタイム（KSQL TIMESTAMP/Avro 互換）。
- `[KsqlDecimal(precision, scale)]`: Decimal の精度・スケールを宣言。
- `[KsqlIgnore]`: スキーマ/メッセージから除外。
- `[KsqlTable]`: Table として扱う（デフォルトは Stream）。

最小例
```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  [KsqlKey] public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}
```

## DSL（コード）での指定
- コンテキスト/ビルダー
  - `KsqlContextBuilder.Create().UseConfiguration(cfg).UseSchemaRegistry(url).BuildContext<T>()`
- モデル登録/ビュー宣言
  - `modelBuilder.Entity<T>()`
  - `.ToQuery(q => q.From<...>().Join<...>(...).Where(...).Select(...))`
- 受信制御/運用
  - `.WithGroupId("...")`, `.WithAutoOffsetReset(AutoOffsetReset.Latest|Earliest)`
  - `.OnError(ErrorAction.Skip|Retry|DLQ)`, `.WithRetry(...)`, `autoCommit: false`

## 型マッピング（要点）
- 代表例: `int → INTEGER`, `long → BIGINT`, `bool → BOOLEAN`, `string → VARCHAR`, `byte[] → BYTES`, `DateTime/DateTimeOffset(UTC) → TIMESTAMP`, `decimal(p,s) → DECIMAL(p,s)`。
- 詳細表は [KSQL-API](KSQL-API) とリポジトリの `docs/ksql-function-type-mapping.md` を参照。

## Key/Value と POCO の関係
- 既定: DTO のプロパティ宣言順から Key を導出（複合キー）。必要なら `[KsqlKey(order)]` で明示。
- Value は残りのプロパティから構成。Avro の Subject 名は DDL の FULL_NAME と整合させる方針。

## タイムスタンプ（時間）
- `[KsqlTimestamp]` でイベントタイム列を明示。KSQL TIMESTAMP/Avro に対応。
- Tumbling/Hopping/Session など時間窓は DSL 側で宣言（[Tumbling](Tumbling)）。

## Stream と Table
- 既定は Stream。`[KsqlTable]` で Table 化。
- Table は changelog をもとにローカル RocksDB にマテリアライズされ、`ToListAsync()` 等で高速参照（[Streams-and-Tables](Streams-and-Tables)）。

## トピック命名と上書き（appsettings）
- 命名規則（例）: `<base>_1s_rows`, `<base>_<tf>_live`, `<base>_<tf>`。
- 構成は `KsqlDsl:Topics.<name>.Creation.*` で上書き。`Consumer.GroupId/AutoOffsetReset` もトピック単位で設定可（[Appsettings](Appsettings)）。

## 既定値（Defaults）
- AutoOffsetReset: `Latest`（新着のみ）
- autoCommit: `true`
- PartitionCount: `1`（注: 実運用では増やす）
- ReplicationFactor: `1`（注: 本番ではクラスタ/可用性要件に合わせる）
- 既定動作はバージョン/環境で変わることがあるため、明示設定を推奨。

## 制約と注意
- DDL 方針は安定運用のため `CREATE/CREATE IF NOT EXISTS` を基本（`OR REPLACE` は使わない）。
- Decimal は `precision/scale` をスキーマと一致させる。Optional/欠落は互換ポリシーに従う。
- Tumbling の `continuation=true` は空足も出力に含まれる（検証方法に注意）。
- RocksDB（内部ステート）のサイズ/復元はパーティション数・保持期間に依存（[Tumbling](Tumbling)）。

## サンプル / 関連
- サンプル: `C:\dev\Ksql.Linq\examples\schema-attributes\Program.cs`, `...\basic-produce-consume\Program.cs`
- 関連: [POCO-Attributes](POCO-Attributes), [Messaging-Model](Messaging-Model), [Streams-and-Tables](Streams-and-Tables), [Tumbling](Tumbling), [KSQL-API](KSQL-API), [Appsettings](Appsettings)

