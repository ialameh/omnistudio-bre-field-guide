# 06. Release and Activation

Activation is the step most likely to be forgotten in a deployment. The rule works in your sandbox because you are looking at the draft. It silently fails in production because the draft was never activated. This chapter covers the full release process.

## The activation lifecycle

Every rule has a lifecycle:

1. Draft: you are editing it in the BRE UI.
2. Saved: the draft is stored but not active.
3. Activated: the draft becomes the live version.
4. Superseded: a newer version is activated; the old one remains retrievable but is not running.

You can have one active version at a time. You can have multiple saved drafts.

## Activation in the BRE UI

The simplest way to activate is in the BRE UI:

1. Open the rule.
2. Click the Activate button.
3. Confirm the version number.

Some organizations set up approval processes for rule activation. If your org requires approvals, you will see a Submit for Approval option instead of Activate directly.

## Activation via metadata

You cannot activate via the Salesforce CLI directly. Activation is always a UI action or an API call. This means:

- When you deploy a rule to production via change set or CLI, it arrives as a draft.
- Someone must log in and activate it in the production BRE UI.
- There is no way to automate activation as part of a CI pipeline.

This is a deliberate design. Activation is a business action, not a technical one. Someone should own the decision to flip a rule live.

## Version rollback

To roll back to a previous version:

1. In the BRE UI, open the rule.
2. Go to the Versions panel.
3. Find the version you want to reactivate.
4. Click Activate on that version.

The old version becomes active immediately. No deployment needed.

## What changes when you activate

Activating a new version does not kick existing sessions. Users who are already mid-session keep their snapshot. New sessions use the newly activated version.

This means you can activate safely during business hours for most rules. The exception is rules that affect financial calculations where consistency within a session matters.

## Pre-deployment checklist

Before you deploy a rule to a higher environment:

- [ ] Rule is activated in the source org.
- [ ] All rows are populated. Empty rows cause silent no-match results.
- [ ] Input and output columns match the caller's maps.
- [ ] Simulation was run with realistic values.
- [ ] A test class or Flow test exists that covers the rule.
- [ ] The calling IP or Flow has been updated if column names changed.

## Post-deployment checklist

After deploying a rule to a new environment:

- [ ] Rule appears in the BRE UI of the target org (it may arrive as a draft).
- [ ] Activate the rule in the target org.
- [ ] Run the simulation again in the target org with realistic values.
- [ ] Confirm the calling IP or Flow has the correct input/output maps for the new org.
- [ ] Notify users that the rule is live.

## Change management considerations

If your org uses Salesforce Flow for approvals, consider adding a manual approval step for rule activation in production. This is not built into BRE, but you can enforce it via a process or a governance checklist.

Treat rule changes like code changes: review, test, deploy, monitor.

## References

- [Salesforce Help: Get Started with Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.get_started_with_business_rules_engine.htm&language=en_US&type=5)
- [Salesforce Help: Set Up Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.set_up_business_rules_engine.htm&language=en_US&type=5)
