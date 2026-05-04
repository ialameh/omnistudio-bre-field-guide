# 01. Initial Rules

Build a discount Decision Matrix and a shipping Decision Table from scratch. This is the starting point for all other cookbook examples.

## What you build

1. A Decision Matrix that looks up a discount percentage based on customer tier and product category.
2. A Decision Table that looks up shipping days based on distance in miles.
3. An Integration Procedure that calls both and combines the results.

## Step 1. Create the Decision Matrix

1. Open the Rule Engine app.
2. Click New, then Decision Matrix.
3. Name it `<ORG>_Discount_Matrix`.
4. Add input columns:
   - `CustomerTier` (Text, required)
   - `ProductCategory` (Text, required)
5. Add output column:
   - `DiscountPercent` (Number, scale 2)
6. Add rows:

| CustomerTier | ProductCategory | DiscountPercent |
|--------------|----------------|-----------------|
| Gold | Electronics | 20.00 |
| Gold | Furniture | 15.00 |
| Gold | Clothing | 10.00 |
| Silver | Electronics | 10.00 |
| Silver | Furniture | 5.00 |
| Silver | Clothing | 2.00 |
| Bronze | * | 0.00 |

7. Click Activate.

## Step 2. Create the Decision Table

1. Click New, then Decision Table.
2. Name it `<ORG>_Shipping_Table`.
3. Add input column:
   - `DistanceMiles` (Number, required)
4. Add output column:
   - `ShippingDays` (Number)
5. Add rows with range conditions:

| DistanceMiles | ShippingDays |
|--------------|--------------|
| 0 - 100 | 1 |
| 101 - 500 | 3 |
| 501 - 1000 | 5 |
| 1001 - * | 7 |

6. Click Activate.

## Step 3. Create the Integration Procedure

This IP calls both rules and returns a combined result.

```json
{
  "OmniScriptType": "Integration Procedure",
  "OmniScriptSubType": "Pricing",
  "OmniScriptLanguage": "en_US",
  "name": "<ORG>_Pricing_IP",
  "description": "Combines discount lookup and shipping lookup",
  "elementGroups": [],
  "elements": [
    {
      "elementName": "DiscountLookup",
      "elementType": "omniBlock",
      "type": "Decision Matrix Action",
      "disOnTplt": false,
      "hasOutputs": true,
      "inputMap": {
        "CustomerTier": "%CustomerTier%",
        "ProductCategory": "%ProductCategory%"
      },
      "inputMapType": "var",
      "resultAlias": "DiscountResult"
    },
    {
      "elementName": "ShippingLookup",
      "elementType": "omniBlock",
      "type": "Decision Table Action",
      "disOnTplt": false,
      "hasOutputs": true,
      "inputMap": {
        "DistanceMiles": "%DistanceMiles%"
      },
      "inputMapType": "var",
      "resultAlias": "ShippingResult"
    },
    {
      "elementName": "AssembleResult",
      "elementType": "omniBlock",
      "type": "SetValues",
      "disOnTplt": false,
      "hasOutputs": true,
      "inputMap": {
        "FinalDiscount": "%DiscountResult.DiscountPercent%",
        "ShippingDays": "%ShippingResult.ShippingDays%"
      }
    }
  ]
}
```

Save this as `force-app/main/default/omniScripts/<ORG>_Pricing_IP.int-meta.xml`.

## Step 4. Test with simulation

Open the Discount Matrix in the BRE UI. Click Simulate. Enter CustomerTier: Gold, ProductCategory: Electronics. Verify the result is 20.00.

Open the Shipping Table. Enter DistanceMiles: 250. Verify the result is 3.

## Step 5. Test the IP end-to-end

Call the IP with these inputs:

```json
{
  "CustomerTier": "Gold",
  "ProductCategory": "Electronics",
  "DistanceMiles": 250
}
```

Expected outputs:

```json
{
  "FinalDiscount": 20.00,
  "ShippingDays": 3
}
```

## What comes next

This IP is the foundation for the pricing chain in Cookbook 03. The Omniscript integration in Cookbook 02 shows how to call this IP from a UI.
