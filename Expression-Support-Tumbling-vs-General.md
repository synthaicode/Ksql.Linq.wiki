Purpose: Summarize expressions supported in tumbling pipelines versus general (non‑tumbling) queries, with references to concrete docs and mappings.

## Tumbling Expressions
- Window declaration
  - `Tumbling(r => r.Timestamp, new Windows { Minutes = {...}, Hours = {...}, Days = {...}, Months = {...} }, grace: TimeSpan)`
  - Declare multiple frames at once; grace propagates as “parent + 1 second”. See chart.md section 2.2.

- Window bucket column
  - `g.WindowStart()` in `Select(...)` (exactly once). Required for windowed outputs and acts as the bucket key.

- Aggregates inside `Select(...)` (windowed group)
  - `g.EarliestByOffset(x => x.F)` → first by Kafka offset (Open)
  - `g.LatestByOffset(x => x.F)` → last by Kafka offset (Close)
  - `g.Max(x => x.F)` / `g.Min(x => x.F)` → High/Low
  - `g.Sum(...)`, `g.Average(...)`, `g.Count()` (standard aggregates)

- Non‑aggregate computations (executed in C# hub)
  - In tumbling pipelines, non‑aggregate expressions are evaluated in the C# LINQ hub before emitting KSQL. This means you can use standard C# members like `Year/Month/Day/Hour/Minute/Second` directly on the bucket, for example:
    - `var y = g.WindowStart().Year;`
    - `new { Year = g.WindowStart().Year, Month = g.WindowStart().Month }`
  - This avoids ksqlDB projection compatibility issues and works regardless of server version.

 - Gap filling (via Tumbling parameter)
   - Enable continuation (carry-forward of Close across gaps) by specifying the Tumbling parameter: `Tumbling(..., continuation: true)`.
   - Continuation applies within the active session/timeframe. Combine with `TimeFrame<MarketSchedule>(..., dayKey: ...)` to anchor business-day boundaries.
   - Accept late records by tuning `grace:` alongside Tumbling (e.g., `grace: TimeSpan.FromMinutes(2)`).
   - See: [Tumbling-Definition](Tumbling-Definition) and [Tumbling-Schedule-Last](Tumbling-Schedule-Last) for details and examples.

- Date parts on window boundaries (Year/Month/Day/...)
  - Recommended: use C# date parts on `g.WindowStart()` as shown above; they are computed in‑process by the LINQ hub.
  - Optional: the builder can emit EXTRACT‑based mappings for non‑hub queries, but some ksqlDB versions limit such projections (see advanced_rules.md §4). Computing in C# is the portable path for tumbling.

Notes
- Include `WindowStart()` exactly once. Column name is arbitrary; the analyzer detects the expression.
- Configure business‑day boundaries with `TimeFrame<MarketSchedule>(..., dayKey: s => s.MarketDate)` when producing day/week/month bars.

## General (Non‑Tumbling) Expressions
- String
  - `ToUpper/ToLower` → `UPPER/LOWER`, `Substring`, `Replace`, `INSTR`, `TRIM`, `SPLIT`, `LPAD/RPAD`, `CONCAT`, helpers `Left/Right`.

- Numeric/Math
  - `ABS`, `ROUND`, `FLOOR`, `CEIL`, `SQRT`, `POWER`, `LOG`, `EXP` (use `LOG` when `LOG10` is unavailable on your ksqlDB version).

- Date/Time (TIMESTAMP)
  - `Year/Month/Day` → `EXTRACT(...)` or `DAYOFMONTH` as per registry.
  - `Hour/Minute/Second`, `DayOfWeek`, `DayOfYear`, `WeekOfYear(dt)` → `CAST(FORMAT_TIMESTAMP(...,'w','UTC') AS INT)` for portability.
  - `DATEDIFF` has no direct function; compute differences via timestamp arithmetic.

- JSON
  - `JSON_EXTRACT_STRING`, `JSON_RECORDS`, `JSON_ARRAY_LENGTH`, `JSON_KEYS` for string‑stored JSON payloads.

- Conditions/Conversion
  - `CASE WHEN`, `COALESCE`, `IFNULL`, `CAST`.

- Aggregates
  - `SUM/AVG/MIN/MAX/COUNT`, `COUNT_DISTINCT`, `TOPK/TOPKDISTINCT` (ranking requires additional design).

Limitations and policies
- HAVING: not supported by the C# Tumbling runtime; prefer emit‑time predicates or downstream filters.
- Mixed aggregates vs non‑aggregates: use `GROUP BY` (the builder validates this).

## References
- Function matrix: [Function-Support](Function-Support)
- DSL and bars (overview and recipes): chart.md
- Advanced rules (date‑part policy and compatibility): advanced_rules.md §4
- Configuration for timeframe topics: [Configuration-Reference](Configuration-Reference) (Topics), [Tumbling-Topics-Config](Tumbling-Topics-Config)
