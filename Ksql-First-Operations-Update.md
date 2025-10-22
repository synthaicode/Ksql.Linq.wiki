**KSQL 初期操作（DDL 方針の更新）**

- 安定運用のため、DDL には `CREATE` / `CREATE IF NOT EXISTS` を基本とし、`CREATE OR REPLACE` は使用しません。
- スキーマ/ロジック変更が必要な場合は、計画停止のうえ以下の手順を採用します。
  - `DROP <STREAM|TABLE> <name>;`
  - `CREATE <STREAM|TABLE> [IF NOT EXISTS] <name> AS SELECT ... EMIT CHANGES;`

補足
- 既存のドキュメント中の `CREATE OR REPLACE` 記述は上記ポリシーに置き換えて解釈してください。
- 代表箇所: `Ksql-First-Operations.md` の LIVE TABLE 作成例 など。

