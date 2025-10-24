## Kafka Messaging と POCO の関係

- Ksql.Linq は POCO から Kafka の Key/Value スキーマを自動導出し、シリアライズ/デシリアライズを管理します。

## 目次
- はじめに（位置づけ）
- 設計ポイント
- 属性（抜粋）
- コード例
- 参照・関連

### はじめに（位置づけ）
- アプリは DSL/POCO を起点に、ksqlDB へ DDL を適用し、Kafka に入出力します。
- 本ページは「送受信と POCO 設計」にフォーカスします。全体像は [Overview](Overview) と [Sequence-and-Observation](Sequence-and-Observation) を参照。

### 設計ポイント
- POCO は業務データを素直に表現（ビジネス寄りの純粋な DTO）。
- Key の決定は DTO のプロパティ順序と属性で制御（複合キー順序の整合性を検証）。
- 送信時は DTO → Key/Value に自動分割して Avro で送信。受信時は Key/Value → DTO を復元。

### 属性（抜粋）
（詳細は「POCO-Attributes」を参照）
- `[KsqlTopic]`: Kafka トピック名紐付け。
- `[KsqlKey]`: 複合キーの順序を指定。
- `[KsqlTimestamp]`: イベントタイムを明示（Avro/ksqlDB 互換）。
- `[KsqlTable]`: テーブルとして扱う（デフォルトはストリーム）。

### コード例（抜粋）
```csharp
using Ksql.Linq.Core.Attributes;

[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  [KsqlKey] public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}
```

### 参照・関連
- POCO/Key/Value ポリシー: `docs/architecture_overview.md`
- 入門とサンプル: `docs/kafka_ksql_linq_user_guide.md`

**関連**
- 送受信の詳細: [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)
- 設定（Producer/Consumer/Topics）: [Appsettings](Appsettings)

**共有 POCO プロジェクト（スキーマの一元管理）**
- 背景: ksqlDB は実行環境からスキーマを逆引きできないため、コード側で安定した定義が必要。
- 運用方針: 個々のプログラム内で POCO を変更しない。POCO を集約した共有プロジェクトを作成し、全アプリがそれを参照。
- メリット: スキーマ互換性（Schema Registry）の維持、DDL 変更の抑制、テスト/検証の一貫性、障害時の切り戻し容易化。
- 実務ヒント: 共有 POCO のバージョニング（SemVer 目安）と互換性ルール（後方互換を原則）をチーム規約として明文化。

**サンプル参照（ローカルパス）**
- 属性指定の実例: `C:\dev\Ksql.Linq\examples\schema-attributes\Program.cs`
- ヘッダ/メタの扱い: `C:\dev\Ksql.Linq\examples\headers-meta\Program.cs`
- 最小の送受信（POCO 利用）: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`
