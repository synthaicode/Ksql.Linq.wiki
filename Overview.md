**概要**

- 本 OSS は Kafka/Schema Registry/ksqlDB 上に LINQ ベースの DSL を提供し、エンティティ（POCO）からストリーム/テーブル、そして KSQL の DDL/クエリ生成・実行まで一貫して扱います。
- 代表的なフロー（登録→DDL→反映待ち→運用イベント→再試行制御）を簡潔にまとめます。

**全体フロー**
- エンティティ登録: `KsqlContext` の `OnModelCreating` で `Entity<T>()` を登録。`[KsqlTopic]` 等の属性からメタデータを抽出。
- DDL 投入: モデルから KSQL（CSAS/CTAS/STREAM/TABLE）を生成し、ksqlDB に `CREATE`/`CREATE IF NOT EXISTS` を送信（安定運用方針）。
- スキーマレジストリ登録: Avro スキーマを生成し、Schema Registry に subject 単位で登録（互換性や decimal 精度は設定に従う）。
- ksqldb への反映待ち: 永続クエリや内部トピックの安定化をポーリングし、利用可能状態になるまで待機（タイムアウト/リトライ設定あり）。
- シーケンスと観測用イベント: rows_last などの観測イベントで反映状況を確認。タイムバケット系は `<base>_1s_rows` / `<base>_1m_live` のように段階的に確認。
- リトライ回数制御: ksqlDB DDL・メッセージ送受信・DLQ 読み取りそれぞれにリトライ/バックオフを設定（`.WithRetry(...)` と appsettings 参照）。

**参照**
- モデル/レイヤ構成: `docs/architecture_overview.md`
- DDL/トピック方針: `docs/wiki/ddl-topic-policy.md`
- Schema Registry 方針: `docs/wiki/schema-registry-policy.md`
- 観測イベント: `docs/wiki/observation-events.md`
- 詳細 API/設定: `docs/api_reference.md`, `docs/configuration_reference.md`
- シーケンス/観測の要点: `Sequence-and-Observation.md`

**設計前提: 共有 POCO プロジェクトと変更抑制**
- EF は実 DB からスキーマを逆引きできますが、ksqlDB は同等の逆引き手段がありません。
- そのため、安定した構成（スキーマ）をコード側で定義・維持する必要があります。
- 方針: 各アプリごとに POCO を改変せず、POCO を集約した共有プロジェクトを作り、全体の共有定義として参照します。
- 効用: スキーマの一元管理、Schema Registry の互換性維持、ksqlDB DDL の揺れ防止、運用時の影響範囲縮小。

**サンプル参照（ローカルパス）**
- エンドツーエンド最小: `C:\dev\Ksql.Linq\examples\hello-world\Program.cs`
- 最小の送受信: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`
- エラー処理と DLQ: `C:\dev\Ksql.Linq\examples\error-handling-dlq\Program.cs`
- 手動コミット: `C:\dev\Ksql.Linq\examples\manual-commit\Program.cs`
- タイムバケット/ライブ: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`
- 設定の雛形: `C:\dev\Ksql.Linq\examples\configuration\appsettings.json`

**アーキテクチャ図（README 由来）**
```mermaid
flowchart TB
    subgraph App["C# application"]
        A[LINQ / DSL invocation]
    end

    A --> B[DSL]
    B --> C[Query Builder]
    C --> D[KSQL generator]
    D -->|DDL/CSAS/CTAS| E[ksqlDB]
    E -->|Read/Write| F[(Kafka topics)]

    %% Supporting components
    subgraph Schema["Schema management"]
        SR[(Schema Registry)]
        AV[Avro serializer/deserializer]
    end

    D --> SR
    SR --- AV
    AV --- F

    %% Operations and modes
    subgraph Ops["Operational features"]
        EH[DLQ / Retry / Commit]
        MODE[Streaming mode\nPush / Pull]
    end

    E ---> EH
    E ---> MODE

    %% Cache layer
    subgraph Cache["Local cache"]
        ST[Streamiz]
        RDB[(RocksDB)]
    end
    ST --- RDB
    ST -. State store .- E
```

関連: シーケンス/観測の要点は [Sequence-and-Observation](Sequence-and-Observation)
