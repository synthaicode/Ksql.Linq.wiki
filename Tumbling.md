**Tumbling（時間足）機能の説明**

- 固定幅ウィンドウで集計（例: 1分、5分）。終値や高値安値など典型的なバー系列を生成します。
- 本 OSS では LINQ DSL で宣言し、KSQL（CSAS/CTAS）と Kafka Streams のステートストア（RocksDB）で実現します。

**代表的な宣言（抜粋）**
```csharp
modelBuilder.Entity<Bar>().ToQuery(q => q.From<Tick>()
  .TimeFrame<MarketSchedule>((r, s) =>
         r.Broker == s.Broker
      && r.Symbol == s.Symbol
      && s.OpenTimeUtc <= r.TimestampUtc && r.TimestampUtc < s.CloseTimeUtc,
      dayKey: s => s.MarketDate)
  .Tumbling(r => r.TimestampUtc, new Windows { Minutes = new[] { 1, 5 } }, continuation: true)
  .GroupBy(r => new { r.Broker, r.Symbol })
  .Select(g => new Bar
  {
    Broker = g.Key.Broker,
    Symbol = g.Key.Symbol,
    BucketStart = g.WindowStart(),
    Open = g.EarliestByOffset(x => x.Bid),
    High = g.Max(x => x.Bid),
    Low  = g.Min(x => x.Bid),
    Close= g.LatestByOffset(x => x.Bid)
  }));
```

**オプションとその効果**
- 対象列: `Tumbling(r => r.TimestampUtc, ...)`
  - ウィンドウ境界を決めるタイムスタンプ列を指定します。
- ウィンドウ長: `new Windows { Minutes = new[] { 1, 5, 15 } }`
  - 複数の足を同時に生成できます（例: 1分と5分）。
- 継続（carry-forward）: `continuation: true`
  - 入力が欠けた区間も「前回終値（Close）」を持ち越して連続した足を形成します（空足の補完）。
  - ライブ系では可視化や監視に有効。検証系では期待件数に注意（空足もカウントされる）。
- 毎秒の送信（ライブ反映）
  - ライブ読み出しは「毎秒の進捗」を反映するパターンを採用します。
  - 慣習: 1分足のライブは `<base>_1m_live`、1秒行は `<base>_1s_rows`。最終確定はベース `<base>_1m` に保持。
  - 例: サンプル `bar-1m-live-consumer`（毎秒の部分結果を購読）を参照。

**MarketSchedule（市場スケジュール）の機能と使い方**
- 目的: 営業時間・休場日・セッション境界に沿って足を区切るための参照データ。
- 使い方: `TimeFrame<MarketSchedule>(join 条件, dayKey: s => s.MarketDate)` で Tick とスケジュールを結合。
  - `OpenTimeUtc/CloseTimeUtc`: 取引時間の範囲
  - `MarketDate`: 営業日キー（集計の“日”単位を決める）
- 週の開始（例: 月曜スタート）
  - `MarketDate`（または週キー）を「月曜起点」で算出してスケジュールに格納します（ISO 週やローカル規則に合わせる）。
  - 例えば「金曜→月曜」またぎの足形成を避けるには、週キーを明示して時間軸を制御します。
- 運用ポイント
  - 祝日・短縮取引・サマータイムの反映（スケジュールの生成・配布を標準化）。
  - スケジュール変更時は `MarketDate`/セッション境界の互換性に注意（後方互換の原則）。
  - 監視: “足の欠落” と “過剰補完” を検知（Continuation=true の副作用を含めて確認）。

**RocksDB（内部ステート）の注意**
- Tumbling はキー×ウィンドウの状態を RocksDB に保持します。キー数・保持期間・同時ウィンドウ数に応じてサイズが増加。
- 推奨運用
  - キーのカーディナリティを意識した設計（不要なディメンションは落とす）。
  - ライブ系とベース系の保持設計を分離（`_live` は短期、ベースは適切な期間）。
  - ディスク監視（容量・IOPS）と changelog からの復元時間の把握。

**サンプル参照（ローカルパス）**
- スケジュール＋Tumbling＋継続: `C:\dev\Ksql.Linq\examples\whenempty-schedule\Program.cs`
- ライブ 1分バー購読: `C:\dev\Ksql.Linq\examples\bar-1m-live-consumer\Program.cs`
- ウィンドウ/集約の要点: `C:\dev\Ksql.Linq\examples\windowing\README.md`

