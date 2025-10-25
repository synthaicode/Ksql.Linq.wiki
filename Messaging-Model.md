## 概要 — Kafka Messaging と POCO の関係

Ksql.Linq は POCO クラスを Kafka の Key/Value メッセージへ自動変換し、シリアライズ／デシリアライズを統一的に管理します。

- 送信側: POCO → Avro → Kafka
- 受信側: Kafka → Avro → POCO

目的: アプリコードからトピック構造を切り離し、型安全なメッセージ送受信を実現する。

### 位置づけ（どこで使うのか）
アプリケーションは POCO を使ってデータを表現し、そのまま ksqlDB や Kafka に投入します。本章は次の2点に焦点を当てます。
- 送受信の抽象化: DTO とトピックを自動的に対応づける
- 一貫したスキーマ管理: POCO 属性に基づき Schema Registry と整合性を保つ

（全体構造は [Overview](Overview) や [Sequence-and-Observation](Sequence-and-Observation) を参照）

### 設計方針（要点）
- POCOによる表現: ビジネス的なデータ構造を純粋な DTO として表現する
- Keyの定義: DTO のプロパティ属性で一意性を指定し、Kafka のキー整合性を確保
- 送受信ルール: DTO → Key/Value で送信し、受信時は Key/Value → DTO へ復元
- 整合性保証: Key/Value 構造と Avro スキーマの整合をビルド時に検証

### POCO 属性（抜粋）
- `[KsqlTopic]`: Kafka トピック名を指定
- `[KsqlKey]`: メッセージの Key 列を指定
- `[KsqlTimestamp]`: イベント時刻列を指定（Avro/ksqlDB 互換）
- `[KsqlTable]`: 対応するテーブル（デフォルトはストリーム）

### コード例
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

### 運用設計のポイント
- POCOを共有する理由: スキーマの更新や再デプロイ時に送受信両側の整合性を保証するため。コード生成や DDL 変更、テストデータ更新を共通化し、スキーマ破壊を防ぐ。POCO を Schema Registry や DDL 更新の基点として扱う。
- チーム運用ルール: POCO は SemVer でバージョン管理し、後方互換性（Backward Compatibility）を原則とする。変更時には DTO 構造変更・スキーマ更新・影響範囲を明示。共有 POCO プロジェクト（例: Common.Contracts）を利用して送受信間の統一を図る。

### 関連ドキュメント
- [Architecture-Overview](Architecture-Overview) — POCO/KeyValue 設計ポリシー
- [Kafka-Ksql-Linq-User-Guide](Kafka-Ksql-Linq-User-Guide) — 入門チュートリアル
- [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ) — メッセージ送受信と DLQ 運用
- [Appsettings](Appsettings) — Producer/Consumer 設定

### サンプルコード
- 属性指定の例: `/examples/schema-attributes/Program.cs`
- ヘッダ付き送信: `/examples/headers-meta/Program.cs`
- POCO利用送受信: `/examples/basic-produce-consume/Program.cs`

