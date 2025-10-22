1行サマリ: 観測は `*_1s_rows`/`*_1s_rows_last` と専用コンシューマで行い、DDLや集計は壊さない。

観測の基本
- 1秒行ストリーム（`*_1s_rows`）は派生の材料。直接観測は最小限に留める。
- 最新行TABLE（`*_1s_rows_last`）は Pull に最適。存在/最新の簡易確認に使う。
- ライブ公開（`*_live` TABLE）は最終出力。利用者はここを監視する。

最小コード例（1m Live 監視）
- `docs/wiki/bar-1m-live-consume.md` を参照（POCO定義、ForEachAsync、WaitForEntityReadyAsync）。

rows_last の使いどころ
- 起動時 Fill の基準（最新バケット取得/存在判定）。
- 重複送出の抑止（存在チェックで idempotent）。
- Pull の簡易ヘルスチェック（1件取得できるか）。

行監視の責務分離
- 生成: `KsqlContext.SchemaRegistration` が `*_1s_rows` と伴走の `*_1s_rows_last` を create-if-missing。
- 起動/停止: `IRowMonitorCoordinator` が担い、アプリの生存期間に追随。

関連ドキュメント
- `docs/guides/rows_last_usage.md`
- `docs/diff_log/diff_1s_hub_dependency_20250914.md`
- `docs/diff_log/diff_rows_last_ctas_20251017.md`

