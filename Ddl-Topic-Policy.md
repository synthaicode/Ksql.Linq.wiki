1行サマリ: Kafkaトピックは「存在しなければ作成（create-if-missing）」、ksqlDBオブジェクトは用途別に「CREATE or CREATE OR REPLACE」。

目的
- 再デプロイや再起動時に安全・安定に初期化するための作成ポリシーを明確化します。

Kafka トピックの作成（create-if-missing）
- 方式: AdminClient でメタデータを確認し、無ければ作成。
- 設定反映: `KsqlDsl:Topics.<name>.Creation.{ NumPartitions, ReplicationFactor, Configs }` を適用。
- RF調整: ブローカ数を超える `ReplicationFactor` を検出した場合は 1 に丸めてリトライ。
- .pub/.int: 構造はベース名の `Creation` を継承（派生側に `Creation` は書けない）。
  
- 実装根拠: `Infrastructure/Admin/KafkaAdminService.{EnsureTopicExistsAsync,CreateDbTopicAsync,FindCreation}`。

ksqlDB オブジェクトのDDL
- Live系（時間枠の最終公開サーフェス）
  - ポリシー: `CREATE OR REPLACE TABLE ... EMIT CHANGES`（既存時も置換して安全に更新）
  - 根拠: `DerivedTumblingPipeline` の Live 役割で `CREATE OR REPLACE` に書き換え。
- 1秒行ストリーム（`*_1s_rows` 等、派生用の行ストリーム）
  - ポリシー: `CREATE STREAM ...`（初回作成）。再実行時は既存ならスキップ/計画側で重複を避ける前提。
- 単純エンティティ（View/ToQueryを伴わない基本のSTREAM/TABLE）
  - ポリシー: `CREATE STREAM` / `CREATE TABLE`（初回作成 + リトライ）。
  - リトライ: ksqlDBのウォームアップを考慮して指数バックオフで再試行。
- 備考
  - 「完全なDROP&再作成」が必要な場合は、手動で `DROP <STREAM|TABLE>` 後に再初期化。
  - 内部トピック（repartition/changelog）は存在確認後、必要に応じ `create-if-missing` で補助作成。

運用の指針
- 冪等性の確保: Live系は `CREATE OR REPLACE` で再初期化に強い。その他は「存在チェック→作成」で実質的に冪等運用。
- 先にConsumerを起動: `AutoOffsetReset=Earliest` を使い、監視を先に開始してから投入すると取りこぼしに強い。
- 設定はベース名で: ベースは `<base>_<tf>` を推奨（例: `bar_1m`）。これで `<base>_<tf>_live` など同系列に波及します。特定トピックだけ変更したい場合は完全名（例: `bar_1m_live`）で上書きします。

例（波及と上書き）
```json
"KsqlDsl": {
  "Topics": {
    "bar_1m": {                  // ベース（系列に波及）
      "Creation": { "NumPartitions": 3, "Configs": { "retention.ms": "3600000" } }
    },
    "bar_1m_live": {             // ライブだけ個別上書き
      "Creation": { "NumPartitions": 2 }
    }
  }
}
```

運用方針（更新）
- 安定運用を優先し、ksqlDB の DDL は `CREATE` / `CREATE IF NOT EXISTS` を基本とします。
- `CREATE OR REPLACE` は使用しません。スキーマやロジックの変更が必要な場合は、計画停止のうえ `DROP <STREAM|TABLE>` → `CREATE ...` の手順を採用します。
