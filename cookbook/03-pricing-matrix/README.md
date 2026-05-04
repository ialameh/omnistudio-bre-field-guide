# 03. Pricing Matrix

Chain multiple matrices and a Decision Table for a full pricing calculation. This example shows how to compose BRE rules to handle a real-world pricing scenario: base price lookup, tier discount, volume discount, and shipping.

## What you build

Four BRE components and one Integration Procedure:
1. `<ORG>_Base_Price_Matrix` -- Product category to base price.
2. `<ORG>_Tier_Discount_Matrix` -- Customer tier to discount percentage.
3. `<ORG>_Volume_Discount_Table` -- Quantity thresholds to additional discount.
4. `<ORG>_Shipping_Table` -- Distance to shipping days (from Cookbook 01).
5. `<ORG>_Full_Pricing_IP` -- Chains all four and computes the final price.

## Step 1. Base Price Matrix

| ProductCategory | BasePrice |
|-----------------|-----------|
| Electronics | 1000.00 |
| Furniture | 500.00 |
| Clothing | 50.00 |

## Step 2. Tier Discount Matrix

| CustomerTier | TierDiscount |
|--------------|--------------|
| Gold | 20.00 |
| Silver | 10.00 |
| Bronze | 0.00 |

## Step 3. Volume Discount Table

| QuantityMin | QuantityMax | VolumeDiscount |
|-------------|-------------|---------------|
| 1 | 5 | 0.00 |
| 6 | 20 | 5.00 |
| 21 | 100 | 10.00 |
| 101 | * | 15.00 |

## Step 4. Shipping Table (reuse from Cookbook 01)

| DistanceMiles | ShippingDays |
|--------------|--------------|
| 0 - 100 | 1 |
| 101 - 500 | 3 |
| 501 - 1000 | 5 |
| 1001 - * | 7 |

## Step 5. The Integration Procedure

```json
{
  "name": "<ORG>_Full_Pricing_IP",
  "omniType": "Integration Procedure",
  "omniSubType": "Pricing",
  "omniLanguage": "en_US",
  "elements": [
    {
      "elementName": "GetBasePrice",
      "type": "Decision Matrix Action",
      "target": "<ORG>_Base_Price_Matrix",
      "inputMap": { "ProductCategory": "%ProductCategory%" },
      "resultAlias": "BasePriceResult"
    },
    {
      "elementName": "GetTierDiscount",
      "type": "Decision Matrix Action",
      "target": "<ORG>_Tier_Discount_Matrix",
      "inputMap": { "CustomerTier": "%CustomerTier%" },
      "resultAlias": "TierDiscountResult"
    },
    {
      "elementName": "GetVolumeDiscount",
      "type": "Decision Table Action",
      "target": "<ORG>_Volume_Discount_Table",
      "inputMap": { "QuantityMin": "%Quantity%", "QuantityMax": "%Quantity%" },
      "resultAlias": "VolumeDiscountResult"
    },
    {
      "elementName": "GetShipping",
      "type": "Decision Table Action",
      "target": "<ORG>_Shipping_Table",
      "inputMap": { "DistanceMiles": "%DistanceMiles%" },
      "resultAlias": "ShippingResult"
    },
    {
      "elementName": "Calculate",
      "type": "SetValues",
      "inputMap": {
        "BasePrice": "%BasePriceResult.BasePrice%",
        "TierDiscountPct": "%TierDiscountResult.TierDiscount%",
        "VolumeDiscountPct": "%VolumeDiscountResult.VolumeDiscount%",
        "ShippingDays": "%ShippingResult.ShippingDays%"
      }
    },
    {
      "elementName": "ComputeFinalPrice",
      "type": "SetValues",
      "inputMap": {
        "TotalDiscountPct": "%TierDiscountPct% + %VolumeDiscountPct%",
        "DiscountedPrice": "%BasePrice% * (1 - %TotalDiscountPct% / 100)",
        "ShippingDays": "%ShippingResult.ShippingDays%"
      }
    }
  ]
}
```

## Step 6. Test inputs and expected outputs

| Input | Value |
|-------|-------|
| CustomerTier | Gold |
| ProductCategory | Electronics |
| Quantity | 25 |
| DistanceMiles | 250 |

| Output | Calculation | Value |
|--------|-------------|-------|
| BasePrice | Electronics | 1000.00 |
| TierDiscountPct | Gold | 20.00 |
| VolumeDiscountPct | 25 units | 10.00 |
| TotalDiscountPct | 20 + 10 | 30.00 |
| DiscountedPrice | 1000 * 0.70 | 700.00 |
| ShippingDays | 250 miles | 3 |
