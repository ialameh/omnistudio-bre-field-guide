# 04. Starting Checklist

Run through this before you build a new rule or rule set. It takes five minutes and prevents the most common mistakes.

## Pre-build checklist

### 1. Confirm BRE is enabled in the org

In Setup, search for "Rule Engine". If you do not see it, open a Salesforce support case. Do not assume it is there because other OmniStudio features are working.

### 2. Confirm the calling context

Know what will call the rule before you design it. The inputs, data types, and output mapping all depend on the caller.

- Integration Procedure: you configure input/output maps on the action node.
- Omniscript: same as IP, but the Omniscript also defines the data layer.
- Flow: use the BRE Action element from Flow Builder.

If you are unsure, start with an IP. It is the easiest to debug and the most reusable.

### 3. Decide: Decision Matrix or Decision Table

Use a Decision Matrix when:
- You need a single exact-match lookup.
- The inputs are all discrete values (no ranges).
- Performance matters and the lookup table is large.

Use a Decision Table when:
- You need range conditions.
- Multiple rows can match.
- You need to return more than one result row.

### 4. Define inputs before you build

Write down the exact input columns: names, data types, required or optional. Get these from the calling developer. If the caller maps a text value to a number column, the rule silently returns no match.

### 5. Define outputs before you build

Write down the exact output columns: names, data types, what the caller will do with each value. If the caller does not need a column, do not include it. Extra columns add maintenance burden for no benefit.

### 6. Estimate row count

If your table will have more than 100,000 rows, reconsider the architecture. Can you split into multiple tables? Can you use a matrix for exact matches and move ranges to a table?

### 7. Check permission requirements

Confirm the users who need to run the rule are assigned a BRE permission set. The calling user does not need Rule Engine Designer, but they need a permission set that includes BRE execution rights.

## Build-time checklist

### 8. Name things correctly

Use a naming convention from the start. BRE names appear in error messages and logs. A name like `PricingRule_v1` tells you nothing in production. A name like `GoldMemberElectronicsDiscount` does.

### 9. Set data types correctly

Text, Number, Currency, Boolean, Date. Mismatches between the input type and the data in the table are the most common cause of silent "no match" results. Double-check before you activate.

### 10. Test with simulation before activation

Enter realistic values. Enter edge cases: empty strings, boundary values, values just outside your expected range. The simulation tab is there for this.

### 11. Do not skip the simulation step

Simulation is fast. It runs against the draft. Activating and redeploying takes much longer. Catch errors in simulation.

## Post-activation checklist

### 12. Verify activation

Check the Versions panel in the BRE UI. Confirm the version you just activated is the one showing as Active.

### 13. Map outputs in the caller

After activation, the output column names are fixed. Update the output map in your IP or Flow if the caller references them by name.

### 14. Add a test case

Write a test class or Flow test that calls the rule with known inputs and asserts known outputs. See Chapter 10 (Testing) for the full approach.

### 15. Document the rule

Add a comment to the IP or Omniscript that calls the rule, referencing the rule name and the version. Future maintainers need to know where the decision logic lives.

## References

- [Salesforce Help: Set Up Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.set_up_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
