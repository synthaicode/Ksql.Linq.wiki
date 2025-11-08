# Ksql.Linq (Streamiz) Local State (RocksDB) Maintenance

Context (read this first)
- Ksql.Linq uses Streamiz (Kafka Streams.NET) under the hood to implement stateful processing.
- Therefore Ksql.Linq TABLEs are materialized using Streamiz topology plus a local state store (RocksDB). STREAMs do not keep local state and are out of scope for this maintenance.
- Each TABLE creates RocksDB files under the application's local disk.
- This page targets Ksql.Linq users and explains how to maintain TABLE local state even if you don't know Streamiz internals.

Background
- Over time, checkpoints and leveled SST files accumulate. If left as is, local disk usage grows.
- The goal is to safely clear TABLE local state (RocksDB) and re‑warm only what is needed via reads, keeping disk usage healthy.

## Purpose and Approach
- Purpose: keep Ksql.Linq TABLE local state (RocksDB) lean by clearing and on‑demand re‑warming.
- Approach: prefer logical clear (rebuild on access); use physical deletion only when necessary. Scope can be narrowed by frames/topics.

## Maintenance APIs (KsqlContext)
- Bulk clear (recommended): `KsqlContext.ClearStreamizState(deleteStateDirs = false)`
  - Logically clears local state for all eligible tables. Subsequent Pull/list reads re‑warm what is needed.
  - Set `deleteStateDirs: true` only when you need to physically remove local RocksDB directories (e.g., CI or one‑off deep clean). Default is `false`.

- Scoped variants (limit impact):
  - `ClearStreamizStateFor<TBase>(frames, includeHub, includeRowsLast, deleteStateDirs, dryRun, ct)`
  - `ClearStreamizStateByTopics(topics, deleteStateDirs, dryRun, ct)`

Key options
- `frames`: e.g., `"1m","5m","15m","60m","1d","7d"` to target window frames
- `includeHub`: include `*_1s_rows` (1‑second rows) when `true`
- `includeRowsLast`: include `*_1s_rows_last` (latest snapshot) when `true` (usually not required)
- `deleteStateDirs`: physically delete local RocksDB directories (default `false`)
- `dryRun`: list targets and sizes only, without deleting

Note on naming
- The method name is `ClearStreamizState`, but the practical target is the local state stores that Ksql.Linq/Streamiz manage for TABLEs.

## When to Use What
- Logical clear (default): routine maintenance, disk growth, rebuild after schema/logic changes
- Physical delete: CI/ephemeral environments, suspected corruption; use sparingly
- Scoped clear: minimize blast radius (e.g., only `1m`, or only `*_live`)

## Procedure (Recommended Flow)
1) Pause/solo run
   - Avoid concurrent writers. In non‑production, run a single instance or pause conflicting jobs.
2) Clear
```csharp
await using var ctx = /* Build context */;
ctx.ClearStreamizState(deleteStateDirs: false);
```
3) Re‑warm and verify
   - Watch observation events for `RUNNING` (e.g., `streamiz.state: running`).
   - Use Pull or `ToListAsync` to read at least one record (`LIMIT 1` / `COUNT`) to re‑warm.
   - Check local RocksDB (state dir) size drops to the expected range.

Examples (TABLEs)
- `bar_1m_live` (live aggregate table)
- `*_1s_rows` (1‑second rows, intermediate/aux tables)
- `*_1s_rows_last` (latest snapshot)

## Verification Checklist
- Target topics/tables move to `RUNNING`
- Pull/API returns data (≥ 1 record)
- StateDir (RocksDB) size reduced/healthy after clear

## Impact and Notes
- Re‑warming may temporarily increase CPU/disk I/O and slow Pull responses.
- Because clearing is impactful, run it with minimal startup code or during a maintenance window.
- `rows_last` is derived; in many cases you can leave it out of scope.

## Related
- Observation and operations: [Observation-Events](Observation-Events), [Operations-Startup-and-Monitoring (Index)](Operations-Startup-and-Monitoring-Index)
- Pull API examples (useful for re‑warm checks):
```csharp
var n = await ctx.PullCountAsync("bar_1m_live", "Broker='B1' AND Symbol='S1'");
var rows = await ctx.PullRowsAsync("bar_1s_rows_last", "Broker='B1' AND Symbol='S1'", limit: 5);
```

> Source: `docs/usage/streamiz-clear.md`

