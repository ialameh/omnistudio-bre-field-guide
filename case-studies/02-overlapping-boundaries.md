# Case 02: Overlapping Boundaries

## Context

A Decision Table looked up delivery timeframes based on order weight. The table had four rows with weight ranges. After a recent update, some weight values were returning two rows instead of one. The Omniscript was configured to display the first result, so it displayed a different timeframe than expected.

## Symptoms

Orders with a weight of exactly 50 kg showed two delivery options instead of one. The business team had started receiving complaints about inconsistent delivery promises. The Action Debugger showed the Decision Table returning two rows for that weight value.

## Initial hypothesis

The team suspected an activation problem. Perhaps the old version was still running and the new row ranges had not taken effect.

## What was actually wrong

The original table had these rows:

| WeightKgMin | WeightKgMax | DeliveryDays |
|-------------|-------------|--------------|
| 1 | 25 | 3 |
| 26 | 50 | 5 |
| 51 | 100 | 7 |
| 101 | * | 10 |

A recent update to handle a new product category had added a row:

| WeightKgMin | WeightKgMax | DeliveryDays |
|-------------|-------------|--------------|
| 40 | 60 | 4 |

This row overlapped with both the 3-5 day row and the 7-day row. Weight 50 kg now matched two rows: the 40-60 row (DeliveryDays: 4) and the 26-50 row (DeliveryDays: 5).

## What was done

1. Reviewed the Decision Table row definitions in the BRE UI.
2. Found the overlapping row at weight 40-60 kg.
3. Removed the overlapping row and instead updated the existing row that needed adjustment.
4. Reactivated the table.
5. Ran the smoke test with weight 50 kg and confirmed only one row was returned.

## What was learned

Decision Tables allow overlapping row conditions by design. Multiple rows can match the same input, and all matching rows are returned. If you need single-match behavior, configure the table to return only the first match, or design the row conditions to be mutually exclusive.

When adding a new row to a Decision Table, check whether its range overlaps with any existing range. The overlap may be intentional for multi-match scenarios, but it is a bug if single-match behavior is expected.

Use half-open ranges where possible: 1-25, 26-50, 51-100, 101-max. This avoids the ambiguity at boundary values.
