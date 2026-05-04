# 11. Observability

You cannot observe BRE rules directly in the Salesforce Developer Console or Setup menus the way you can observe Apex code. BRE sits behind the caller layer, and its invocations are mixed in with other OmniStudio activity. This chapter covers what you can see and what you need to build yourself.

## What you can see natively

### Execution Overview

In Setup, under OmniStudio settings, there is an Execution Overview view. It shows recent rule invocations: which rule fired, when, and for which user. This is useful for spot-checking that a rule is being called at all.

The level of detail is limited. You see the rule name and timestamp. You do not see inputs, outputs, or duration.

### Debug logs

BRE actions write entries to the Salesforce debug log when log levels are set appropriately. Set the log category for OmniStudio to DEBUG for the user you are tracing. The entries show when a BRE action starts and ends, the rule name, and the version.

To enable:
1. Open Developer Console for the target user.
2. Click Debug, then Change Log Levels.
3. Add a Logger Category for "OmniStudio" set to DEBUG.

Debug logs are verbose. Use them for one-off investigations, not for ongoing monitoring.

## What you need to build

### Structured logging

For production monitoring, log BRE invocations to a custom object. Capture:

- Rule name
- Version activated
- Input values (sanitised, no PII)
- Output values (sanitised)
- Timestamp
- Caller (IP name or Flow name)
- Duration (milliseconds)
- Result (success, no_match, error)

This turns BRE from a black box into a queryable dataset. You can build reports on which rules fire most, which have high no-match rates, and which are slow.

### The logging object

```apex
public with sharing class BREExecutionLog {
    public String ruleName;
    public String ruleVersion;
    public String callerName;
    public Long durationMs;
    public String inputJson;
    public String outputJson;
    public String result; // SUCCESS, NO_MATCH, ERROR
    public String errorMessage;
    public Datetime executedAt;
}
```

Write one record per BRE action invocation. Keep the JSON blobs small. Do not log full record payloads. A few key fields are enough for debugging and monitoring.

### Alerting on no-match rates

If a rule that normally returns matches starts returning no-match at a high rate, something changed: the input data, the active version, or the row data. Build a report or dashboard that flags when the no-match rate exceeds a threshold.

This is the fastest way to detect a broken rule before users report it.

## Performance monitoring

BRE actions contribute to the overall transaction time. In the calling IP or Flow, you can measure the time spent in each BRE action by capturing timestamps before and after the invocation.

If an IP calls multiple rules, timing each one individually tells you which rule is the bottleneck. This matters most for Decision Tables with large row counts.

## References

- [Salesforce Help: Business Rules Engine Integrations](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_integrations.htm&language=en_US&type=5)
