## 概要（関数サポート網羅と方針）

## 目次
- 凡例
- String / Math / Date / Aggregate / 他
- TimeBucket 読み取りの制約
- Unsupported（確定）
- 段階移行の手順
- テスト参照
- 関連
- 目的: KSQL/LINQ 翻訳のサポート状況をカテゴリ別に可視化し、物理テストへの段階移行方針を共有します。

## 凡例
- Syntax = EXPLAIN で KSQL が受理（`physicalTests/KsqlSyntax/KsqlSyntaxTests.cs`）
- Physical = TimeBucket ベースの物理スモークに移行（段階実施）
- Unsupported = 当面サポート外（Registry/Translator から除外）

## String
- OK（Syntax）: `SUBSTRING`, `REPLACE`, `CONCAT`, `INSTR`, `TRIM`, `SPLIT`, `LPAD`, `RPAD`
- Unsupported: `ToUpper`, `ToLower`（対象 KSQL に `UPPER`/`LOWER` 不在）
- Physical（段階移行）: `SUBSTRING（BrokerHead）`, `REPLACE/CONCAT/INSTR/TRIM/LPAD/RPAD`（スカラー断定へ順次追加）

## Math / 数値
- OK（Syntax）: `ROUND(x[,p])`, `FLOOR`, `CEIL`, `ABS`, `LOG`, `LOG10`, `EXP`, `POWER`, `SQRT`
- Physical（段階移行）: `ROUND(AVG,1)` から開始し順次追加

## Date / 時刻
- OK/要再確認（Syntax）: `EXTRACT(MONTH|DAY|HOUR|MINUTE ... FROM ROWTIME)` は環境差あり（`DAY/SECOND` は NG を確認）
- Unsupported: `Year`（TIMESTAMP リテラル/関数差異で失敗）
- 方針: Date 抽出は安定記法の特定後に、通るものから段階移行

## Aggregate
- 概念上は `SUM/AVG/MIN/MAX/COUNT` をサポート（Bar の OHLC/件数で物理断定済の経路あり）
- Physical: `ROUND(AVG,1)` 等、既存の Bar 集約列に重ねて断定

## Array / JSON / URL / GEO / Crypto
- 現状: Syntax 優先の確認を進め、安定したものから物理へ（本リポジトリでは優先度中）
- 方針: まず Syntax 網羅 → スカラに還元可能な形で物理へ移行

## TimeBucket 読み取りの制約（再掲）
- `TimeBucket.ReadAsync<T>` は「基底の Bar 系 × 期間」向け。任意投影（Xform）の直接読取は不可。
- 変換は Bar の列として持たせ、`ReadAsync<Bar>` で取得して断定する。

## Unsupported（確定）
- `ToUpper/ToLower/Year`（Registry/Translator/GroupBy から除外済）
- ドキュメント: `docs/usage/translations.md`（注意）／`docs/diff_log/diff_translations_unsupported_20251022.md`（差分）

## 段階移行の手順
1) Syntax で通ることを確認
2) 物理では Pull（`BAR_1M_LIVE` の件数/枠）→ TimeBucket の順で二段断定
3) 既存 Bar E2E の待機手順（起動・RUNNING・`_1s_rows` 存在）を流用

## テスト参照
- Syntax: `physicalTests/KsqlSyntax/KsqlSyntaxTests.cs`
- 物理スモーク（翻訳）: `physicalTests/OssSamples/BarTranslationsSmokeTests.cs`（Substring/Round から開始）

## 関連
- [KSQL-API](KSQL-API)
- [POCO-Attributes](POCO-Attributes)
- [Tumbling-Overview](Tumbling-Overview)
- [Sequence-and-Observation](Sequence-and-Observation)
