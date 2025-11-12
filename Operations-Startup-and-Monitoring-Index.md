Purpose: a hub page that separates “How to start”, “Observation events”, and “Lag monitoring/tuning”, and links to each.

## Recommended path
<<<<<<< HEAD
- Startup (How to): [Operations-Startup](Operations-Startup)
=======
- Startup (How to): [Operations-Startup](Operations-Startup) · Warmup: [Operations-Startup-Warmup](Operations-Startup-Warmup)
>>>>>>> 45508548de158400df84cf74fe6cc1326d4acaef
- Observation events and monitoring: [Observation-Events](Observation-Events)
- Lag monitoring and tuning: [Lag-Monitoring-and-Tuning](Lag-Monitoring-and-Tuning)

## Rationale (why split)
- Layers were mixed:
  - Startup is procedural (How to)
  - Observation/Lag mixed concepts, implementation details, and operational tips
- Links were thin: hard to see the flow “startup → monitoring setup → tuning policy”
- Code snippets (e.g., RowMonitor) are important but now live where they are most relevant

## Role of this page
- Acts as a single index to the three pages above
- Each page links back here for navigation
