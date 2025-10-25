1行サマリ: 観測は `*_1s_rows`/`*_1s_rows_last` と専用コンシューマで行い、DDLや集計は壊さない。

観測の基本
- 1秒行ストリーム（`*_1s_rows`）は派生の材料。直接観測は最小限に留める。
- 最新行TABLE（`*_1s_rows_last`）は Pull に最適。存在/最新の簡易確認に使う。
- ライブ公開（`*_live` TABLE）は最終出力。利用者はここを監視する。

最小コード例（1m Live 監視）
- `Tumbling` を参照（POCO定義、ForEachAsync、WaitForEntityReadyAsync）。

rows_last の使いどころ
- 起動時 Fill の基準（最新バケット取得/存在判定）。
- 重複送出の抑止（存在チェックで idempotent）。
- Pull の簡易ヘルスチェック（1件取得できるか）。

行監視の責務分離
- 生成: `KsqlContext.SchemaRegistration` が `*_1s_rows` と伴走の `*_1s_rows_last` を create-if-missing。
- 起動/停止: `IRowMonitorCoordinator` が担い、アプリの生存期間に追随。

関連ドキュメント
- `Observation-Events`
- `Ddl-Topic-Policy`



## ���O�̑��l�ƃ��V�[�Y����
- Hub �機能を内包する観測により、コンシューマ lag を把握し、CPU/メモリの割当て判断に用いる。
- 古いイベントはハブ側で防御的にドロップ（diff_hub_monotonic_guard_20251019.md 参照）。

## Streamiz/Kafka �̗��m
- Streamiz（Kafka Streams.NET）のスレッド状態・リバランス・例外を監視対象に含める。
- Kafka コンシューマグループの lag を定期観測し、閾値超過でリソース（Pod/プロセス、CPU/メモリ）を調整。

## �u�[�g�^�C���C�x���g IF
- OSS では IRowMonitorCoordinator を導入。起動時に派生エンティティ監視を StartForResults(results, ct) で一括開始し、StopAsync() で停止。
- KsqlContextBuilder.WithRowMonitorCoordinator(...) で差し替え/拡張可能。
- 詳細: diff_ksqlcontext_refactor_20251020.md。
- 監視頻度/対象や lag 通知ハンドラは Coordinator 側で集約する。
