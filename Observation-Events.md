目的: 観測（Observation）の要点をまとめます。Hub の機能を内包しており、lag の観測とリソース配分判断、起動時の監視頻度制御にも利用します。

## 1秒サマリ
- 観測は `*_1s_rows`（行ストリーム）/`*_1s_rows_last`（最新TABLE）と、ライブの `*_live` TABLE を用いる。
- 事前の DDL 準備は基本不要（不足時は自動で create-if-missing される）。

## 観測の構成
- 1秒行ストリーム（`*_1s_rows`）: ソースとなる毎秒の行。最小粒度の観測点。
- rows_last（`*_1s_rows_last`）: 直近1件を保持する TABLE。Pull で最新/存在チェックに使う。
- ライブ（`*_live` TABLE）: 連続化（Continuation）後の確定行。アプリ側は主にここを購読する。

代表コード（1m Live 監視）
- DSL 例: `Tumbling` の POCO 定義、`ForEachAsync`、`WaitForEntityReadyAsync` などを用いる。

## rows_last の使いどころ
- 起動直後の Fill の基点（最新バケット/存在チェック）。
- 既存データの有無を判定して二重生成を避ける（idempotent）。
- Pull クエリで 1 件取得できることを確認してからライブ購読へ移行。

## 行監視の起動制御とブート時イベント IF
- 生成: `KsqlContext.SchemaRegistration` が `*_1s_rows` と `*_1s_rows_last` を create-if-missing で整備。
- 起動/停止: `IRowMonitorCoordinator` が監視のライフサイクルを調停（`StartForResults(results, ct)`/`StopAsync()`）。
- ブート時イベント IF: OSS では RowMonitorCoordinator を導入し、派生エンティティの監視を起動時に一括開始可能。
  - 差し替え: `KsqlContextBuilder.WithRowMonitorCoordinator(...)` で独自 Coordinator を注入可能。
  - 監視イベントは `RowMonitorEvent`（内部 IF）で購読し、lag/滞留・グレース遅延などを把握。
  - 参照: diff_ksqlcontext_refactor_20251020.md / diff_ksqlcontext_refactor_20251021.md
  - イベント一覧と実用例: [Operations-Startup-and-Monitoring](Operations-Startup-and-Monitoring) の「ランタイムイベント」を参照。

## Hub 内包と遅延（lag）観測
- Observation は Hub（行ストリームの橋渡し）機能を内包。コンシューマ lag を観測し、CPU/メモリ/レプリカ数の配分判断に活用できる。
- 防御的実装: 古いイベント（時系列逆転）はハブ側で検出してドロップ（参考: diff_hub_monotonic_guard_20251019.md）。

## Streamiz/Kafka の監視対象化
- Streamiz（Kafka Streams.NET）
  - スレッド/タスク状態、リバランス、未処理例外を監視し、ログ/メトリクスに反映。
  - 例外時の復旧方針（リトライ/再起動）を運用 Runbook に定義。
- Kafka
  - Consumer group lag、パーティション偏り、ブローカー到達性/エラー率を定期観測。
  - トピックのパーティション/レプリケーション設定が期待と一致するか（起動時 Ensure で整合）。

## 関連
- Operations（起動/監視の全体像）: [Operations-Startup-and-Monitoring](Operations-Startup-and-Monitoring)
- DDL の方針: [Ddl-Topic-Policy](Ddl-Topic-Policy)
- Tumbling 総合: [Tumbling-Overview](Tumbling-Overview)
