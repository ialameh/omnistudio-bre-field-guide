# 05. Troubleshooting

When a BRE rule does not behave, the error usually surfaces at the caller level. The Omniscript shows an error, the Flow shows a fault, or the IP returns an unexpected null. None of these tell you the rule itself is the problem. This chapter gives you a systematic way to find the real cause.

## The layered diagnosis order

Always work from the outside in. Each step eliminates one layer.

### Step 1. Is the caller reaching the rule?

Check the caller's debug log or the Action Debugger in the Omniscript preview. Look for the moment the BRE action is invoked. If the action is never reached, the problem is in the caller's pre-conditions (for example, a previous step in the IP failed and halted execution).

If the caller reaches the action, note what inputs it is passing. Copy those exact values.

### Step 2. Does the rule return anything at all?

Go to the BRE UI and open the rule. Click Simulate. Enter the exact inputs from Step 1. Click Evaluate.

- If simulation returns a result: the rule is working. The problem is in the output mapping or the caller's handling of the result.
- If simulation returns no match: the inputs do not match any row in the active version.
- If simulation throws an error: the rule has a configuration problem.

### Step 3. Is the correct version active?

In the BRE UI, open the rule. Look at the Versions panel. Confirm the version you tested in simulation is the one marked Active.

If you recently activated a new version but forgot to update the caller's output map, the caller may still be looking for output columns by the old names.

### Step 4. Check input mapping in the caller

In the IP or Flow, open the BRE action node. Compare the input map one by one:

- Caller variable name on the left
- BRE input column name on the right

Spelling mistakes, case differences, and trailing spaces are common. BRE is case-sensitive for text columns.

### Step 5. Check data types

If the caller is passing "123" (text) and the BRE input column is Number, the rule may coerce it correctly or may not, depending on context. Verify the data type matches.

If the caller is passing a Date and the table row condition is a text comparison, the format matters. "05/01/2026" and "2026-05-01" do not match.

### Step 6. Check permission sets

If the rule is found in simulation but returns nothing in production, the calling user may not have the required permission. The Rule Engine Designer permission set is for editing. A different permission set covers execution.

Open the user's profile or permission set assignments. Look for a permission that includes "Rule Engine" or "BRE".

### Step 7. Check row data in the active version

In the BRE UI, open the active version of the rule. View the rows. Confirm the rows exist with the exact values you expect.

A common mistake: editing the draft but forgetting to activate. The active version still has the old rows.

## Common symptoms and their causes

### Symptom: No match when rows exist

Causes, in order of likelihood:
1. Draft is not activated. Active version has different rows.
2. Input mapping maps the wrong caller variable to the column.
3. Data type mismatch. Text versus Number, or Date format difference.
4. Leading or trailing spaces in text values. Use TRIM() in the caller or in the expression.
5. Case sensitivity. If the column is Text and the condition is case-sensitive, "Gold" does not match "gold".

### Symptom: Rule returns wrong output values

Causes:
1. Multiple rows match and the wrong row wins. Check priority ordering.
2. A different version is active. Check the Versions panel.
3. The output map in the caller is reading the wrong output column name.

### Symptom: Rule throws an error on invocation

Causes:
1. The rule references another rule that is inactive or missing.
2. An Expression Set in the rule chain has exceeded the nesting depth limit (3 levels).
3. A row in a Decision Table exceeds a limit (for example, a Date literal that is out of range).

### Symptom: Rule is slow

Causes:
1. Decision Table has more than 100,000 rows.
2. Expression Set has too many steps.
3. BRE invocations are being called in a loop rather than in bulk.
4. The calling Flow or IP is doing additional SOQL or callouts inside the same transaction.

## Tools for deeper investigation

### Action Debugger in Omniscript Preview

When previewing an Omniscript, click the debug icon next to the response. The Action Debugger shows the full request and response for each action, including BRE actions. This is the fastest way to see exactly what BRE received and what it returned.

### Developer Console and Debug Logs

Enable debug logs for the running user. Set the log level for OmniStudio to DEBUG. BRE actions write entries to the debug log showing which rule fired, which version, and what the inputs were.

### Execution Overview in Setup

Under OmniStudio settings, there is an Execution Overview view that shows recent rule invocations. This is useful for production investigation when you do not have a direct reproduction.

## References

- [Salesforce Help: Get Started with Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.get_started_with_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Developer Blog: Debugging BRE Integrations](https://developer.salesforce.com/blog)
