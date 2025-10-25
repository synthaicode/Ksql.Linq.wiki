# Operations-Startup-and-Monitoring（Index）

目的: 起動手順（How to）、観測イベント（Observation）、Lag 監視/調整を役割ごとに分割し、全体像と導線を明確にするためのハブページです。

## 推奨の読み進め方
- 起動手順（How to）: [Operations-Startup](Operations-Startup)
- 観測イベントと監視: [Observation-Events](Observation-Events)
- Lag 監視とチューニング: [Lag-Monitoring-and-Tuning](Lag-Monitoring-and-Tuning)

## 背景（従来構成の問題）
- 層が混在していた
  - 「起動シーケンス」は手順的（How to）
  - 「イベント監視」「Lag監視」は概念＋実装＋運用Tipsが混在（目的層と実装層が一体）
- 導線が細い
  - ページ内リンク（Observation-Events）はあるが、全体階層が分かりづらい
  - 「運用手順 → 監視設定 → 調整方針」の流れが見えにくい
- コード断片の位置が中途半端
  - RowMonitor など重要な Tips は参照性を高めるため専用ページへ分離

## このページの役割
- 3つのページ（起動/観測/Lag調整）を束ねる統合インデックス
- 各ページから相互に関連リンクを張り、往復できる導線を確保
