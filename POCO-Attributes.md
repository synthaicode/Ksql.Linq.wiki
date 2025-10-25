**POCO 属性の説明**

- エンティティ（POCO）に付与する属性で、Kafka/ksqlDB との対応を宣言的に指定します。

## 設計前提: 共有 POCO プロジェクトと変更抑制
- EF は実 DB からスキーマを逆引きできますが、ksqlDB は同等の逆引き手段がありません。
- そのため、安定した構成（スキーマ）をコード側で定義・維持する必要があります。
- 方針: 各アプリごとに POCO を改変せず、POCO を集約した共有プロジェクトを作り、全体の共有定義として参照します。
- 効用: スキーマの一元管理、Schema Registry の互換性維持、ksqlDB DDL の揺れ防止、運用時の影響範囲縮小。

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
- API リファレンス: `API-Reference`
- 精度/制約: `Constraints-Decimal`

**サンプル参照（ローカルパス）**
- 属性の実装例: `/examples\schema-attributes\Program.cs`
- 最小の POCO 送受信: `/examples\basic-produce-consume\Program.cs`
- Hello World（POCO 定義→送受信）: `/examples\hello-world\Program.cs`


