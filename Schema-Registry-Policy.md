**概要**

 - Schema Registry 登録は Confluent 公式 SerDes と Avro 標準型で運用します。
- 用途に応じて `ISpecificRecord`（SpecificRecord）と `GenericRecord` を使い分けます。

**方針**
- シリアライザ/デシリアライザ: `Confluent.SchemaRegistry.Serdes`
  - 安定スキーマ（コード生成型）: `ISpecificRecord` を使用（SpecificAvroSerializer/Deserializer）。
  - 動的スキーマ/一時検証: `GenericRecord` を使用（GenericAvroSerializer/Deserializer）。
- Subject 命名/フルネーム:
  - DDL 側の `KEY_AVRO_SCHEMA_FULL_NAME` / `VALUE_AVRO_SCHEMA_FULL_NAME`（または RecordNameStrategy）と整合。
- Decimal の扱い:
  - Avro の `logicalType: "decimal"` を使用。precision/scale は POCO/Specific 型と一致させる。

**設定**
- `KsqlDsl:SchemaRegistry:Url` は必須。
- Producer/Consumer は対象型に応じて Specific/Generic の SerDes を選択。
- 互換性ポリシー（FORWARD/STRICT 等）は Schema Registry 側設定に従い、共有 POCO/Specific 型のバージョニングで管理。

**運用ノート**
- スキーマ ID を直接固定しない。Record 名/名前空間で解決し、互換性を満たす変更のみを許容。
- POCO/Specific とスキーマが乖離した場合は起動/送信時に検知。共有 POCO プロジェクトで修正し後方互換を維持。
- フィールド欠落はポリシー通り既定値/Optional で扱い、非互換変更はリリース計画に沿って移行。

**参考**
- diff: `diff_avro_decimal_fix_20250809.md`, `diff_avro_schema_fullname_20250901.md`, `diff_avro_missing_field_policy_20251019.md`

**チェックリスト**
- SR URL 設定済みで起動可能。
- 対象トピックに対し読み書きが成功。
- decimal/Optional の単体・統合テストが通る。
