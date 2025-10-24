## 受信時のルール

- `ForEachAsync` はハンドラ実行/コミット/エラー処理を一元化します。冪等性と再試行、オフセット制御を設計方針としてまとめます。

## 目次
- はじめに（位置づけ）
- 開始位置（AutoOffsetReset）
- コミット戦略
- エラー処理
- 冪等性
- ForEachAsync の既定値
- 参照・サンプル

### はじめに（位置づけ）
- 本ページは「受信の運用ルール」をまとめています。全体像は [Overview](Overview) と [Sequence-and-Observation](Sequence-and-Observation)。

### 開始位置（AutoOffsetReset）
- `Earliest`: 先頭から再処理（検証・再読込に有効）。
- `Latest`: 新着のみを処理（通常運用に向く）。
- 設定: `KsqlDsl:Topics.<topic>.Consumer.AutoOffsetReset` またはビルダー API。

### コミット戦略
- 既定は自動コミット（ハンドラが完了したレコードを進める）。
- 手動コミットが必要なケースでは `autoCommit: false` を選択し、処理完了の境界で明示的に制御。

### エラー処理
- `.OnError(...)` で `Skip`/`Retry`/`DLQ` を選ぶ。
- `.WithRetry(...)` で回数/間隔、`.WithRetryWhen(...)` で条件付き再試行を設定。
- DLQ を利用して原因特定と後段の再処理経路を確保（運用では監視対象）。

### 冪等性
- 再試行前提で処理を冪等に保つ（キー単位の一意更新、外部 I/O の重複防止）。
- 長時間ハンドラはタイムアウトを設けるか、段階的にコミットする。

### 参照・サンプル
- ユーザーガイド: `docs/kafka_ksql_linq_user_guide.md`
- 設定詳細: `docs/configuration_reference.md`

**関連**
- 設定（GroupId/AutoOffsetReset）: [Appsettings](Appsettings)

**サンプル参照（ローカルパス）**
- 手動コミット（offset 制御）: `C:\dev\Ksql.Linq\examples\manual-commit\Program.cs`
- エラー処理と DLQ: `C:\dev\Ksql.Linq\examples\error-handling-dlq\Program.cs`
- 条件付き再試行: `C:\dev\Ksql.Linq\examples\retry-onerror\Program.cs`
- ヘッダ/メタの参照（補助情報）: `C:\dev\Ksql.Linq\examples\headers-meta\Program.cs`

**ForEachAsync の既定値（デフォルト）**
- AutoOffsetReset: 既定は `Latest`（新着のみを読み取る）。過去から再処理する場合は `Earliest` を設定（トピック設定 `KsqlDsl:Topics.<name>.Consumer.AutoOffsetReset` またはビルダー/API で指定）。
- autoCommit: 既定は `true`。手動制御が必要な場合は `autoCommit: false` を指定し、処理境界で `Commit(...)` を呼び出す。
- リトライ: 既定では自動リトライなし。`.WithRetry(...)`/`.WithRetryWhen(...)` を明示して適用。
- タイムアウト: 既定値は環境に依存するため、必要に応じて `timeout:` パラメータや `CancellationToken` を明示して制御することを推奨。
