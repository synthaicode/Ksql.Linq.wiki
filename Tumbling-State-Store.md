目的: Table/TimeBucket が利用する Kafka Streams のステートストア（RocksDB）の保存先と運用の要点をまとめます。

## 保存先（state.dir）
- Kafka Streams はローカルディスクに RocksDB のステートを保持します。
- 既定の保存先は実行環境依存です。明示的に `state.dir` を指定することを推奨します。
- Ksql.Linq では次のいずれかで指定できます。
  - 構成: `KsqlDsl:Common:AdditionalProperties["state.dir"]`
  - 環境変数: `KsqlDsl__Common__AdditionalProperties__state.dir=/path/to/state`

短い例（appsettings.json）
```json
{
  "KsqlDsl": {
    "Common": {
      "BootstrapServers": "kafka:9092",
      "AdditionalProperties": { "state.dir": "/var/lib/app/state/${SERVICE_ID}" }
    }
  }
}
```

### Windows の例（ローカル開発）
- JSON で Windows パスを指定する場合はバックスラッシュをエスケープするか、スラッシュ表記でも可。

appsettings.json（例）
```json
{
  "KsqlDsl": {
    "Common": {
      "AdditionalProperties": {
        "state.dir": "C:/data/ksql-state/${SERVICE_ID}"
        // または "C\\\\data\\\\ksql-state\\\\${SERVICE_ID}"
      }
    }
  }
}
```

PowerShell で環境変数指定（プロセス一時）
```powershell
$env:KsqlDsl__Common__AdditionalProperties__state.dir = "C:\data\ksql-state\$env:SERVICE_ID"
```

よくある既定場所の例（ユーザー毎）
- `%LOCALAPPDATA%\KsqlLinq\state\${SERVICE_ID}`
- 例: `C:\Users\<User>\AppData\Local\KsqlLinq\state\dev-service`

## 推奨配置
- 単一ホスト/コンテナ: 書き込み耐久性の高いローカルパス（例: `/var/lib/app/state/<service-id>`）
- Kubernetes: Pod に永続ボリュームをマウントし、`state.dir` をその配下に設定

Kubernetes の最小例（PVC 抜粋）
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: ksql-state-pvc }
spec:
  accessModes: [ ReadWriteOnce ]
  resources:
    requests: { storage: 50Gi }
```

Deployment/StatefulSet（抜粋）
```yaml
containers:
- name: app
  env:
  - name: KSQL_STATE_DIR
    value: /var/lib/app/state/$(POD_NAME)
  volumeMounts:
  - name: state
    mountPath: /var/lib/app/state
  envFrom:
  - configMapRef: { name: ksql-appsettings }
volumes:
- name: state
  persistentVolumeClaim: { claimName: ksql-state-pvc }
```

## 注意点
- ステートは changelog トピックで復元可能ですが、`state.dir` を永続化すると再起動が高速になります。
- `_live`（ライブ）とベーステーブルは保持期間の要件が異なります。保持はトピック設定で管理し、ステートはディスク容量を監視してください。
- パーティション数（`NumPartitions`）やレプリケーション（`ReplicationFactor`）は changelog/repartition トピックにも影響します。

関連: [Tumbling](Tumbling), [Streams-and-Tables](Streams-and-Tables)
