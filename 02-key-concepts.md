# 02. Key Concepts

This chapter defines every term you will encounter when working with BRE. Keep this list handy. The terminology in the Salesforce docs is not always consistent.

## Decision Matrix

A Decision Matrix is a single-row exact-match lookup. You give it a combination of input values, and it returns the matching output row. There is no calculation, no range, no iteration.

Example: ProductCode plus Region maps to Price.

If multiple rows match, the first match wins. You control row priority by ordering.

A Decision Matrix cannot handle ranges. If you need "between 0 and 100 miles returns 1 day", use a Decision Table instead.

## Decision Table

A Decision Table is a multi-row lookup that supports range conditions. You give it input values, and it evaluates each row to find all matches. It can return one row or multiple rows.

Example: Distance in miles maps to ShippingDays. Each row can have a range like "101 to 500" for the Distance input.

Decision Tables are more flexible than matrices but slower at scale. A Decision Table with 100,000 rows will be slower than a Decision Matrix doing the same lookup.

## Expression Set

An Expression Set is a chainable calculation structure. It can combine multiple expressions, conditionally route logic, and pass results between steps. Think of it as a mini-flow inside BRE.

Expression Sets are useful when a single lookup is not enough. For example: look up a base price from a matrix, then apply a discount from a table, then calculate tax using a formula.

Expression Sets can call other Expression Sets, but nesting beyond 3 levels is not supported. If you need more, chain them sequentially instead.

## Rule

A Rule is the generic term for a configured piece of decision logic. In practice, developers use Rule to mean either a Decision Matrix or a Decision Table. The formal object name in the metadata is `OMNI_Rule` but this is rarely referenced directly in day-to-day work.

## Rule Set

A Rule Set is a named collection of Rules. It lets you group related rules under one umbrella and execute them together. This is useful when multiple rules apply to the same context, for example pricing, discounting, and shipping all in one order.

Rule Sets are optional. You can call individual rules directly from an IP or Flow without grouping them.

## Input Column and Output Column

Input columns define what data the rule receives when it is called. Output columns define what data it returns.

Input columns have a data type and a label. The label is what you map in the IP or Flow. The internal column name is derived from the label and used in the metadata.

Output columns work the same way. The caller receives a map of output label to value.

## Condition

A condition is a row-level matching rule within a Decision Table. A condition defines which input values or ranges match a particular output.

Conditions can be:
- Exact match: `CustomerTier = "Gold"`
- Range match: `DistanceMiles > 100 AND DistanceMiles <= 500`
- Pattern match: `ProductCode STARTS WITH "ELEC-"`

## Action

An action is what happens when a row matches. In a Decision Table, the action is the set of output column values for that row. In an Expression Set, an action can be an assignment, a lookup, or a conditional branch.

## Activation

Activation is the act of publishing a draft version as the live version. Until you activate, a rule does not respond to invocations. Activation is per-rule, not per-environment. A rule can be active in one org and draft in another.

Activation creates an immutable snapshot. You cannot edit an active version. To change an active rule, you edit the draft, then activate the draft.

## Version

Every time you save a draft, a new version is created. Versions are numbered sequentially. Every activation references a specific version.

You can view the version history from the BRE UI. You can roll back to a previous version by re-activating it.

## Simulation

Simulation is the test mode inside the BRE UI. It lets you enter input values and see what the rule returns, without activating and without a running caller. Simulation evaluates against the current draft, not the active version.

Use simulation to validate your rules before deployment. It is the cheapest and fastest way to catch errors.

## Input Map and Output Map

The input map is the connection between the caller and the BRE action. It defines which caller variables flow into which BRE input columns.

The output map is the reverse: which BRE output columns flow back to which caller variables.

In an Integration Procedure, you configure these on the action node in the canvas. In a Flow, the action element has input and output property editors.

## Omniscript

An Omniscript is a guided interview user interface built with OmniStudio. It is the most common BRE caller. An Omniscript can call an IP that contains BRE actions, or it can call BRE actions directly.

## Integration Procedure

An Integration Procedure (IP) is a server-side logic container in OmniStudio. It orchestrates data transformation, API calls, and BRE action calls. IPs are the recommended layer for calling BRE because they provide a clean separation between the UI (Omniscript) and the decision logic (BRE).

## Permission Set

BRE requires the "Rule Engine Designer" permission set (or a custom clone) to create and edit rules. Running rules does not require this permission set, but the calling user needs to be assigned a permission set that includes BRE execution rights.

## References

- [Salesforce Help: Set Up Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.set_up_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Help: Business Rules Engine Default Limits](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_default_limits.htm&language=en_US&type=5)