**アーキテクチャ図（Tumbling パイプライン）**
```mermaid
flowchart TB
  subgraph Src["Sources"]
    T[Tick STREAM]
    MS[MarketSchedule TABLE]
  end

  subgraph Q["Tumbling Query (ksqlDB)"]
    TF[TimeFrame join<br/>within schedule<br/>dayKey=MarketDate]
    WIN[TUMBLING windows<br/>(1m, 5m, ...)<br/>continuation=true]
    AGG[GroupBy / Select<br/>Open / High / Low / Close]
  end

  T --> TF
  MS --> TF
  TF --> WIN --> AGG

  subgraph KSQL["ksqlDB persistent queries"]
    LVT[[<base>_<tf>_LIVE TABLE]]
    BAS[[<base>_<tf> TABLE]]
    INT1[(repartition topic)]
    INT2[(changelog topic)]
  end

  AGG -->|CSAS/CTAS| LVT
  LVT -. materialize .-> BAS
  LVT --- INT1
  LVT --- INT2

  subgraph Kafka[(Kafka topics)]
    LIVE[<base>_<tf>_live]
    BASE[<base>_<tf>]
  end

  LVT --> LIVE
  BAS --> BASE

  subgraph App["Application / Runtime"]
    TB[TimeBucket.ReadAsync<br/>(pull confirmed rows)]
    CONS[ForEachAsync<br/>(live subscribe)]
    RDB[(RocksDB state store)]
  end

  LIVE --> CONS
  BASE --> TB
  CONS --- RDB
  TB --- RDB

  classDef store fill:#eef,stroke:#99f
  class RDB,INT1,INT2 store
```

レンダリングできない場合の対処
- GitHub Wiki/ブラウザで表示する: Mermaid が有効な環境では図が表示されます。IDE で「Unable to render rich display」となる場合はブラウザで本ページを開いてください。
- VS Code などローカルプレビュー: 「Markdown Preview Mermaid Support」拡張を導入して有効化します。
- DocFX/MkDocs 等の静的サイト: Mermaid プラグイン（mermaid.min.js など）を組み込みます。

テキスト（ASCII）版の概念図
```
[Tick STREAM] ---> [TimeFrame join] ---> [TUMBLING windows] ---> [GroupBy/Select]
      |                  ^ dayKey                              |
      v                  | (MarketSchedule TABLE)              v
  (Kafka)           [MarketSchedule]                  [<base>_<tf>_LIVE TABLE]
                                                       |   
                                .-repartition/changelog|topics-.
                                v                       v       
                           (internal topics)        [<base>_<tf> TABLE]

  LIVE topic  --> (ForEachAsync) ----> [App Runtime + RocksDB]
  BASE topic  --> (TimeBucket.Read) -> [App Runtime + RocksDB]
```

関連: 伝播シーケンスと観測イベントの要点は [Sequence-and-Observation](Sequence-and-Observation) を参照。

**appsettings.json（Tumbling の設定パターン）**
- 命名規則（推奨）
  - 1秒行ストリーム: `<base>_1s_rows`
  - 1秒行の最新TABLE: `<base>_1s_rows_last`
  - ライブ（速報）: `<base>_<tf>_live`（例: `bar_1m_live`）
  - ベース（確定値）: `<base>_<tf>`（例: `bar_1m`）
  - `<tf>` は `1m/5m/15m/1h` など。ライブは短期保持、ベースは長めの保持を基本とする。

- 設定の考え方
  - `KsqlDsl:Topics.<name>.Creation.*` でパーティション/保持を定義。ライブは短期の `retention.ms`、ベースは長期。
  - Consumer は用途別に `GroupId` と `AutoOffsetReset` を分ける（ライブ=Latest、検証/再処理=Earliest）。
  - Fallback ルール: 完全名の設定が無い場合、アンダースコアで短縮しながら上位の設定を継承（例: `bar_1m_live` → `bar_1m` → `bar`）。詳細は `Configuration-Reference.md` を参照。

