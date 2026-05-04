# 15. Performance and Limits

BRE has hard limits set by Salesforce. Some are documented. Some are discovered in production. This chapter documents both kinds.

## Documented limits

| Limit | Value |
|-------|-------|
| Decision Table input columns | 30 |
| Decision Table output columns | 5 |
| Decision Table rows | 1,000,000 |
| Expression Set nesting depth | 3 levels |
| Hourly invocations (10,000+ rule tables) | 50,000 |

These are Salesforce-enforced limits. When you hit one, the operation fails with a specific error message.

## Performance-affecting thresholds

Beyond the hard limits, there are thresholds where performance degrades noticeably:

| Scenario | Threshold | Effect beyond threshold |
|----------|-----------|----------------------|
| Decision Table rows | 100,000 | Noticeable latency increase |
| Expression Set steps | 50 | Harder to debug, slower |
| BRE calls per transaction | 10 | Governor limit pressure |

These are not enforced. BRE will let you build a 500,000-row Decision Table. It will just be slow.

## What causes slow rules

### Large Decision Tables

The primary cause of BRE performance problems is Decision Tables with too many rows. The lookup scans rows sequentially until it finds a match. More rows means more scanning.

If a table grows past 100,000 rows, monitor the execution time in production. If average execution time exceeds 500ms for a single lookup, consider splitting the table.

### Nested Expression Sets

Each level of nesting adds overhead. Three levels of nesting at 50 steps each means 150 evaluations. A sequential chain in an IP would do the same work without the nesting overhead.

### Repeated invocations in a loop

If a Flow or IP calls the same BRE rule inside a loop (for each record), each invocation counts toward the transaction's governor limits. Use bulk design: call the rule once with a collection, not N times with individual values.

### Unoptimized input data

If the calling IP passes in a large data blob that the rule does not need, the entire blob is serialized and sent to BRE. This adds latency. Filter the input data in the IP before calling the rule.

## Bulk design for BRE

BRE actions in IPs and Flows are called with input maps. To call BRE in bulk:

1. Collect all the input values for all records in the calling process.
2. Call the BRE action once with the collection.
3. Receive the collection of results.
4. Distribute results back to each record.

This requires that the BRE rule supports collection inputs. Most do. The specific configuration depends on the rule design.

## Monitoring in production

Use the Execution Overview in Setup to check which rules are being called and how often. For detailed timing, build the structured logging described in Chapter 11 (Observability).

Set up a dashboard that shows:
- Average execution time per rule per day.
- No-match rate per rule per day.
- Invocation count per rule per day.

Spikes in no-match rate or execution time are early warning signs of a problem.

## CI/CD performance

In CI pipelines, deploying BRE metadata is not particularly slow. The bottleneck is usually the retrieval step if you are pulling a large number of row files.

Use `sf project deploy start --sourcepath` to deploy specific BRE components rather than retrieving everything. This is faster in pipelines and avoids pulling large row file sets that you do not need.

## References

- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
- [Salesforce Help: Decision Table Data Limits](https://help.salesforce.com/s/articleView?id=ind.reference_decision_table_data_limits.htm&language=en_US&type=5)
