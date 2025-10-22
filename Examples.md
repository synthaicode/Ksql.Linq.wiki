**Examples（ローカル参照）**

- 各サンプルは `C:\dev\Ksql.Linq\examples` 以下にあります。主要ユースケースごとに入口となるパスを記します。

**入門/最小構成**
- Hello World: `C:\dev\Ksql.Linq\examples\hello-world\Program.cs`
  - 概要: POCO 定義→送信 `AddAsync`→待機→受信 `ForEachAsync`
  - 説明: `C:\dev\Ksql.Linq\examples\hello-world\README.md`
- Basic Produce/Consume: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`
  - 概要: 最小の送受信と `[KsqlTopic]` の利用
  - 説明: `C:\dev\Ksql.Linq\examples\basic-produce-consume\README.md`

**受信制御/エラー処理/DLQ**
- Manual Commit: `C:\dev\Ksql.Linq\examples\manual-commit\Program.cs`
  - 概要: `autoCommit: false` で手動コミット
  - 説明: `C:\dev\Ksql.Linq\examples\manual-commit\README.md`
- Error Handling with DLQ: `C:\dev\Ksql.Linq\examples\error-handling-dlq\Program.cs`
  - 概要: `.OnError(ErrorAction.DLQ)` + `.WithRetry(3)`、DLQ 転送
  - 説明: `C:\dev\Ksql.Linq\examples\error-handling-dlq\README.md`
- Retry OnError（条件付き再試行）: `C:\dev\Ksql.Linq\examples\retry-onerror\Program.cs`

**ビュー/クエリ/ウィンドウ**
- Query Basics: `C:\dev\Ksql.Linq\examples\query-basics\Program.cs`
- Query Filter: `C:\dev\Ksql.Linq\examples\query-filter\Program.cs`
- View ToQuery: `C:\dev\Ksql.Linq\examples\view-toquery\Program.cs`（補足: `DEPRECATED.md` 参照）
- Windowing: `C:\dev\Ksql.Linq\examples\windowing\README.md`

**タイムバケット/ライブ系**
- bar-1m-live-consumer: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`
  - モデル: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Bar1mLive.cs`
  - 説明: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\README.md`
- rows_last assignment: `C:\dev\Ksql.Linq\examples\rows-last-assignment\Program.cs`
- whenempty schedule: `C:\dev\Ksql.Linq\examples\whenempty-schedule\Program.cs`

**設定/スキーマ**
- Configuration: `C:\dev\Ksql.Linq\examples\configuration\appsettings.json`
- Configuration Mapping: `C:\dev\Ksql.Linq\examples\configuration-mapping\appsettings.json`
- Schema Attributes: `C:\dev\Ksql.Linq\examples\schema-attributes\Program.cs`

**テーブル/キャッシュ**
- Table Cache Lookup: `C:\dev\Ksql.Linq\examples\table-cache-lookup\Program.cs`

必要に応じて他の例（`advanced` や `oss-bars-verify` など）も参照してください。各プロジェクトは `dotnet run --project .` で実行できます。