- 具体例（1m/5m のライブ/ベース + 1s rows）
```json
{
  "KsqlDsl": {
    "Topics": {
      "bar_1s_rows": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "600000" }
        },
        "Consumer": {
          "GroupId": "bars-1srows-live",
          "AutoOffsetReset": "Latest"
        }
      },
      "bar_1m": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": {
            "retention.ms": "604800000",  // 7 days
            "cleanup.policy": "delete"
          }
        },
        "Consumer": {
          "GroupId": "bars-1m-base-read",
          "AutoOffsetReset": "Earliest"
        }
      },
      "bar_1m_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "900000" }  // 15 minutes
        },
        "Consumer": {
          "GroupId": "bars-1m-live-sub",
          "AutoOffsetReset": "Latest"
        }
      },
      "bar_5m": {
        "Creation": {
          "NumPartitions": 3,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "1209600000" }  // 14 days
        }
      },
      "bar_5m_live": {
        "Creation": {
          "NumPartitions": 2,
          "ReplicationFactor": 1,
          "Configs": { "retention.ms": "1800000" }   // 30 minutes
        },
        "Consumer": {
          "GroupId": "bars-5m-live-sub",
          "AutoOffsetReset": "Latest"
        }
      }
    }
  }
}
```

- 運用ヒント
  - ライブ購読（ForEachAsync）は `*_live` に対し `AutoOffsetReset=Latest`、短時間の read timeout で常時監視。
  - 確定参照（TimeBucket.ReadAsync/ToListAsync）はベース（`<base>_<tf>`）に対し、検証用途なら `Earliest` で再読込可能な別グループを用意。
  - 1s_rows は観測/可視化用に短期保持。必要に応じて `rows_last` の TABLE を別途用意（DDL は `CREATE IF NOT EXISTS TABLE ... AS SELECT ...` の方針）。

**推奨目安（運用設計の参考値）**
- パーティション数（最小の目安）：
  - `*_live`: Pod 数以上（例: 2〜4）。ピーク TPS が高い場合はさらに増やす。
  - ベース `<base>_<tf>`: 読み出し中心なら 2〜3、書き込み分散が必要なら 3 以上。
- 保持期間（retention.ms の目安）：
  - `*_live`: 10〜30 分（例: 900000〜1800000）。
  - `<base>_1m`: 7〜30 日（例: 604800000〜2592000000）。
  - `<base>_5m`: 14〜60 日（例: 1209600000〜5184000000）。
  - `*_1s_rows`: 可視化/観測のみなら 5〜30 分（例: 300000〜1800000）。
- Grace/Window の留意点：
  - `WindowStart` は集計キーの一部（PK）となるため、`BaseUnit`（分/秒単位）と `dayKey` の整合を保つ。
  - `grace` を長くし過ぎると遅延データで再計算が続き、RocksDB/changelog の負荷増に繋がる。まずは短め（例: 30〜60 秒）から評価。
- 連続補完（continuation=true）：
  - 空足も「件数」に含まれる。検証は WindowStart/End を固定して rows_last と突合するルーチンを用意する。

**複数 Pod 運用（高可用構成の要点）**
- コンシューマグループ: 同一ビュー/ストリームは同一グループIDで複数 Pod を起動し、パーティションを分担して処理します。Pod 数 ≤ パーティション数が原則。
- パーティション設計: `KsqlDsl:Topics.<base>.Creation.NumPartitions` を想定 Pod 数以上に設定。キーの偏りを避けるためキー設計も見直す。
- ステートストア復元: RocksDB の状態は changelog トピックから復元。`ReplicationFactor` を十分（例: 3）にし、内部トピック（repartition/changelog）も同等の RF を確保。
- スタンバイレプリカ: ランタイムが対応している場合は standby（待機タスク）数を増やし、フェイルオーバ時の復元時間を短縮。未対応の場合は changelog 復元時間を監視・試算。
- ストレージ: Pod 再作成でのウォームアップ短縮に、状態ディレクトリを永続ボリューム（高速ディスク）へ割当を検討。永続化しない場合は再構築時間と I/O を見込む。
- デプロイ/ローリング更新: 1 Pod ずつ入れ替え（`maxUnavailable=1` 相当）でグループの稼働率を維持。準備完了までは Readiness を通さず、Rebalance 連発（スラッシング）を避ける。
- Readiness/Liveness: ksqlDB の DDL 反映・内部トピック安定化まで待機（`EnsureQueryEntityDdlAsync` や rows_last の観測等）。処理ループが開始し、一定件数処理できたら Ready とする基準を明文化。
- 監視: Rebalance 回数/時間、changelog レイテンシ、ステートディスク使用量、DLQ 転送率、各 Pod の処理遅延をダッシュボード化。
- ライブ/ベースの分離: `_live` は短期保持で速報、ベースは確定値で長期保持。障害時は `_live` の喪失影響を限定し、ベースの整合性を重視。

**運用環境別 Dockerfile と RocksDB ライブラリ**
- 前提: Tumbling などのステートフル処理は内部で RocksDB（ネイティブ）を使用します。Linux では `librocksdb.so` とその依存（`libsnappy`/`libzstd`/`libbz2`/`liblz4` 等）が必要です。

