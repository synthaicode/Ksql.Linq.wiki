# Hopping constraints

This page lists guardrails and known constraints for hopping pipelines.

## Required ordering

Hopping requires `GroupBy()` and must appear in the expected pipeline order.

## Join rules (validated)

Hopping join validation is enforced by unit tests:
- Supported: Stream-to-Table join (lookup) then `Hopping` and `GroupBy`
- Rejected: `Hopping` before join
- Rejected: Stream-to-Stream joins for this pipeline

See: `tests/Query/Dsl/HoppingJoinValidationTests.cs` in the main repository.

## Common pitfalls

- Missing `GroupBy()` after `Hopping(...)` (invalid aggregation pipeline)
- Expecting window bounds to be present in the value schema (they come from the windowed key by default)

