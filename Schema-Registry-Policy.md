1行サマリ: Schema Registry 登録は Chr.Avro.Confluent に統一し、型名ベースで安定・寛容に運用する。

目的
- POCOベースのシリアライズ/デシリアライズを安定化し、再デプロイやスキーマ差分に強くする。

基本方針
- シリアライザ/デシリアライザは Chr.Avro.Confluent の Async を使用（ISpecificRecord 依存を排除）。
- Subject は型のフルネームを採用（DDL生成は `KEY_AVRO_SCHEMA_FULL_NAME`/`VALUE_AVRO_SCHEMA_FULL_NAME` を使用）。
- decimal は Avro の `decimal logicalType` として取り扱い、`AvroDecimal` 経由で往復可能にする。
- 欠落フィールドは例外化せず無視（既定値を維持）。将来の厳格モードはオプトインで検討。
- 一時的な接続/準備遅延は指数バックオフで再試行。

設定要点（抜粋）
- `KsqlDsl:SchemaRegistry:Url` を必須設定。
- プロデューサ/コンシューマは AsyncSchemaRegistrySerializer/Deserializer を採用。

よくある論点と回答
- スキーマID固定は必要？
  - いいえ。型フルネームベースの subject 運用と互換構造で十分。DDL も FULL_NAME を参照。
- 既存スキーマとPOCOに差異がある場合？
  - 欠落は無視、既定値を維持。致命的な不整合は移行ガイドに従って POCO を寄せる。
- decimal の誤差？
  - `logicalType: decimal` を使用。変換ユーティリティで往復をテスト済み。

根拠（差分）
- `docs/diff_log/diff_confluent_serializer_unify_20250720.md`
- `docs/diff_log/diff_avro_decimal_fix_20250809.md`
- `docs/diff_log/diff_avro_schema_fullname_20250901.md`
- `docs/diff_log/diff_avro_missing_field_policy_20251019.md`

成功チェック
- SR URL を設定して起動できる。
- 既存トピックへ読み書きして例外が出ない。
- decimal の往復テストが緑。
- 欠落フィールドを含む Avro から復元して既定値が保たれる。

