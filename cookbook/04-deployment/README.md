# 04. Deployment

Deploy rules to a new org, activate them, and verify they work in the target environment. This cookbook covers the full deployment lifecycle from source control to production verification.

## What you do

1. Retrieve and verify the BRE metadata in your project.
2. Deploy to a sandbox environment.
3. Activate rules in the sandbox.
4. Run end-to-end tests in the sandbox.
5. Deploy to production.
6. Activate in production.
7. Verify with a smoke test.

## Step 1. Verify source metadata

Before deploying, confirm all rules are present and named correctly:

```bash
# List all BRE objects in source
find force-app/main/default/objects -type d -name 'OMNI_*' | sort
```

For each rule, confirm the active version exists. You cannot see this from the CLI, so open the relevant folder and check for a `-active` version folder or file.

## Step 2. Deploy to sandbox

```bash
sf project deploy start \
  --target-org <SANDBOX_ALIAS> \
  --sourcepath force-app/main/default/objects/OMNI_DecisionMatrix__c \
  --sourcepath force-app/main/default/objects/OMNI_DecisionTable__c \
  --sourcepath force-app/main/default/objects/OMNI_ExpressionSet__c \
  --sourcepath force-app/main/default/omniScripts \
  --wait 10
```

The rules arrive as inactive drafts. This is expected.

## Step 3. Activate in sandbox

1. Log in to the sandbox.
2. Open the Rule Engine app.
3. For each rule, open it and click Activate.
4. Confirm the Version panel shows the correct version as Active.

There is no bulk activation option. Plan for 5-10 minutes of manual activation work per rule.

## Step 4. Run smoke tests

Call each IP or Flow that uses the new rules. Use the same test inputs from the cookbook examples. Confirm the outputs match.

```json
{
  "CustomerTier": "Gold",
  "ProductCategory": "Electronics",
  "Quantity": 25,
  "DistanceMiles": 250
}
```

Expected: DiscountedPrice 700.00, ShippingDays 3.

## Step 5. Deploy to production

```bash
sf project deploy start \
  --target-org production \
  --sourcepath force-app/main/default/objects/OMNI_DecisionMatrix__c \
  --sourcepath force-app/main/default/objects/OMNI_DecisionTable__c \
  --sourcepath force-app/main/default/objects/OMNI_ExpressionSet__c \
  --sourcepath force-app/main/default/omniScripts \
  --wait 15
```

Production deployment takes longer. Increase the wait time.

## Step 6. Activate in production

Activate each rule in the production BRE UI. This step requires a user with the Rule Engine Designer permission set and time set aside to click through each rule.

Do not skip activation. Rules do not run until activated.

## Step 7. Production smoke test

Run the same smoke test in production. Use the same inputs. Confirm the same outputs.

If outputs differ, the most likely cause is that the row data was not identical between environments. Open the rule in the production BRE UI and compare the row data against the cookbook expectation.

## What can go wrong

### Rule not found after deployment

The rule was not included in the source deploy. Add the rule's object folder to the `--sourcepath` list and redeploy. Or retrieve all OMNI objects with `sf project retrieve start -x package.xml`.

### Row data missing after deployment

BRE row data is deployed as metadata. If rows exist in the source but not in production, check that the row files were retrieved and committed. A shallow git clone may have missed them.

### Different results in production

Row data differs between environments. Activate the same rows in production. Or export the row data from the source org and reimport in the target org.

### Permission errors after deployment

Permission set assignments are not deployed with the rules. Assign the BRE execution permission set to the users who need to run the rules.
