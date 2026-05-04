# 01. The Mental Model

BRE is a decision logic engine. It lives inside Salesforce, it is declarative, and it runs when something calls it. The thing that calls it is usually an Integration Procedure, an Omniscript, or a Flow. BRE is never the trigger. It is always the responder.

Understanding this changes how you debug it.

## The three layers

BRE is not one thing. It has three distinct layers.

![The three BRE layers](diagrams/mental-model-layers.svg)

### Layer 1. The definition

This is what you build in the BRE UI. A Decision Matrix, a Decision Table, or an Expression Set. You configure input columns, output columns, rows, conditions, and formulas. None of this runs anything until something calls it.

The definition lives in the database as a set of custom objects. When you save, you are saving a draft. When you activate, you are publishing a version.

### Layer 2. The activation

Activation is a two-step process. First you save the draft. Then you click Activate. This creates an immutable version snapshot. You can have multiple versions side by side, but only one is live at a time per environment.

This versioning model matters for debugging. When something goes wrong, you need to know which version was active at the time.

### Layer 3. The invocation

Something in your org calls BRE. The caller passes input values and receives output values. The caller is responsible for mapping inputs to the BRE action and mapping outputs back to the calling context.

The most common callers are:

- Integration Procedure (IP) using the Decision Matrix Action or Decision Table Action elements
- Omniscript using the same actions
- Flow using the BRE Actions (available in Flow Builder)

If you are using a Flow, the action element handles the input/output mapping. If you are using an IP, you configure the mapping manually in the IP canvas.

## What BRE is not

BRE is not a trigger engine. It does not listen to record changes. It does not run on a schedule. It does not send outbound messages on its own. You must call it.

BRE is not a replacement for Validation Rules. Validation Rules run at the database level on save. BRE runs on demand from a caller. If you need something to fire automatically on record save, use a Flow trigger or a Platform Event, not BRE.

BRE is not a full programming language. Expression Sets can handle conditional logic, arithmetic, and lookups, but they are not loops or recursion. If you need complex iteration, write Apex and call that from an IP.

## The call chain

The full call chain looks like this:

![The BRE call chain](diagrams/call-chain.svg)

```
User clicks something
  -> Omniscript or Flow fires
    -> Integration Procedure runs
      -> BRE Action (Decision Matrix / Table / Expression Set)
        -> BRE evaluates inputs against activated version
          -> Returns output values
        -> IP receives output
      -> IP returns result to Omniscript or Flow
    -> Omniscript or Flow renders response to user
```

Each step in this chain is a potential failure point. Error messages at the Omniscript level often do not tell you that the real problem is two steps deeper, in the BRE action configuration.

## Versioning semantics

When you edit an active matrix, Salesforce creates a new draft alongside the existing active version. The active version continues to run until you explicitly activate the new draft. This means two things:

1. You can prepare changes in a sandbox without affecting production traffic.
2. Forgot to activate? The system keeps running the old version silently. There is no warning.

After you activate, the new version becomes the default for all new sessions. Existing sessions that are already running keep their snapshot.

## What this means for debugging

When a rule returns the wrong result, check in this order:

1. Are the inputs mapped correctly? (IP or Flow configuration)
2. Is the correct version active? (BRE UI, Versions panel)
3. Does the row exist in the active version? (BRE UI, simulate tab)
4. Are the data types correct? (Text versus Number, scale, precision)
5. Is the calling user licensed and permitted? (Permission set assignment)

Most "the rule is not working" issues are actually input mapping issues in the IP or Flow layer.

## References

- [Salesforce Industries Reference: Business Rules Engine](https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/business_rules_engine.htm)
- [Salesforce Help: Business Rules Engine Integrations](https://help.salesforce.com/s/articleView?id=ind.business_rules_engine_integrations.htm&language=en_US&type=5)
