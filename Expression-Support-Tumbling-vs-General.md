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

- Gap filling (optional, continuous mode)
  - `WhenEmpty((prev, next) => { ... })` to fill the next bucket from the previous finalized record.
  - The runtime performs HeartBeat + LEFT JOIN detection behind the scenes. See chart.md section 2.5.

- Date parts on window boundaries (Year/Month/Day/...)
  - You may project from the bucket, e.g., `Year(g.WindowStart())`, `Month(g.WindowStart())`, etc.
  - Translation uses EXTRACT/ksqlDB date parts via the Function Registry. Version note: some ksqlDB versions have limitations translating date parts in projections; see advanced_rules.md §4 for options (use hub/dayKey, upgrade ksqlDB, or switch to FORMAT_TIMESTAMP–based mappings).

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
