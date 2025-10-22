**POCO 属性の説明**

- エンティティ（POCO）に付与する属性で、Kafka/ksqlDB との対応を宣言的に指定します。

**主な属性**
- `[KsqlTopic(name)]`: トピック名を指定。
  - 例: `[KsqlTopic("orders")]`
  - 作成ポリシーや partition/replication は設定で制御。
- `[KsqlKey(order?)]`: Key の順序を指定（複合キー時）。
  - 例: `[KsqlKey(0)] public string Broker { get; set; }`
- `[KsqlTimestamp]`: イベントタイム。Avro/ksqlDB と互換のタイムスタンプとして扱う。
- `[KsqlDecimal(precision, scale)]`: Decimal 精度/スケールを宣言。
  - 例: `[KsqlDecimal(18, 4)] public decimal Price { get; set; }`
- `[KsqlIgnore]`: スキーマやメッセージから除外（内部計算・一時項目など）。
- `[KsqlTable]`: エンティティをテーブルとして扱う（デフォルトはストリーム）。

**最小例**
```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  [KsqlKey] public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}
```

**参考**
- API リファレンス: `docs/api_reference.md`
- 精度/制約: `docs/constraints_decimal.md`

**サンプル参照（ローカルパス）**
- 属性の実装例: `C:\dev\Ksql.Linq\examples\schema-attributes\Program.cs`
- 最小の POCO 送受信: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`
- Hello World（POCO 定義→送受信）: `C:\dev\Ksql.Linq\examples\hello-world\Program.cs`
