# Tumbling State Store (RocksDB)

Purpose: Explain the Kafka Streams state store (RocksDB) used by Tables/TimeBuckets and how to configure and operate it.

## State directory (`state.dir`)
- Kafka Streams stores local state in RocksDB on the application node.
- The location is configurable; set `state.dir` explicitly to avoid surprises.
- In Ksql.Linq you can set it via:
  - appsettings: `KsqlDsl:Common:AdditionalProperties["state.dir"]`
  - environment variable: `KsqlDsl__Common__AdditionalProperties__state.dir=/path/to/state`

Example (appsettings.json)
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

### Windows paths (escaping)
- When writing Windows paths in JSON, escape backslashes or use forward slashes.

appsettings.json (Windows)
```json
{
  "KsqlDsl": {
    "Common": {
      "AdditionalProperties": {
        "state.dir": "C:/data/ksql-state/${SERVICE_ID}"
        // or "C\\\\data\\\\ksql-state\\\\${SERVICE_ID}"
      }
    }
  }
}
```

PowerShell environment variable (process scope)
```powershell
$env:KsqlDsl__Common__AdditionalProperties__state_dir = "C:\\data\\ksql-state\\$env:SERVICE_ID"
```

Suggested default for local dev
- `%LOCALAPPDATA%\\KsqlLinq\\state\\${SERVICE_ID}`
- Example: `C:\\Users\\<User>\\AppData\\Local\\KsqlLinq\\state\\dev-service`

## Deployment notes
- Bare metal/VM: mount a persistent local path for state, e.g., `/var/lib/app/state/<service-id>`
- Kubernetes: mount a PersistentVolume and point `state.dir` at the mounted path

Kubernetes — define a PVC
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: ksql-state-pvc }
spec:
  accessModes: [ ReadWriteOnce ]
  resources:
    requests: { storage: 50Gi }
```

Deployment/StatefulSet (snippet)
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

## Caveats
- State is rebuildable from changelog topics, but setting a stable `state.dir` speeds restarts.
- Live (`*_live`) vs base tables have different retention; manage topic retention for storage, and monitor local state on disk.
- Partitions (`NumPartitions`) and replication (`ReplicationFactor`) affect changelog/repartition topic count and throughput.

Related: [Tumbling](Tumbling), [Streams-and-Tables](Streams-and-Tables)

