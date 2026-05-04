# 17. Migration Guides

This chapter covers migrating to BRE from legacy Vlocity/OmniStudio calculation constructs, and migrating BRE rules between orgs.

## From legacy Vlocity Calculation Procedures

Vlocity (the predecessor to OmniStudio) had Calculation Procedures and Calculation Matrices. These have been superseded by Expression Sets and Decision Matrices. The new BRE components are more capable and the recommended path going forward.

### What changed

| Legacy | Current | Notes |
|--------|---------|-------|
| Calculation Procedure | Expression Set | More powerful, better chaining |
| Calculation Matrix | Decision Matrix | Single-row exact match |
| Calculation Table | Decision Table | Multi-row with ranges |

The legacy components are still available in current orgs but are in maintenance mode. Salesforce is not adding features to them. New development should use BRE components.

### How to migrate

1. Identify every legacy Calculation Procedure and Calculation Matrix in the org.
2. Rebuild each one as the equivalent BRE component. Test in a sandbox.
3. Update the callers (IPs, Omniscripts) to call the new components instead of the legacy ones.
4. Remove the legacy components after confirming the new ones work.

The migration is not automatic. There is no tool that converts legacy calculation metadata to BRE metadata. It is a manual rebuild.

### What carries over

The data in the rows carries over. You can export the row data from the legacy matrix or table and re-import it into the new component. The structure (inputs, outputs, conditions) is different and must be redesigned.

## From Flow-based decision logic

If you have decision logic built in Salesforce Flow and want to move it to BRE:

1. Identify the flows that contain lookup tables or conditional logic that belongs in BRE.
2. Build the equivalent Decision Matrix or Decision Table in BRE.
3. In the Flow, replace the manual lookup or conditional blocks with a BRE Action element.
4. Delete the old flow logic after testing.

BRE is not inherently better than Flow for all cases. Use BRE when you have reusable lookup tables that multiple callers share. Keep logic in Flow when it is specific to one flow and not reused.

## Between orgs

When moving BRE rules between orgs (sandbox to production, production to production):

### Via change set

Add the BRE objects to an outbound change set. The rule arrives as a draft in the target org. You must activate it manually in the target org.

### Via Salesforce CLI

```bash
sf project deploy start -d force-app/main/default
```

The rules arrive as drafts. Activate manually.

### Via packages

You can add BRE components to an unlocked package and install the package in the target org. Same behavior: they arrive as drafts and must be activated.

### Gotchas when migrating

- Permission set assignments do not migrate automatically. Deploy permission sets separately.
- Row data carries over exactly, including any mistakes. Validate the row data in the target org after migration.
- If the target org has a rule with the same name, the deployment may conflict. Resolve naming collisions before deploying.

## References

- [Salesforce Help: Migration from Vlocity Calculation Procedures](https://help.salesforce.com/s/articleView?id=ind.get_started_with_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Industries Reference: Business Rules Engine](https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/business_rules_engine.htm)
