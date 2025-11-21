# Ksql.Linq v0.9.6 Runtime Tuning Plan

> This page is an informational memo about the runtime tuning plan as of v0.9.6. For authoritative keys/defaults, refer to `Configuration-Reference` / `Appsettings`. If there is any discrepancy, those pages take precedence.

Available starting in v0.9.6. The goal is to make "wait/retry/warmup" behavior adjustable via `appsettings.json` without touching code for most deployments.

## 1. Existing wait/retry knobs (baseline)

- **DDL retry (SchemaRegistrar / ksqlDB)**
  - `KsqlDsl.KsqlDdlRetryCount`: Number of retries when issuing DDL (`CREATE STREAM/TABLE`, CSAS, CTAS). Default 5 (actual attempts = `KsqlDdlRetryCount + 1`).
  - `KsqlDsl.KsqlDdlRetryInitialDelayMs`: Initial backoff delay for DDL retries. Default 1000 ms.
- **RUNNING check (SHOW QUERIES based)**
  - `KsqlDsl.KsqlQueryRunningConsecutiveCount`: Mark as stable after observing RUNNING this many times in a row. Default 5.
  - `KsqlDsl.KsqlQueryRunningPollIntervalMs`: Poll interval for SHOW QUERIES while waiting for RUNNING. Default 2000 ms.
  - `KsqlDsl.KsqlQueryRunningStabilityWindowSeconds`: Extra stability window after RUNNING is detected. Default 15 s.

These map to the `KsqlDsl` section and typically do not need code changes.

## 2. Additional knobs to expose (new in 0.9.6)

### 2.1 Query startup total timeout

- Current: `GetQueryRunningTimeout()` returns 180 s; can be overridden only via `KSQL_QUERY_RUNNING_TIMEOUT_SECONDS` env var (not via appsettings).
- Need: Adjust how long to wait for queries to start (long for prod, shorter for dev).
- Action: Add `KsqlQueryRunningTimeoutSeconds` to `KsqlDslOptions` and use it in `KsqlContext`; **as of v0.9.7, environment variable fallback is removed—configure via appsettings.**

### 2.2 DDL-phase warmup waits

- Current: `SchemaRegistrar` uses hardcoded waits, e.g. `WarmupKsqlWithTopicsOrFail(TimeSpan.FromSeconds(15/10))`, `WaitForEntityDdlAsync(..., TimeSpan.FromSeconds(12))`. Only `KsqlWarmupDelayMs` exists (single warmup wait).
- Need: Tune warmup per environment; short waits can make ksqlDB miss the window and time out.
- Action: Keep `KsqlWarmupDelayMs` and add dedicated warmup parameters:
  - `KsqlWarmupDelayMs` (ms): Base wait before first DDL.
  - `KsqlSimpleEntityWarmupSeconds` (s): Warmup duration for simple-entity DDL.
  - `KsqlQueryEntityWarmupSeconds` (s): Warmup duration for query-entity DDL.
  - `KsqlEntityDdlVisibilityTimeoutSeconds` (s): Timeout for `WaitForEntityDdlAsync` metadata visibility.
  - Replace existing `TimeSpan.FromSeconds(...)` literals with these option values.

### 2.3 ksqlDB HTTP client timeout

- Current: `KsqlDbClient` uses a fallback `TimeSpan.FromSeconds(60)` for all REST calls.
- Need: On noisy networks 60 s can be too short.
- Action: Add `KsqlHttpTimeoutSeconds` (in `KsqlServerOptions` or `KsqlDsl`) and use it when creating the `CancellationTokenSource`; fallback remains 60 s.

## 3. Sample appsettings.json (reference)

```json
{
  "KsqlDsl": {
    "KsqlDbUrl": "http://127.0.0.1:18088",

    // DDL retry
    "KsqlDdlRetryCount": 5,
    "KsqlDdlRetryInitialDelayMs": 1000,

    // RUNNING checks
    "KsqlQueryRunningConsecutiveCount": 5,
    "KsqlQueryRunningPollIntervalMs": 2000,
    "KsqlQueryRunningStabilityWindowSeconds": 15,

    // Query startup timeout (new)
    "KsqlQueryRunningTimeoutSeconds": 180,

    // Warmup controls (new)
    "KsqlWarmupDelayMs": 3000,
    "KsqlSimpleEntityWarmupSeconds": 15,
    "KsqlQueryEntityWarmupSeconds": 10,
    "KsqlEntityDdlVisibilityTimeoutSeconds": 12,

    // ksqlDB HTTP timeout (new)
    "KsqlHttpTimeoutSeconds": 60
  }
}
```

> Note: configuration keys marked "new" are available beginning with v0.9.6.

## 4. Implementation notes

- Add `KsqlQueryRunningTimeoutSeconds` to `KsqlDslOptions` (v0.9.6+); **env var fallback removed in v0.9.7**.
- Extend warmup handling in `SchemaRegistrar`: wire `KsqlWarmupDelayMs`, `KsqlSimpleEntityWarmupSeconds`, `KsqlQueryEntityWarmupSeconds`, and `KsqlEntityDdlVisibilityTimeoutSeconds` into the warmup/wait paths.
- Add `KsqlHttpTimeoutSeconds` and pass it to `KsqlDbClient` REST calls (fallback 60 s).
- For physical tests, move wait/retry parameters into appsettings so scripts do not need inline edits.
