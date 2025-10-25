## 概要
- Ksql.Linq は Kafka/Schema Registry/ksqlDB を LINQ ベースの DSL で統合し、POCO からストリーム/テーブル、KSQL の DDL/クエリ生成・実行までを一貫して扱います。

## 全体フロー
- エンティティ登録（`Entity<T>()`）
- DDL 生成と送信（`CREATE`/`CREATE IF NOT EXISTS`）
- Schema Registry への登録（Avro）
- 反映待ち（永続クエリ/内部トピックの安定化）
- 送受信（AddAsync/ForEachAsync）と観測イベントでの確認

## アーキテクチャ図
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
