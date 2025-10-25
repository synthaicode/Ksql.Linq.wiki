Ksql.Linq Wiki へようこそ

Ksql.Linq は、**「データストリームを .NET の文脈で自然に扱う」**ことを目的として開発された OSS です。
Kafka/ksqlDB の宣言的なクエリ操作を C# の LINQ スタイルで記述できるようにし、開発者が既存のオブジェクトモデル（POCO）とストリーム処理を一貫した型安全設計のもとで統合できます。

このライブラリは、ksqlDB の SQL 構文を LINQ 構文へ写像することで、スキーマ定義・ビュー生成（CSAS/CTAS）・ウィンドウ集計・DLQ 処理などを C# コード内で表現可能にします。
Avro/Schema Registry を基盤としたスキーマ運用と、メッセージング／再試行／DLQ モデルを備え、Kafka 開発におけるスキーマ管理・再現性・安全性を高い次元で両立します。

**このOSSの特徴**
- Avro 形式と Schema Registry による型安全なスキーマ運用
- LINQ ベースの DSL で変換処理・ビュー（CSAS/CTAS）を宣言的に記述
- POCO ベースでの送受信（AddAsync/ForEachAsync）の統一 API
- CTAS/CSAS による永続ビュー定義（ToQuery）と Push/Pull の併用
- Tumbling（時間足）サポートと ライブ/ベース/1s 行の運用規約

- 概要: この OSS が Kafka/Schema Registry/ksqlDB をどう使うか → `Overview`
- メッセージングとPOCO: Key/Value と POCO の関係 → `Messaging-Model`
- 送信と受信・DLQ: 送受信の基本と DLQ → `Produce-Consume-and-DLQ`
- POCO 属性: 各属性の役割と使い方 → `POCO-Attributes`
- Stream と Table: 使い分けとルール → `Streams-and-Tables`
- 受信時のルール: 冪等性・コミット・再試行 → `Consumption-Rules`
- appsettings.json: 設定スキーマと例 → `Appsettings`

関連ドキュメントは元リポジトリの `docs/` 以下にあります（詳細リンクは各ページ内）。

**ページ**
- [Overview](Overview)
- [Messaging-Model](Messaging-Model)
- [Produce-Consume-and-DLQ](Produce-Consume-and-DLQ)
- [POCO-Attributes](POCO-Attributes)
- [Mapping-General](Mapping-General)
- [Streams-and-Tables](Streams-and-Tables)
- [Consumption-Rules](Consumption-Rules)
- [Appsettings](Appsettings)
- [Examples（サンプル参照）](Examples)
- [Tumbling（時間足）](Tumbling)
- [KSQL の API 対応](KSQL-API)
- [Sequence and Observation](Sequence-and-Observation)

**参照を取り込んだドキュメント（全文）**
- [Architecture-Overview](Architecture-Overview)
- [API-Reference](API-Reference)
- [Configuration-Reference](Configuration-Reference)
- [Kafka-Ksql-Linq-User-Guide](Kafka-Ksql-Linq-User-Guide)
- [Appsettings-Kafka](Appsettings-Kafka)
- [Constraints-Decimal](Constraints-Decimal)
- [Ddl-Topic-Policy](Ddl-Topic-Policy)
- [Schema-Registry-Policy](Schema-Registry-Policy)
- [Observation-Events](Observation-Events)
- [Ksql-First-Operations](Ksql-First-Operations)
- [Function-Support](Function-Support)

左のサイドバーから各ページへ移動してください。

