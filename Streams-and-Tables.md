## 概要 — Stream / Table の役割

Ksql.Linq では POCO に `[KsqlTable]` 属性を付与することで、Kafka Stream（逐次イベント）または Kafka Table（最新状態）として扱うことができます。

- Stream: イベント単位で処理（リアルタイム分析・ストリーム連鎖）
- Table: 最新状態を保持（変更履歴は RocksDB にマテリアライズ）

要点: Stream は「時系列」、Table は「状態」。Ksql.Linq は両者を型安全に表現します。

### 位置づけ（なぜ必要か）
POCO クラスの定義だけで Stream/Table を区別できます。Stream → Table の変換（集約／更新）も LINQ で表現可能です。本ページは「使い分け」と「ビュー定義（ToQuery）」を中心に解説します。全体像は [Overview](Overview) を参照してください。

## 基本構文と定義
- Stream: `CREATE STREAM ...`
- Table: `CREATE TABLE ...`
- View（ToQuery）: `CREATE STREAM/TABLE AS SELECT ...`

コード例（POCOベース）
```csharp
[KsqlTable("account_balance")]
public class AccountBalance
{
    [KsqlKey] public string AccountId { get; set; } = string.Empty;
    public decimal Balance { get; set; }
}
```

## ビュー定義（ToQuery）
```csharp
context.AccountBalance
    .ToQuery(q => from a in q
                  where a.Balance > 0
                  select new { a.AccountId, a.Balance });
```
ToQuery は LINQ 式を KSQL に変換します。Join／GroupBy／Windowing をサポートし、定義は CSAS/CTAS として発行されます。

## 時間窓と命名（詳細は [Tumbling](Tumbling)）
時間窓の集計や運用は Tumbling で詳説します。ここでは命名の要点のみを示します。
- 1秒ストリーム: `<base>_1s_rows`
- ライブストリーム: `<base>_1m_live`, `<base>_5m_live`
- ベース識別子: `<base>`（派生元）

ヒント: ライブ層（`_live`）は `_rows` 層の派生で、RocksDB マテリアライズ後の安定化済みデータとして扱います。

## 運用と参照
- [Ksql-First-Operations](Ksql-First-Operations)
- [Ddl-Topic-Policy](Ddl-Topic-Policy)
- [Tumbling](Tumbling)
- [Appsettings](Appsettings)

## サンプルコード
- フィルタ（LINQ）: `/examples/query-filter/Program.cs`
- ビュー定義（ToQuery）: `/examples/view-toquery/Program.cs`（補足：DEPRECATED.md）
- ウィンドウ集約: `/examples/windowing/README.md`
- ライブ層消費: `/examples/bar-1m-live-consumer/Program.cs`



