# 12. Decision Matrices

A Decision Matrix is a single-row exact-match lookup. You give it a combination of key values, and it returns the matching row. The match is exact. There are no ranges, no conditions, no iteration. If more than one row matches, the first match wins.

Decision Matrices are the simplest BRE construct. Use them when you know all inputs are discrete values and you need a direct lookup.

## When to use a Decision Matrix

Use a Decision Matrix when:
- Every input is an exact value. For example, CustomerTier is "Gold" and ProductCategory is "Electronics".
- You need the fastest possible lookup. Matrices are faster than Decision Tables for equivalent row counts.
- You have one output or a fixed set of outputs that always apply together.
- You want a simple grid that business users can read and edit without training.

Do not use a Decision Matrix when:
- You need range conditions. Use a Decision Table.
- Multiple rows can match and you need all of them. Matrices return only the first match.
- The lookup key involves computation. Matrices do not evaluate formulas for the key. They just match.

## Designing a Decision Matrix

Start with inputs. Define every input column: the name, the data type, and whether it is required.

![Decision Matrix vs Decision Table](diagrams/decision-matrix-vs-table.svg)

Then define outputs. Define every output column: the name, the data type, and the scale for numbers.

Then add rows. Each row is one combination of inputs and their corresponding outputs.

Row order matters. The first match wins. Put the most specific rows at the top and the most general at the bottom.

Example: Discount by tier and category:

| CustomerTier | ProductCategory | DiscountPercent |
|--------------|----------------|----------------|
| Gold | Electronics | 20.00 |
| Gold | Furniture | 15.00 |
| Gold | * | 10.00 |
| Silver | Electronics | 10.00 |
| Silver | Furniture | 5.00 |
| Silver | * | 2.00 |
| Bronze | * | 0.00 |

The wildcard `*` means "any value not matched by a more specific row above it". This works for the fallback case only.

## Input and output mapping

In the calling IP or Flow, map caller variables to the matrix input columns by name. BRE matches on the names. Case sensitivity matters.

For the output, each output column becomes a field in the response map. If the matrix has `DiscountPercent` as an output column, the response will contain `DiscountPercent`.

## Common mistakes

### Assuming a row exists when it does not

The matrix returns no match if no row matches. The caller receives an empty result. Always handle the no-match case.

### Putting a wildcard in the wrong position

The wildcard `*` only works as a fallback for the rows above it. If you put `*` at the top of the matrix, it matches everything and the more specific rows below it are unreachable.

### Forgetting that text comparisons are case-sensitive

If the input is "gold" and the row is "Gold", they do not match. Normalise case in the caller before calling the matrix, or ensure the input data is already uppercase or title case.

## Performance

Decision Matrices are the fastest BRE construct. Lookup is a direct index scan. There is no iteration.

For very large matrices (above 500,000 rows), consider whether the matrix should be split into multiple smaller matrices by one of the input dimensions.

## References

- [Salesforce Help: Decision Table Data Limits](https://help.salesforce.com/s/articleView?id=ind.reference_decision_table_data_limits.htm&language=en_US&type=5)
- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
