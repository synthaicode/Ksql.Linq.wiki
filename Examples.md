**Examples (local paths)**

- Sample projects live under `/examples`. Below are common paths grouped by topic.

**Basics**
- Hello World: `/examples/hello-world/Program.cs`
  - Shows: POCO + produce `AddAsync` + consume `ForEachAsync`
  - Docs: `/examples/hello-world/README.md`
- Basic Produce/Consume: `/examples/basic-produce-consume/Program.cs`
  - Shows: minimal produce/consume and `[KsqlTopic]`
  - Docs: `/examples/basic-produce-consume/README.md`

**Consumption / Errors / DLQ**
- Manual Commit: `/examples/manual-commit/Program.cs`
  - Shows: `autoCommit: false` and manual `Commit(...)`
  - Docs: `/examples/manual-commit/README.md`
- Error Handling with DLQ: `/examples/error-handling-dlq/Program.cs`
  - Shows: `.OnError(ErrorAction.DLQ)` + `.WithRetry(3)` and DLQ handling
  - Docs: `/examples/error-handling-dlq/README.md`
- Retry OnError: `/examples/retry-onerror/Program.cs`

**Query / View / Windowing**
- Query Basics: `/examples/query-basics/Program.cs`
- Query Filter: `/examples/query-filter/Program.cs`
- View ToQuery: `/examples/view-toquery/Program.cs` (see also `DEPRECATED.md`)
- Windowing: `/examples/windowing/README.md`

**Time buckets / Live**
- bar-1m-live-consumer: `/examples/bar-1m-live-consumer/Program.cs`
  - Model: `/examples/bar-1m-live-consumer/Bar1mLive.cs`
  - Docs: `/examples/bar-1m-live-consumer/README.md`
- rows_last assignment: `/examples/rows-last-assignment/Program.cs`
- whenempty schedule: `/examples/whenempty-schedule/Program.cs`

**Configuration / Schema**
- Configuration: `/examples/configuration/appsettings.json`
- Configuration Mapping: `/examples/configuration-mapping/appsettings.json`
- Schema Attributes: `/examples/schema-attributes/Program.cs`

**Tables / Caching**
- Table Cache Lookup: `/examples/table-cache-lookup/Program.cs`

If needed, explore advanced samples (e.g., `advanced`, `oss-bars-verify`) as well. You can run each project with `dotnet run --project .` under its directory.
