## Summary — Streams and Tables

With Ksql.Linq, you model data as POCOs and map them to ksqlDB Streams or Tables. Use `[KsqlTable]` to indicate a TABLE; otherwise entities are mapped as STREAM by default.

- Stream: append‑only event log; records are immutable and ordered
- Table: materialized latest state; updates over keys backed by local RocksDB

Rule of thumb: streams are “events,” tables are “state.” Ksql.Linq lets you work in strongly‑typed C# while it handles KSQL generation and runtime integration.

### Declaring entities
Annotate your POCO classes and register them in the model. You can steer whether an entity is a Stream or a Table via attributes and model configuration. Views are declared with LINQ via `ToQuery` and materialized as follows:
- Table view: compiled to CTAS (`CREATE TABLE AS SELECT ...`).
- Stream view: created as a `CREATE STREAM ...` plus a separate `INSERT INTO <stream> SELECT ...` (no CSAS).

See also the high‑level flow in [Overview](Overview).

## SQL forms
- Stream: `CREATE STREAM ...`
- Table: `CREATE TABLE ...`
- View (ToQuery):
  - Table view → `CREATE TABLE AS SELECT ...` (CTAS)
  - Stream view → `CREATE STREAM ...` + `INSERT INTO <stream> SELECT ...` (no CSAS)

Code (POCO)
```csharp
[KsqlTable("account_balance")]
public class AccountBalance
{
    [KsqlKey] public string AccountId { get; set; } = string.Empty;
    public decimal Balance { get; set; }
}
```

## View DSL (`ToQuery`)
```csharp
context.AccountBalance
    .ToQuery(q => from a in q
                  where a.Balance > 0
                  select new { a.AccountId, a.Balance });
```
`ToQuery` turns LINQ into KSQL. Joins, GroupBy, and windowing are supported and emitted as CTAS for TABLE views; STREAM views are emitted as `CREATE STREAM` plus `INSERT INTO <stream> SELECT ...`.

## Windowed design (see [Tumbling](Tumbling))
Windowed aggregation is typically expressed with Tumbling windows. The common pieces are:
- 1‑second rows: `<base>_1s_rows`
- Live tables: `<base>_1m_live`, `<base>_5m_live`
- Base (historical) topics: `<base>` (compacted/retained)

Hint: live (`_live`) plus `_rows` form the hot layer, while RocksDB materializes queryable state.

## Related
- [Operations-Startup](Operations-Startup)
- [Ddl-Topic-Policy](Ddl-Topic-Policy)
- [Tumbling](Tumbling)
- [Appsettings](Appsettings)

## Sample code
- Filter (LINQ): `/examples/query-filter/Program.cs`
- View via `ToQuery`: `/examples/view-toquery/Program.cs` (see also DEPRECATED.md)
- Windowing examples: `/examples/windowing/README.md`
- Live consumer: `/examples/bar-1m-live-consumer/Program.cs`
