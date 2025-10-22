**シーケンスと観測イベント**

- 本ページは OSS 実行時の代表的なシーケンスと、反映確認・遅延(lag)監視の要点をまとめます。

**実行シーケンス（概観）**
- アプリ起動 → `KsqlContext` 構築（設定読込・ロガー初期化）
- `OnModelCreating` → `Entity<T>()` 登録（POCO/属性からメタ構築）
- スキーマ登録（Schema Registry）
 - DDL 生成/送信（ksqlDB）: `CREATE` / `CREATE IF NOT EXISTS` / CSAS/CTAS
 - 運用方針: 安定運用のため置換系（`OR REPLACE`）は基本的に用いず、既存があれば維持し、必要時は計画的に `DROP`→`CREATE` を実施します。
- 内部トピック安定化（repartition/changelog の割当・起動）
- 送信 `AddAsync` → 配信 → 受信 `ForEachAsync`
- 観測イベントで出力の出揃いと整合を確認（rows_last 等）

```mermaid
sequenceDiagram
  participant App as Application
  participant Ctx as KsqlContext
  participant SR as Schema Registry
  participant KSQL as ksqlDB
  participant Kafka as Kafka

  App->>Ctx: Build / OnModelCreating / Entity<T>()
  Ctx->>SR: Register schemas (Avro)
  Ctx->>KSQL: Send DDL (CREATE / CREATE IF NOT EXISTS / CSAS/CTAS)
  KSQL->>Kafka: Create internal topics
  App->>Kafka: AddAsync (produce)
  App->>Kafka: ForEachAsync (consume)
  App->>App: Observe rows_last / live topics
```

注記（continuation=true の扱い）
- 継続補完が有効な場合は、入力が無い時間帯も「空足」が生成されるため件数に含まれます。検証では WindowStart/End を固定し、rows_last（または `_live`）の最新行と想定件数を突合してください。

**観測イベント（rows_last など）**
- 目的: 伝播（ksqlDB → Kafka → ランタイム取り込み）の完了を外形的に確認するための軽量イベント。
- 慣習: 1秒行 `<base>_1s_rows`、ライブ `<base>_1m_live`、確定 `<base>_1m` のように段階を分ける。
- rows_last: 「直近時点までの出力」かをプルで確認（最新/現在の区間が見える）。
- 注意: `continuation: true`（継続補完）時は空足も件数に含まれるため、想定とのズレが出ないようチェック方法を固定化。

**Ready 判定（チェックリスト）**
- ksqlDB 永続クエリが RUNNING（DDL 反映済み）
- 内部トピックの割当/生成完了（repartition/changelog 両方）
- ランタイムで少量の produce→consume が成立
- rows_last（またはライブ系）で最小の期待出力が確認できる

**遅延(lag)の観測は Kafka ベースで**
- 推奨: Kafka のコンシューマグループメトリクスで測る（アプリ内カウンタのみで判断しない）。
- 代表的な手段
  - `kafka-consumer-groups.sh --bootstrap-server ... --group <gid> --describe`
    - Partition ごとの CURRENT-OFFSET / LOG-END-OFFSET / LAG を確認
  - Kafka/Confluent の監視基盤（JMX/Exporter/Cloud Metrics）で group/partition lag を可視化
  - 内部トピック（repartition/changelog）も対象に含め、復元遅延を把握
- 運用の要点
  - グループIDを環境別に明示。Pod ロールアウト時の rebalance と lag の一時上昇を許容閾値で管理
  - しきい値（max lag / 遅延時間）とアラート設計。DLQ 転送率・処理遅延と合わせて相関を見る
  - ライブ/ベース分離時は `_live` 側の lag を優先監視し、確定値（ベース）の背圧も定期確認

**サンプル参照（ローカルパス）**
- Hello World（最小の起動・待機・受信）: `C:\dev\Ksql.Linq\examples\hello-world\Program.cs`
- Basic Produce/Consume: `C:\dev\Ksql.Linq\examples\basic-produce-consume\Program.cs`
- 1分ライブ購読: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`
- whenempty + schedule（継続補完/枠組み）: `C:\dev\Ksql.Linq\examples\whenempty-schedule\Program.cs`

**補足: continuation=true の見え方**
- 入力が空の区間でも「前回終値で埋められた足」が出力されます（空足の補完）。
- 検証時は、対象の時間境界（WindowStart/WindowEnd）と想定件数を固定し、rows_last（または `_live`）の最新行と照合します。
- スケジュール（MarketSchedule）を併用している場合、営業日境界や祝日・短縮取引により件数が変動するため、スケジュール定義と併せて評価してください（詳細は Tumbling.md）。

関連図: Tumbling のアーキテクチャ図（パイプライン全体像）→ `Tumbling.md`
**遅延(Lag) 計測コマンド例**
- Consumer group のラグを確認（本番ではこれを基準に監視）
  ```bash
  kafka-consumer-groups.sh \
    --bootstrap-server <broker1:9092,broker2:9092> \
    --group <your-group-id> \
    --describe
  # → PARTITION / CURRENT-OFFSET / LOG-END-OFFSET / LAG を確認
  ```
- 内部トピックも対象に含める（repartition/changelog の復元遅延を把握）
  - 例: `<BASE>_<TF>_LIVE` の内部 `*_repartition` / `*_changelog`
- マネージド環境ではクラウド/Exporter のメトリクスを活用（group lag, records-lag-max など）。

**参考リンク**
- 観測イベントの詳説: [Observation-Events](Observation-Events)
- 時間足/Tumbling の全体像: [Tumbling](Tumbling)
