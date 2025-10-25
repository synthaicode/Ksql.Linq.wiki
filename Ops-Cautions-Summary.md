**運用上の注意点（diff_log 抜粋まとめ）**

- DDL 方針（安定運用）
  - `CREATE` / `CREATE IF NOT EXISTS` を基本とし、`CREATE OR REPLACE` は使用しない。
  - スキーマ/ロジック変更は計画停止のうえ `DROP` → `CREATE` を採用（関連: diff_wiki_ddl_topic_policy_20251016）。

- DLQ の扱い
  - DLQ には“データ本体”を入れず、要約/メタ情報のみ（原因追跡用）。
  - 再処理は元トピックから再取得して行う（関連: diff_dlq_* シリーズ）。
  - `ForEachAsync` の最終失敗時に Commit/転送ルールを統一（diff_dlq_commit_consume_20250810）。

- 1 秒行/ライブ/ベースの分離
  - 最終確定（ベース）と速報（ライブ）を分離し、保持期間/用途を分ける。
  - `*_1s_rows` は観測/可視化用に短期保持（関連: diff_chart_recipes_20251016）。

- Window/Grace/Continuation の注意
  - `WindowStart` は PK に関わるため、`BaseUnit`/`dayKey` と整合させる（diff_windowstart_*）。
  - `grace` 長過ぎは再計算増・復元時間増に直結（diff_window_grace_*）。
  - continuation=true は空足補完。テストは件数/時間境界を固定して検証（diff_whenempty_*）。

- RocksDB/内部トピック/復元
  - RocksDB 状態は changelog から復元。内部トピック（repartition/changelog）も RF を十分に（3 推奨）。
  - 依存ライブラリ（snappy/zstd/bzip2/lz4）と OS 互換性を確認（Debian/Ubuntu 推奨）。
  - デプロイでは PVC/高速ディスク、Pod ごとの分離（StatefulSet/VolumeClaimTemplates）を検討。

- Lag と Rebalance の運用
  - 監視は Kafka の group lag（`kafka-consumer-groups.sh --describe` 等）を基準に。
  - ローリング更新時は `maxUnavailable=1` 等で連続 Rebalance を抑制、Ready 条件（DDL 反映/観測イベント確認）を厳格化。

- 検証フローの標準化
  - 起動直後は伝播待ち（Wait/Probe）を挟む。rows_last/ライブの 5 コマンドで確認（SHOW/DESCRIBE/SELECT ... EMIT CHANGES）。
  - “頭から読む”検証用グループを別に用意（AutoOffsetReset=Earliest）。

補足：本まとめは `(diff logs summarized)` の変更履歴から再編集した要点です。詳細の背景や議論は各 diff_* ドキュメントを参照してください。

---

**運用チェックリスト（実務用）**
- 設定: `BootstrapServers`/`SchemaRegistry.Url`/`KsqlDbUrl`/`DlqTopicName` を確認（Appsettings）。
- DDL: `CREATE`/`CREATE IF NOT EXISTS` の方針で適用、`OR REPLACE` は使用しない（KSQL-API, Ddl-Topic-Policy）。
- 内部トピック: repartition/changelog の生成と RF を確認（Sequence-and-Observation, Tumbling）。
- Ready: rows_last/ライブで最小出力の確認、永続クエリ RUNNING、初期処理を数件実行（Sequence-and-Observation）。
- Lag: group lag のしきい値とアラート、内部トピックも含め監視（Sequence-and-Observation）。
- DLQ: 失敗時は DLQ をスキャン、再処理は“元トピック”から（Produce-Consume-and-DLQ）。
- ストレージ: RocksDB のパス/PVC・容量・IOPS の確認（Tumbling）。

例コマンド（lag 確認）
```bash
kafka-consumer-groups.sh \
  --bootstrap-server <broker1:9092,broker2:9092> \
  --group <your-group-id> --describe
```

---

**関連ページ**
- [Appsettings](Appsettings)
- [KSQL-API](KSQL-API)
- [Ddl-Topic-Policy](Ddl-Topic-Policy)
- [Sequence-and-Observation](Sequence-and-Observation)
- [Tumbling](Tumbling)
- [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)

