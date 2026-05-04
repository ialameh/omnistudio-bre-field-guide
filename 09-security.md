# 09. Security

BRE rules operate on data that passes through them. The security model controls who can see and edit rules, and what data the rules can access at runtime.

## Permission sets

BRE has two distinct permission sets with different purposes.

**Rule Engine Designer** -- Grants the ability to create, edit, and delete rules in the BRE UI. Users with this permission set can build and activate rules. This is a significant power and should be assigned conservatively.

**BRE Execution** -- Grants the ability to invoke rules at runtime. Users without this permission set cannot trigger rule evaluation, even if the caller IP or Flow exists.

Both are required for a user to do end-to-end rule development and testing. The designer permission covers UI work; the execution permission covers runtime.

For community users or API-only users, assign only the execution permission. They should not be creating or editing rules.

## Field-level security

BRE rules respect field-level security on the input data. If a calling IP or Flow passes a field that the running user cannot read, the rule receives the field as null or hidden.

This means a rule that works in an admin context can silently return different results for a standard user who does not have field-level read access to one of the input columns. Test rules under the same user context that runs them in production.

## Row-level security

BRE rules do not enforce row-level security directly. If a rule looks up Account data and the IP does not apply a filter, the rule can return data from Accounts the running user should not see.

Apply row-level security filters inside the IP before calling BRE, or use the `WITH SECURITY_ENFORCED` clause in any SOQL inside the calling IP.

## Sharing rules

When you deploy a rule to a new org, the permission set assignments are not automatically included. You must deploy permission sets separately, either as metadata or via a permission set group.

Review permission set assignments after every deployment to an environment.

## Audit trail

BRE does not have a built-in audit log for rule invocations. The Execution Overview in Setup shows recent invocations but not the full detail of what data was processed.

If you need a detailed audit trail, build it into the calling IP. Log the input values, output values, rule name, and timestamp to a custom object. This is especially important for rules that process financial data or regulated information.

## What BRE does not secure

BRE does not encrypt data at rest or in transit. It does not have built-in data loss prevention. It does not have field-level encryption awareness beyond standard Salesforce field encryption.

If you have a requirement to redact or mask specific fields before they reach a rule, handle that in the calling IP before the BRE invocation.

## References

- [Salesforce Help: Set Up Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.set_up_business_rules_engine.htm&language=en_US&type=5)