- 推奨ベース（Linux, Debian/Ubuntu 系）
  - Alpine は musl 由来の互換性問題が起きやすいため、Debian/Ubuntu 系ランタイムを推奨します。
  - 例（ランタイム最小構成）:
    ```dockerfile
    FROM mcr.microsoft.com/dotnet/runtime:8.0-bookworm-slim AS base
    RUN apt-get update && apt-get install -y --no-install-recommends \
        libsnappy1v5 libzstd1 libbz2-1.0 liblz4-1 ca-certificates \
      && rm -rf /var/lib/apt/lists/*
    WORKDIR /app
    # ステートディレクトリ（RocksDB 用）
    ENV KSQL_STATE_DIR=/var/lib/app/state
    VOLUME ["/var/lib/app/state"]
    COPY ./publish/ .
    ENTRYPOINT ["dotnet","MyApp.dll"]
    ```
  - ビルド込み（マルチステージ）:
    ```dockerfile
    FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
    WORKDIR /src
    COPY . .
    RUN dotnet restore
    RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false

    FROM mcr.microsoft.com/dotnet/runtime:8.0-bookworm-slim AS final
    RUN apt-get update && apt-get install -y --no-install-recommends \
        libsnappy1v5 libzstd1 libbz2-1.0 liblz4-1 ca-certificates \
      && rm -rf /var/lib/apt/lists/*
    WORKDIR /app
    ENV KSQL_STATE_DIR=/var/lib/app/state
    VOLUME ["/var/lib/app/state"]
    COPY --from=build /app/publish .
    ENTRYPOINT ["dotnet","MyApp.dll"]
    ```

- Windows コンテナ
  - `rocksdb.dll` と VC++ ランタイムが必要になる場合があります（自己完結ビルドや NativeAssets パッケージにより解消されることもあります）。Linux ベースを優先し、Windows は要件がある場合のみ選択します。

- ARM64
  - ベースイメージを `linux/arm64` に切替え、NuGet の NativeAssets（`runtimes/linux-arm64/native`）が同梱されていることを確認します。混在クラスタではアーキ別のイメージを用意します。

- 依存ライブラリの入手/同梱
  - 多くのケースでは NuGet の `RocksDbSharp.NativeAssets.*` 等が `librocksdb.so` を同梱し、`dotnet publish` 時に `runtimes/<rid>/native` が配置されます。足りないのは周辺の圧縮系ライブラリ（snappy/zstd/bzip2/lz4）です。
  - もし `Unable to load shared library 'rocksdb'` といったエラーが出る場合、上記 apt パッケージが不足していないかを確認してください。

- ステートディレクトリとボリューム
  - ステート（RocksDB）を格納するディレクトリを環境変数や設定で指定し、コンテナでは永続ボリュームへマウントします。
  - Kubernetes では `emptyDir`（一時）ではなく PVC（永続）を検討。復元時間短縮やローリング更新の安定化に効果があります。

- Alpine を使う場合の注意
  - musl/GLIBC の差異で `librocksdb.so` がロードできないことがあります。独自に musl 対応で RocksDB をビルドするか、`gcompat` 等の互換層を導入する必要があります。基本は Debian/Ubuntu を推奨します。

- 検証手順（ランタイム）
  - `ldd` で依存解決を確認（例: `ldd ./runtimes/linux-x64/native/librocksdb.so`）。
  - 起動ログに `state.dir` と changelog の復元進捗が出るかを確認。
  - 監視: ステートディスク使用量、changelog 遅延、コンパクション時間、I/O 負荷。

**Kubernetes（PVC/StorageClass と state 位置の指定）**
- StorageClass（例: 高速 SSD, 拡張可能）
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs # 環境に合わせて変更（例: pd.csi.storage.gke.io / disk.csi.azure.com）
parameters:
  type: gp3
allowVolumeExpansion: true
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

- PVC（RocksDB ステート用）
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ksql-state-pvc
spec:
  accessModes: [ ReadWriteOnce ]
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi
  volumeMode: Filesystem
