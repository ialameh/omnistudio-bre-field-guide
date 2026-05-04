# 02. Omniscript Integration

Call a BRE rule from an Omniscript via an Integration Procedure. This example builds on Cookbook 01 and adds a simple Omniscript that collects the inputs and displays the results.

## What you build

1. An Omniscript with three steps: Customer Info, Product Info, Results.
2. The Omniscript calls the `<ORG>_Pricing_IP` from Cookbook 01.
3. A FlexCard that displays the results.

## Step 1. Create the Omniscript

```json
{
  "omniType": "Omniscript",
  "omniSubType": "Pricing",
  "omniLanguage": "en_US",
  "name": "<ORG>_Pricing_Omniscript",
  "description": "Guided pricing interview with BRE discount lookup",
  "steps": [
    {
      "stepId": "CustomerInfo",
      "stepLabel": "Customer Info",
      "elements": [
        {
          "name": "CustomerTier",
          "type": "Select",
          "label": "Customer Tier",
          "required": true,
          "options": [
            { "label": "Gold", "value": "Gold" },
            { "label": "Silver", "value": "Silver" },
            { "label": "Bronze", "value": "Bronze" }
          ]
        }
      ]
    },
    {
      "stepId": "ProductInfo",
      "stepLabel": "Product Info",
      "elements": [
        {
          "name": "ProductCategory",
          "type": "Select",
          "label": "Product Category",
          "required": true,
          "options": [
            { "label": "Electronics", "value": "Electronics" },
            { "label": "Furniture", "value": "Furniture" },
            { "label": "Clothing", "value": "Clothing" }
          ]
        },
        {
          "name": "DistanceMiles",
          "type": "Number",
          "label": "Shipping Distance (miles)",
          "required": true
        }
      ]
    },
    {
      "stepId": "Results",
      "stepLabel": "Results",
      "elements": [
        {
          "name": "ResultBlock",
          "type": "DisplayBlock",
          "label": "Pricing Results",
          "children": [
            {
              "name": "DiscountDisplay",
              "type": "Output",
              "label": "Discount",
              "value": "%FinalDiscount%"
            },
            {
              "name": "ShippingDisplay",
              "type": "Output",
              "label": "Shipping Days",
              "value": "%ShippingDays%"
            }
          ]
        }
      ]
    }
  ],
  "actions": [
    {
      "name": "CalculatePricing",
      "type": "Integration Procedure",
      "target": "<ORG>_Pricing_IP",
      "inputMap": {
        "CustomerTier": "%CustomerTier%",
        "ProductCategory": "%ProductCategory%",
        "DistanceMiles": "%DistanceMiles%"
      }
    }
  ]
}
```

Save as `force-app/main/default/omniScripts/<ORG>_Pricing_Omniscript.int-meta.xml`.

## Step 2. Wire the Omniscript to the IP

The `CalculatePricing` action maps the Omniscript fields to the IP inputs. The IP calls the BRE rules internally and returns `FinalDiscount` and `ShippingDays`.

## Step 3. Add navigation

Configure the navigation to go from Step 1 to Step 2 to Step 3, with the action firing on the transition from Step 2 to Step 3.

## Step 4. Preview and test

Use the Omniscript Preview in the BRE UI or the OmniStudio designer. Enter Gold / Electronics / 250. Confirm the results show 20.00 and 3.

## Common issues

### The action never fires

Check the navigation configuration. The action must be associated with a step transition.

### Results are empty

Check the output field mapping in the Results step. The field names must match the IP output names exactly.

### The wrong version of the rule runs

If the rule was recently updated, the active version may not reflect the changes. Open the rule in the BRE UI and confirm the correct version is active.
