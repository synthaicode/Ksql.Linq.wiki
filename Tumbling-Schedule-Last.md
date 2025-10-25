目的: MarketSchedule（取引スケジュール）と rows_last（最新1秒行）の役割と注意点をまとめます。

## MarketSchedule と TimeFrame
- 役割: 営業時間内のみ集計したい場合に、イベントとスケジュールを結合して時間帯を制約する。
- 定義例: `TimeFrame<MarketSchedule>(join 条件, dayKey: s => s.MarketDate)`
  - join 条件の例: `r.Broker == s.Broker && r.Symbol == s.Symbol && s.OpenTimeUtc <= r.TimestampUtc && r.TimestampUtc < s.CloseTimeUtc`
  - dayKey: 集計日（市場日）をキー化。UTC 日と異なる場合はここで正規化する。
- 境界の考え方:
  - `OpenTimeUtc/CloseTimeUtc` の半開区間で扱い、Close ちょうどは翌スロットへ。
  - `1d` は通常 UTC 起点。市場日に合わせたい場合は TimeFrame で日境界を与えた上で、`1d` は「上位集計」として扱う。
- Continuation との関係:
  - `continuation: true` の場合、スケジュール内の欠損は前回 Close を carry-forward（繰り越し）。休場や時間外には carry-forward しない。

## rows_last（最新1秒行）
- 目的: 1秒粒度の生行から「最新のみ」を参照したい用途向けの補助テーブル。
- 典型 DDL（概念）:
  - `CREATE TABLE <base>_1s_rows_last AS SELECT LATEST_BY_OFFSET(*) FROM <base>_1s_rows GROUP BY keys;`
- 利用場面:
  - 「いまの値」を確認（UI/監視）、またはベース再計算の初期値として参照。
- 注意:
  - compact（cleanup.policy）を使うと最新のみ保持に向くが、用途に応じて delete との組合せを検討。
  - 1秒 rows 自体の保持は短く（5〜30分）し、長期はベース系列で保持。

関連: [Tumbling-Overview](Tumbling-Overview), [Tumbling-Topics-Config](Tumbling-Topics-Config)

