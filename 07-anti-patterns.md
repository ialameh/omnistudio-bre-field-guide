# 07. Anti-Patterns

This chapter is a list of things that go wrong with BRE and how to avoid them. It is organized by what went wrong, not by BRE concept. Use it when you are debugging or when you want to write a rule that does not end up on this list.

## One massive rule for everything

The temptation is to build one Decision Table that handles every combination of every input. This is unmaintainable. When the business needs to change one rule, you are editing a table with 500 rows.

Break rules into focused pieces. Use an Integration Procedure to chain multiple matrices or tables together. This is what IPs are for.

## Nesting expression sets more than three levels deep

Expression Sets can call other Expression Sets. The limit is three levels. When you hit the limit, Salesforce throws a runtime error. If you are close to the limit, you will not know until you test.

If you need more than three levels, chain the expression sets sequentially in an IP instead of nesting them.

## Activating without simulation

Activating a rule without running the simulator first is like deploying code without running the tests. It works until it does not, and then you spend an hour finding the obvious mistake.

Always simulate first. Enter realistic inputs. Enter edge cases.

## Skipping the output map

The output map is easy to forget. The BRE action runs, the rule returns values, and then the IP or Flow silently discards them because nothing is mapped.

The symptom is: the rule works in simulation but the caller always gets empty output. Always check the output map.

## Modifying an active version directly

Some teams edit the active version directly in the BRE UI. This is not possible for good reason, but the error message is confusing: "This version is locked."

Create a new draft instead. Edit the draft. Activate the draft. The active version is immutable for a reason.

## Using text columns for things that are not text

If a BRE input column is Number, passing "123" from a text field causes silent type coercion that may not behave as you expect. Define data types correctly from the start and keep them consistent.

## Not planning for no-match results

Decision Tables and matrices return no match if no row conditions are met. The caller receives an empty result. The user sees nothing happen.

Handle the no-match case explicitly. In the IP, add a default branch that provides a fallback value or a meaningful error message.

## Decision Tables above 100,000 rows

Performance degrades above 100,000 rows. The lookup has to scan more rows. Latency goes up. Governor limits become a concern if the rule is called repeatedly in the same transaction.

If a table grows beyond 100,000 rows, split it. For example, split by year and archive old rows, or split by region.

## Hard-coding values in the caller

When a caller hard-codes discount percentages instead of looking them up in a matrix, you end up with business logic scattered across dozens of flows and IPs. The next time the discount changes, you update ten places instead of one.

Use the matrix. The slight additional complexity in the setup pays for itself the first time the business changes a rule without filing a developer ticket.

## Forgetting permission set assignment

The Rule Engine Designer permission set covers creating and editing rules. It does not automatically cover running rules. Users need a separate permission set that includes BRE execution rights.

If a rule works for one user and not another, check the permission set difference between them.

## References

- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
- [Salesforce Help: Decision Table Data Limits](https://help.salesforce.com/s/articleView?id=ind.reference_decision_table_data_limits.htm&language=en_US&type=5)
