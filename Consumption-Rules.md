## Consumption Rules — ForEachAsync model

This page captures the practical rules for consuming with `ForEachAsync`: offsets, start position, commits, error handling, and performance tips.

### Index
- Start position
- AutoOffsetReset
- Commit strategy
- Error handling
- Parameters
- ForEachAsync defaults
- References and samples

### Start position (where to begin)
- Decide per topic/group whether to start from the earliest or only from new records
- See AutoOffsetReset for the default on fresh consumer groups

### AutoOffsetReset
- `Earliest`: read from the beginning (useful for backfills or verification)
- `Latest`: read only new records (common default)
- Configure via `KsqlDsl:Topics.<topic>.Consumer.AutoOffsetReset` or builder APIs

### Commit strategy
- Auto commit: default is usually `true` (convenient for simple flows)
- Manual commit: set `autoCommit: false` and call `Commit(...)` after successful processing to gain control over exactly-once semantics in your handler

### Error handling
- `.OnError(...)` to choose `Skip`, `Retry`, or `DLQ`
- `.WithRetry(...)` to retry with backoff; `.WithRetryWhen(...)` for conditional retry policies
- DLQ is useful to analyze failures and keep the main flow healthy (note: DLQ typically stores raw payloads)

### Parameters
- Keep handlers fast and non-blocking; avoid long synchronous I/O
- Use `timeout:` and `CancellationToken` to bound work and enable graceful shutdown

### ForEachAsync defaults (guidance)
- `AutoOffsetReset`: default to `Latest`; set to `Earliest` when you need to reprocess from the beginning
- `autoCommit`: default to `true`; switch to `false` when you need manual control, then invoke `Commit(...)`
- Retries: not automatic; configure `.WithRetry(...)` / `.WithRetryWhen(...)` if needed
- Timeouts: set reasonable timeouts or use cancellation to avoid wedging the loop

### References
- User guide: [Kafka-Ksql-Linq-User-Guide](Kafka-Ksql-Linq-User-Guide)
- Configuration: [Configuration-Reference](Configuration-Reference)
- App settings (consumer group, AutoOffsetReset): [Appsettings](Appsettings)

### Samples (repo paths)
- Manual commit (offset control): `/examples/manual-commit/Program.cs`
- Error handling + DLQ: `/examples/error-handling-dlq/Program.cs`
- Retry on error: `/examples/retry-onerror/Program.cs`
- Headers/metadata (advanced): `/examples/headers-meta/Program.cs`