```

- StatefulSet/Deployment（ボリュームマウントとパス設計）
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: ksql-tumbling }
spec:
  serviceName: ksql-tumbling
  replicas: 3
  selector: { matchLabels: { app: ksql-tumbling } }
  template:
    metadata: { labels: { app: ksql-tumbling } }
    spec:
      containers:
      - name: app
        image: yourrepo/ksql-app:latest
        env:
        - name: SERVICE_ID
          valueFrom: { fieldRef: { fieldPath: metadata.name } }
        - name: STATE_DIR
          value: /var/lib/app/state/$(SERVICE_ID)
        # Kafka Streams の state.dir をアプリに渡す（いずれかの方法）
        - name: KSQL_STATE_DIR
          value: /var/lib/app/state/$(SERVICE_ID)
        volumeMounts:
        - name: state
          mountPath: /var/lib/app/state
          subPathExpr: "$(POD_NAME)"
        envFrom:
        - configMapRef: { name: ksql-appsettings }
      volumes:
      - name: state
        persistentVolumeClaim: { claimName: ksql-state-pvc }
      # Downward API
      # Pod 名をサブパスに使う場合は以下の env を追加
      # - name: POD_NAME
      #   valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

- state 位置の指定方法（いずれか）
  - 環境変数で渡し、アプリ（起動コード）で `KsqlDsl:Common:AdditionalProperties["state.dir"]` に反映。
  - 直接 `appsettings.json` に `KsqlDsl:Common:AdditionalProperties.state.dir` を記述（環境ごとに ConfigMap で差し替え）。

- appsettings の例（`state.dir` 指定）
```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "kafka:9092",
      "AdditionalProperties": {
        "state.dir": "/var/lib/app/state/${SERVICE_ID}"
      }
    }
  }
}
```

- サービス毎のパス設計
  - 1 サービス = 1 PVC が最も単純（StatefulSet の VolumeClaimTemplates を活用）。
  - 共有 PVC の場合、`subPathExpr`（`$(POD_NAME)` など）でポッド毎のディレクトリを分離。
  - 共有 PVC を複数サービスで使うのは推奨しません（競合/拡張管理が複雑）。

**StatefulSet（Pod ごとに PVC を自動作成: VolumeClaimTemplates）**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: ksql-tumbling }
spec:
  serviceName: ksql-tumbling
  replicas: 3
  selector: { matchLabels: { app: ksql-tumbling } }
  template:
    metadata: { labels: { app: ksql-tumbling } }
    spec:
      containers:
      - name: app
        image: yourrepo/ksql-app:latest
        env:
        - name: SERVICE_ID
          valueFrom: { fieldRef: { fieldPath: metadata.name } }
        - name: KSQL_STATE_DIR
          value: /var/lib/app/state
        volumeMounts:
        - name: state
          mountPath: /var/lib/app/state
        readinessProbe:
          httpGet: { path: /health/ready, port: 8080 }
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet: { path: /health/live, port: 8080 }
          initialDelaySeconds: 30
          periodSeconds: 10
      # ノード分散（例）
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels: { app: ksql-tumbling }
              topologyKey: kubernetes.io/hostname
  volumeClaimTemplates:
  - metadata: { name: state }
    spec:
      accessModes: [ ReadWriteOnce ]
      storageClassName: fast-ssd
      resources:
        requests: { storage: 50Gi }
```

**Deployment（共有 PVC + subPathExpr の代替案）**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: ksql-tumbling }
spec:
  replicas: 3
  selector: { matchLabels: { app: ksql-tumbling } }
  template:
    metadata: { labels: { app: ksql-tumbling } }
    spec:
      containers:
      - name: app
        image: yourrepo/ksql-app:latest
        env:
        - name: POD_NAME
          valueFrom: { fieldRef: { fieldPath: metadata.name } }
        - name: KSQL_STATE_DIR
          value: /var/lib/app/state/$(POD_NAME)
        volumeMounts:
        - name: state
          mountPath: /var/lib/app/state
          subPathExpr: "$(POD_NAME)"
      volumes:
      - name: state
        persistentVolumeClaim: { claimName: ksql-shared-state-pvc }
```

注意: 共有 PVC は RWO で 1 ノード内の同時マウント構成に制約がある場合があります。原則は StatefulSet + VolumeClaimTemplates を推奨します。

**PodDisruptionBudget（可用性の下限を保証）**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: ksql-tumbling-pdb }
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: ksql-tumbling }
```

**Topology Spread / ゾーン分散（例）**
```yaml
spec:
  template:
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels: { app: ksql-tumbling }
```

**Readiness の考え方（例）**
- `/health/ready` は次の条件で Ready を返すように実装することを推奨:
  - ksqlDB DDL 反映が完了（永続クエリが RUNNING）
  - 内部トピック（repartition/changelog）の割当が安定
  - 初期レコードを一定件数処理（または rows_last が観測できた）
