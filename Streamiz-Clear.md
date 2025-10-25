# Streamiz ステート（RocksDB）クリア手順

概要: 開発/検証などの安全な環境で、Streamiz のテーブル状態（RocksDB）をクリアし、Pull/一覧取得で再ウォームさせるための実務ガイド。

## 対象と前提
- 対象はタンブリング系のテーブル（例: `1m/5m/15m/60m/1d/7d`）。
- 読み出し（例: `TimeBucket.ToListAsync`/Pull）で必要分だけ RocksDB が再構築（再ウォーム）されます。
- Hub（`*_1s_rows`）や `rows_last`（`*_1s_rows_last`）は通常は対象外で問題なし。必要時のみ含めます。

## よく使う API（推奨）
- `KsqlContext.ClearStreamizState(deleteStateDirs = false)`
  - 全体に対して論理クリアを実行。
  - 物理削除が必要な場合のみ `deleteStateDirs: true`（CI/完全クリーン用途）。通常は `false` を推奨。

## 詳細 API（対象を絞る場合）
- `ClearStreamizStateFor<TBase>(frames, includeHub, includeRowsLast, deleteStateDirs, dryRun, ct)`
- `ClearStreamizStateByTopics(topics, deleteStateDirs, dryRun, ct)`

主なオプション:
- `frames`: `"1m","5m","15m","60m","1d","7d"` など対象フレーム。
- `includeHub`: `*_1s_rows` も含める場合は `true`。
- `includeRowsLast`: `*_1s_rows_last` も含める場合は `true`（通常は `false`）。
- `deleteStateDirs`: ローカル RocksDB を物理削除（既定 `false`）。
- `dryRun`: 対象とサイズのみ一覧化し削除はしない。

## 実行手順
1) 一時停止/単独起動
   - 競合書き込みを避けるため、本番外で単独起動または対象処理を一時停止。
2) クリアを実行
```csharp
await using var ctx = /* Build context */;
ctx.ClearStreamizState(deleteStateDirs: false);
```
3) 再ウォームと動作確認
   - 観測イベントで `RUNNING`（例: `streamiz.state: running`）を確認。
   - Pull / `ToListAsync` で 1 件以上取得できることを確認（`LIMIT 1` / `COUNT` など）。
   - StateDir（RocksDB）のサイズが想定どおり縮小していることを確認。

## 検証チェックリスト
- 対象トピック/テーブルが `RUNNING` に遷移している。
- Pull/API でデータが取得できる（1 件以上）。
- StateDir（RocksDB）サイズがクリア後に適正化。

## 注意事項
- Streamiz の retention 設定は用いず、明示的なクリアと再ウォームで整えます。
- 影響が大きいため、最小限の起動コードで実行するか、メンテナンス時間帯に実施。
- `rows_last` は派生テーブルのため、多くのケースで非対象で問題ありません。

## 関連と例
- 監視/観測イベント: [Observation-Events](Observation-Events)、[Operations-Startup-and-Monitoring](Operations-Startup-and-Monitoring)
- Pull API の例（再ウォーム確認に有用）:
```csharp
var n = await ctx.PullCountAsync("bar_1m_live", "Broker='B1' AND Symbol='S1'");
var rows = await ctx.PullRowsAsync("bar_1s_rows_last", "Broker='B1' AND Symbol='S1'", limit: 5);
```

> 出典: `docs/usage/streamiz-clear.md`
