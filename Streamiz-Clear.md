# Streamiz ステート（RocksDB）クリアと再ウォーム手順

目的: 開発/検証などの安全な環境で、必要に応じて Streamiz のテーブル状態（RocksDB）をクリアし、Pull/一覧取得で再ウォームするためのガイドです。

## できること
- タンブリング系（例: 1m/5m/15m/60m/1d/7d）のテーブルを対象に、RocksDB をクリアして再ウォームできます。
- `TimeBucket.ToListAsync` などの読み出しで RocksDB が必要分だけ再構築（再ウォーム）されます。
- Hub（`*_1s_rows`）や `rows_last`（`*_1s_rows_last`）は必要に応じて対象に含められます（通常は除外で問題ありません）。

## 基本 API（推奨）
- `KsqlContext.ClearStreamizState(deleteStateDirs = false)`
  - 全体を対象に論理クリアを実行します。
  - `deleteStateDirs` を `true` にするとローカルの RocksDB ディレクトリを物理削除します（CI などのクリーン環境向け、通常は `false` 推奨）。

## 詳細 API（対象を絞る場合）
- `ClearStreamizStateFor<TBase>(frames, includeHub, includeRowsLast, deleteStateDirs, dryRun, ct)`
- `ClearStreamizStateByTopics(topics, deleteStateDirs, dryRun, ct)`

主なオプション:
- `frames`: `"1m","5m","15m","60m","1d","7d"` など対象フレーム。
- `includeHub`: `*_1s_rows`（1秒行リスト）も対象に含める場合は `true`。
- `includeRowsLast`: `*_1s_rows_last`（最終行のスナップショット）も含める場合は `true`（通常は不要）。
- `deleteStateDirs`: ローカル RocksDB を物理削除するか（既定 `false`）。
- `dryRun`: 対象やサイズの一覧のみを表示し実削除しない場合に `true`。

## 手順（安全に実行）
1) 一時停止/単独起動
   - 本番外の環境で、競合書き込みが発生しないよう一時的にアプリを単独起動か停止します。
2) クリアを実行
```csharp
await using var ctx = /* Build context */;
ctx.ClearStreamizState(deleteStateDirs: false);
```
3) 再ウォームと確認
   - 観測イベントで `RUNNING`（例: `streamiz.state: running`）を確認します。
   - Pull や `ToListAsync` で 1 件以上取得できることを確認します（`LIMIT 1` や `COUNT` など）。
   - ローカルの RocksDB（StateDir）のサイズが想定どおりに下がっていることを確認します。

## 検証チェックリスト
- 対象トピック/テーブルが `RUNNING` 状態に遷移している。
- Pull/API でデータが取得できる（例: 1 件以上）。
- StateDir（RocksDB）サイズがクリア後に適正化されている。

## 注意事項
- Streamiz 自体の保持期間（retention）設定は本手順では用いません。明示的なクリアと再ウォームで整えます。
- クリアは影響が大きいため、最小限の起動コードで実行するか、メンテナンス時間帯に実施してください。
- `rows_last` は派生テーブルのため、多くのケースで対象外のままで問題ありません。

## 関連
- 観測イベントと監視: [Observation-Events](Observation-Events)、[Operations-Startup-and-Monitoring](Operations-Startup-and-Monitoring)
- Pull API の例（再ウォーム確認に有用）:
```csharp
var n = await ctx.PullCountAsync("bar_1m_live", "Broker='B1' AND Symbol='S1'");
var rows = await ctx.PullRowsAsync("bar_1s_rows_last", "Broker='B1' AND Symbol='S1'", limit: 5);
```

> 出典: `docs/usage/streamiz-clear.md`
