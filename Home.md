Ksql.Linq Wiki へようこそ

Ksql.Linq は、**「データストリームを .NET の文脈で自然に扱う」**ことを目的として開発された OSS です。
Kafka/ksqlDB の宣言的なクエリ操作を C# の LINQ スタイルで記述できるようにし、開発者が既存のオブジェクトモデル（POCO）とストリーム処理を一貫した型安全設計のもとで統合できます。

このライブラリは、ksqlDB の SQL 構文を LINQ 構文へ写像することで、スキーマ定義・ビュー生成（CSAS/CTAS）・ウィンドウ集計・DLQ 処理などを C# コード内で表現可能にします。
Avro/Schema Registry を基盤としたスキーマ運用と、メッセージング／再試行／DLQ モデルを備え、Kafka 開発におけるスキーマ管理・再現性・安全性を高い次元で両立します。

このOSSの特徴
- Avro 形式と Schema Registry による型安全なスキーマ運用
- LINQ ベースの DSL で変換処理・ビュー（CSAS/CTAS）を宣言的に記述
- POCO ベースでの送受信（AddAsync/ForEachAsync）の統一 API
- CTAS/CSAS による永続ビュー定義（ToQuery）と Push/Pull の併用
- Tumbling（時間足）サポートと ライブ/ベース/1s 行の運用規約

左のサイドバーから各ページへ移動してください。
