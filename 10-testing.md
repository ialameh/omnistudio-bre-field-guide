# 10. Testing

The testing strategy for BRE has three layers. Each layer catches different kinds of problems. Skipping any layer means bugs reach production.

## Layer 1: Simulation

Simulation is the fastest test. It runs inside the BRE UI against the draft version. It requires no code, no deployment, and no caller.

Run simulation for:
- Every input combination that maps to a business scenario.
- Boundary values: empty, zero, maximum, minimum.
- The no-match case: inputs that should return nothing.

Simulation does not test the caller integration. It only tests the rule definition. But it is the cheapest way to confirm the rule logic is correct before anything else.

## Layer 2: Integration Procedure test

Call the IP that contains the BRE action from a test class or from the REST API. This tests the full call chain: caller to IP to BRE action to response.

This layer catches:
- Input mapping errors between the caller and the rule.
- Output mapping errors between the rule and the caller.
- Data type mismatches that simulation cannot detect because simulation accepts loose types.
- Permissions: the test user must have the BRE execution permission.

Example test in Apex:

```apex
@IsTest
static void testDiscountMatrix_GoldElectronics() {
    Test.startTest();
    Map<String, Object> inputMap = new Map<String, Object>{
        'CustomerTier' => 'Gold',
        'ProductCategory' => 'Electronics'
    };
    Map<String, Object> outputMap = new Map<String, Object>();

    Map<String, Object> result = omniscriptCallingIP(inputMap, outputMap);

    Test.stopTest();

    // Assert the discount was returned
    Object discount = result.get('DiscountPercent');
    System.assertNotEquals(null, discount, 'DiscountPercent should not be null');
    System.assertEquals(20.00, discount, 'Gold/Electronics should return 20%');
}
```

## Layer 3: End-to-end test

Exercise the full user journey through the Omniscript or Flow that calls the IP. This layer catches:
- UI-level issues where the Omniscript does not pass correct values to the IP.
- Session state issues where the rule result is not handled correctly by the UI.
- Performance issues that only appear under load.

For Omniscripts, use the Preview mode with debug enabled. For Flows, use the Flow debugger.

## Test data requirements

BRE rules do not require special test data setup beyond the rows you define in the rule. The rule reads its own rows, not SOQL data.

However, the calling IP may query Salesforce data to build the input map. Ensure your test data includes the records the IP needs to look up the correct input values.

## What BRE testing cannot cover

BRE simulation cannot detect:
- Performance problems under load.
- Permission issues that only affect specific profiles.
- Integration failures when the rule calls an external service.
- Concurrency issues if multiple rules write to the same record in the same transaction.

These require load testing, profile-based testing, and integration testing respectively.

## Test matrix

For every decision table, document the minimum set of test cases:

| Input | Expected output |
|-------|-----------------|
| Exact match row | That row's output |
| Boundary value (low) | Correct row |
| Boundary value (high) | Correct row |
| No match | Empty/null |
| Multiple match (if supported) | Defined behavior |

## References

- [Trailhead: Get to Know Business Rules Engine](https://trailhead.salesforce.com/content/learn/modules/business-rules-engine/get-to-know-business-rules-engine)
- [Salesforce Developer Documentation: Testing Integration Procedures](https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/testing_integration_procedures.htm)
