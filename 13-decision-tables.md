# 13. Decision Tables

A Decision Table is a multi-row lookup that supports range conditions. You give it input values, it evaluates each row, and returns all matching rows. It is more flexible than a Decision Matrix but slower at scale.

Decision Tables are the right choice when your lookup involves "between" conditions or when multiple rows can match simultaneously.

## When to use a Decision Table

Use a Decision Table when:
- You need range conditions. For example, DistanceMiles between 101 and 500 returns 3 days.
- Multiple rows can match and you need all of them.
- One or more inputs are numeric ranges rather than discrete values.
- You need to return more than one result row to the caller.

Do not use a Decision Table when:
- All inputs are exact-match discrete values. Use a Decision Matrix.
- You need the fastest possible lookup for a large table. Matrices are faster.
- The table will exceed 100,000 rows. See the Performance section below.

## Designing a Decision Table

### Columns

Decision Tables have input columns and output columns. Input columns define what the table receives. Output columns define what it returns.

There is a limit of 30 input columns and 5 output columns per Decision Table. These are Salesforce limits. If you hit them, split the table into two and chain them in an IP.

### Rows

Each row has a condition and a set of output values. The condition defines when the row applies.

Conditions can be:
- Exact match: `CustomerTier = "Gold"`
- Range: `DistanceMiles > 100 AND DistanceMiles <= 500`
- Greater than, less than, between: multiple operators supported
- Pattern: STARTS WITH, CONTAINS, ENDS WITH for text

### Output rows returned

By default, a Decision Table returns all rows that match the input values. This is different from a Decision Matrix which returns only the first match.

You can configure the table to return only the first matching row if you prefer matrix-like behavior.

## Ranges and boundaries

Ranges are inclusive on both ends by default. A range of "101 - 500" matches 101 and 500. To make a range exclusive on one end, use a conditional expression instead of a simple range.

When a value falls exactly on a boundary, it matches the row with that boundary. Plan your boundaries to avoid overlap. For example, do not have "0 - 100" and "100 - 500" for the same column. The value 100 would match both rows.

Common convention: use closed ranges on the lower bound and open ranges on the upper bound where possible. "0 - 100" and "101 - 500" means 100 is in the first range, 101 is in the second, and there is no gap.

## The no-match case

If no row matches, the table returns an empty result. The caller receives nothing. Always handle this case explicitly in the IP or Flow.

## Performance at scale

Decision Tables slow down as row count increases. The lookup has to evaluate each row against the input. Above 100,000 rows, performance degrades noticeably.

Mitigations:
- Split the table by a high-cardinality dimension. For example, split by year and archive old rows.
- Use a Decision Matrix for exact-match lookups and keep the Decision Table only for range-based rules.
- Pre-filter the input data in the calling IP so that the table only evaluates relevant rows.
- Monitor execution time. If a table lookup takes more than a few hundred milliseconds, investigate the row count.

## Common mistakes

### Overlapping rows

Two rows that both match the same input. This is valid if you want multiple outputs, but confusing if you expect only one result. Design row conditions to be mutually exclusive unless multi-match is intentional.

### Using a table when a matrix would suffice

If all your conditions are exact match and you only need one result, use a Decision Matrix. It is faster and easier to read.

### Not handling the no-match case

The table returns an empty result when no row matches. If the caller does not handle this, the user sees nothing happen. Add a default row or an explicit fallback in the calling IP.

## References

- [Salesforce Help: Decision Table Data Limits](https://help.salesforce.com/s/articleView?id=ind.reference_decision_table_data_limits.htm&language=en_US&type=5)
- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
