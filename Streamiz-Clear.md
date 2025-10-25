# テーブルのローカル状態（RocksDB）メンテナンスとクリーンアップ

背景: Streamiz（Kafka Streams.NET）では、各テーブルごとにローカルの状態ストア（RocksDB）がアプリケーションノード上にファイルとして作成されます。運用を続けると、チェックポイントやレベル化された SST ファイル等が蓄積し、放置するとディスク使用量が肥大化します。本ページは「Streamiz 全体」ではなく「テーブルのローカル状態」を対象に、肥大化を抑えるためのメンテナンス手段を提供・整理します。

## 目的とアプローチ
- 目的: ローカルのテーブル状態（RocksDB）を安全にクリアし、必要な範囲で再ウォームして健全なサイズに保つ。
- アプローチ: 論理クリア（再構築前提）を基本とし、必要時のみ物理削除を選択。対象のスコープはフレーム/トピックで絞り込み可能。

## 提供するメンテナンス手段
- 一括クリア（推奨）: `KsqlContext.ClearStreamizState(deleteStateDirs = false)`
  - 各テーブルのローカル状態を論理的にクリア。アプリ再実行や Pull/一覧取得により必要分だけ再ウォームされます。
  - `deleteStateDirs: true` の場合はローカルの RocksDB ディレクトリを物理削除（CI/完全クリーン用途。通常運用では非推奨）。

- スコープ指定クリア（対象を絞る）:
  - `ClearStreamizStateFor<TBase>(frames, includeHub, includeRowsLast, deleteStateDirs, dryRun, ct)`
  - `ClearStreamizStateByTopics(topics, deleteStateDirs, dryRun, ct)`

主なオプション
- `frames`: `"1m","5m","15m","60m","1d","7d"` など、対象フレームを限定。
- `includeHub`: `*_1s_rows`（1 秒行リスト）を含める場合は `true`。
- `includeRowsLast`: `*_1s_rows_last`（最終スナップショット）を含める場合は `true`（通常は `false`）。
- `deleteStateDirs`: ローカル RocksDB ディレクトリを物理削除（既定 `false`）。
- `dryRun`: 対象やサイズを一覧表示のみ（削除は行わない）。

補足（命名について）
- API 名は `ClearStreamizState` ですが、実際の対象は「Streamiz 全体」ではなく「各テーブルのローカル状態ストア」です。

## 使い分けの目安
- 論理クリア（既定）: 定期メンテ、サイズ肥大、スキーマ/ロジック変更後の再構築に。
- 物理削除: CI や一度きりの完全クリーン、破損が疑われる場合など最小限の用途に限定。
- スコープ限定: 影響を抑えたい場合（例: `1m` だけ、`*_live` だけ など）。

## 実行手順（推奨フロー）
1) 一時停止/単独起動
   - 競合書き込みを避けるため、本番外の環境で単独起動または対象処理を一時停止。
2) クリアを実行
```csharp
await using var ctx = /* Build context */;
ctx.ClearStreamizState(deleteStateDirs: false);
```
3) 再ウォームと動作確認
   - 観測イベントで `RUNNING`（例: `streamiz.state: running`）を確認。
   - Pull / `ToListAsync` で 1 件以上取得できることを確認（`LIMIT 1` / `COUNT` など）。
   - StateDir（RocksDB）のディスク使用量が想定どおり縮小/安定していることを確認。

## 検証チェックリスト
- 対象トピック/テーブルが `RUNNING` に遷移。
- Pull/API でデータが取得できる（1 件以上）。
- StateDir（RocksDB）サイズがクリア後に適正化。

## 影響と注意
- 再ウォーム中は一時的に CPU/ディスク I/O が増え、Pull 応答が遅延する可能性があります。
- クリアは影響が大きいため、最小限の起動コードで実行するか、メンテナンス時間帯に実施してください。
- `rows_last` は派生テーブルのため、多くのケースで非対象のままで問題ありません。

## 関連と例
- 監視/観測イベント: [Observation-Events](Observation-Events)、[Operations-Startup-and-Monitoring](Operations-Startup-and-Monitoring)
- Pull API の例（再ウォーム確認に有用）:
```csharp
var n = await ctx.PullCountAsync("bar_1m_live", "Broker='B1' AND Symbol='S1'");
var rows = await ctx.PullRowsAsync("bar_1s_rows_last", "Broker='B1' AND Symbol='S1'", limit: 5);
```

> 出典: `docs/usage/streamiz-clear.md`
