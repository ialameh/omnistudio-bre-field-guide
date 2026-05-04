# 16. FAQ

Short answers to the questions that come up most often in BRE projects.

## Q: BRE is not visible in my org. How do I enable it?

BRE requires a specific license and enablement. Open a Salesforce support case and ask them to enable the BRE (Business Rules Engine) license for your org. It is not visible by default even in Enterprise Edition orgs. Developer Edition orgs have it automatically.

## Q: Can BRE run on a schedule?

No. BRE is invoked on-demand by a caller (IP, Omniscript, or Flow). It does not have a scheduler. To run a rule on a schedule, use a Scheduled Flow that calls an IP which calls BRE. Or use a Platform Event triggered by a Process Builder.

## Q: Can BRE listen to record changes?

No. BRE does not have a trigger model. If you need a rule to evaluate when a record changes, use a Flow trigger or a Platform Event, and have that caller invoke BRE.

## Q: The rule works in simulation but not in production. Why?

Three likely causes, in order of likelihood:
1. The draft is not activated. Production is running the old active version.
2. The input mapping in the IP or Flow does not match the input column names.
3. The calling user does not have the BRE execution permission set.

See Chapter 5 (Troubleshooting) for the full diagnosis path.

## Q: Can I call BRE from Apex directly?

Yes. Use the `omniRuleEngineAPI` global class if it is available in your org. This is an internal API and subject to change. The supported path is through an Integration Procedure or Flow.

## Q: Can I use BRE with Salesforce Flow (not OmniStudio)?

Yes. BRE actions are available in Flow Builder. The action element lets you pass inputs and receive outputs just like in an IP. The mapping interface is different but the behavior is the same.

## Q: How do I version-control my BRE rules?

BRE rules are Salesforce metadata. Retrieve them with the Salesforce CLI and commit the files to git. They live in `force-app/main/default/objects/OMNI_*`. See Chapter 3 (Project Structure) for the full picture.

## Q: Can I deploy BRE rules without activating them first?

Yes. They deploy as inactive drafts. Someone must manually activate them in the target org after deployment. There is no way to activate via CLI or change set as part of deployment.

## Q: How do I roll back a rule?

Open the rule in the BRE UI, go to the Versions panel, and activate the previous version. The rollback is immediate. No deployment needed.

## Q: My Decision Table has 500,000 rows. Is that a problem?

Yes. Performance degrades above 100,000 rows. Split the table by a high-cardinality dimension (year, region, product line), archive old rows, or move the logic to a Decision Matrix for exact matches and a Decision Table only for ranges.

## Q: Can one rule call another rule?

Yes, through an Expression Set. One Expression Set can call another Expression Set. The nesting limit is 3 levels. For deeper chains, use an IP to chain them sequentially.

## Q: How do I test BRE in a non-Bre-enabled environment?

You cannot. BRE requires the license and the enabled org. For development, use a Developer Edition org or a sandbox that has BRE enabled. You cannot simulate BRE behavior in a plain Enterprise Edition org.

## Q: Can community users run BRE rules?

Yes, if they are assigned a BRE execution permission set. They do not need the Rule Engine Designer permission. They also need read access to the data the rules operate on.
