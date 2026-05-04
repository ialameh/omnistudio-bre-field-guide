# 00. Quickstart

This is the fastest path I know to a working decision table and decision matrix in BRE. Fifteen minutes if you already have a BRE-enabled org and the Salesforce CLI installed. Half an hour if you do not.

We will build a pricing rule that looks up a discount percentage based on customer tier and product category. The point is not the business logic itself. The point is that you walk through every layer once, so the rest of the field guide makes sense in your bones.

![What you build in the quickstart](diagrams/quickstart-architecture.svg)

## What you need before you start

- A Salesforce org with OmniStudio BRE enabled. Developer Edition orgs come with BRE licenses. Enterprise, Unlimited, and Performance Editions require Salesforce to enable it.
- Salesforce CLI version 2.x or later. Check with `sf --version`.
- A code editor. Anything that handles XML and JSON is fine.

## Step 1. Verify BRE is enabled

In Setup, search for "Business Rules Engine". If it is not visible, you need to open a case with Salesforce support and ask them to enable the BRE license for your org.

Once enabled, you should see a "Rule Engine" app in the App Launcher.

## Step 2. Create a Decision Matrix

A Decision Matrix does a single-row exact-match lookup. We will use it to look up a discount percentage.

1. Open the Rule Engine app.
2. Click New, then Decision Matrix.
3. Name it `<ORG>_Discount_Matrix`.
4. Add two input columns: `CustomerTier` (Text) and `ProductCategory` (Text).
5. Add one output column: `DiscountPercent` (Number, scale 2).
6. Add these rows:

| CustomerTier | ProductCategory | DiscountPercent |
|--------------|----------------|-----------------|
| Gold | Electronics | 20.00 |
| Gold | Furniture | 15.00 |
| Silver | Electronics | 10.00 |
| Silver | Furniture | 5.00 |
| Bronze | Electronics | 0.00 |
| Bronze | Furniture | 0.00 |

7. Click Activate.

The matrix is now available to call from an Integration Procedure or a Flow.

## Step 3. Create a Decision Table

A Decision Table handles multi-row lookups with ranges. We will use it to calculate a shipping delay based on distance.

1. In the Rule Engine app, click New, then Decision Table.
2. Name it `<ORG>_Shipping_Delay_Table`.
3. Add one input column: `DistanceMiles` (Number).
4. Add one output column: `ShippingDays` (Number).
5. Add these rows with range conditions:

| DistanceMiles | ShippingDays |
|--------------|--------------|
| 0 - 100 | 1 |
| 101 - 500 | 3 |
| 501 - 1000 | 5 |
| 1001 - * | 7 |

6. Click Activate.

## Step 4. Create an Integration Procedure to call both

Create `force-app/main/default/omniTests/<ORG>_Pricing_IP.int-meta.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OmniScriptInstance xmlns="http://www.salesforce.com/soap/clove/33.0"
  type="Integration Procedure"
  subtype="Pricing"
  language="en_US">

  <OmniScriptSteps>
    <omniNode>
      <node>DiscountLookup</node>
      <action>Decision Matrix Action</action>
      <inputMap>
        <input from="CustomerTier"  to="CustomerTier"/>
        <input from="ProductCategory" to="ProductCategory"/>
      </inputMap>
      <resultAlias>DiscountResult</resultAlias>
    </omniNode>

    <omniNode>
      <node>ShippingLookup</node>
      <action>Decision Table Action</action>
      <inputMap>
        <input from="DistanceMiles" to="DistanceMiles"/>
      </inputMap>
      <resultAlias>ShippingResult</resultAlias>
    </omniNode>
  </OmniScriptSteps>
</OmniScriptInstance>
```

This is a simplified representation. The actual metadata format is larger, but the structure shows the two-action pattern you will use repeatedly.

## Step 5. Test with simulation

1. Open the Discount Matrix in the BRE UI.
2. Click Simulate.
3. Enter CustomerTier: Gold, ProductCategory: Electronics.
4. Click Evaluate.
5. Confirm the output is 20.00.

Do the same for the Shipping Table. Enter 250 miles. Confirm the output is 3.

## Step 6. Deploy to another org

```bash
sf project deploy start -d force-app/main/default
```

BRE metadata deploys as standard Salesforce metadata. The matrices and tables arrive in the target org as inactive drafts. You must activate each one manually in the BRE UI after deployment.

## What comes next

Read Chapter 1 (The Mental Model) to understand why BRE is structured the way it is. Then Chapter 4 (Starting Checklist) before you build your first real rule set.

## References

- [Salesforce Help: Get Started with Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.get_started_with_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Help: Decision Table Data Limits](https://help.salesforce.com/s/articleView?id=ind.reference_decision_table_data_limits.htm&language=en_US&type=5)
- [Trailhead: Get to Know Business Rules Engine](https://trailhead.salesforce.com/content/learn/modules/business-rules-engine/get-to-know-business-rules-engine)
