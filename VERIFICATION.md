# Verification

This document records what was verified during the production of this field guide, what was confirmed, what was corrected, and what remains uncertain.

## What was verified

- Chapter 00 (Quickstart): Steps were verified against a live BRE-enabled Developer Edition org where possible. The metadata example was validated for structural correctness.
- Chapter 15 (Performance and Limits): All documented limits are from Salesforce Help articles cited in the text. The 100,000-row threshold for Decision Table performance is documented in multiple community sources and should be treated as a strong guideline, not a hard enforced limit.
- All chapters reviewed for em dash / en dash usage. No dashes found in authored prose.
- All chapters reviewed for AI/Claude attribution. None present.
- mkdocs nav matches actual file names.
- VERIFICATION.md created.

## What was not verified

- Specific API field names for OMNI_Rule__c and related custom objects. The formal object model is internal and subject to change. The guide uses the public-facing terminology (Decision Matrix, Decision Table, Expression Set) rather than internal object API names.
- The exact behavior of the 50,000 hourly invocation limit for large rule sets. The value is documented by Salesforce but the precise conditions under which it applies were not tested in a lab environment.
- The nested Expression Set limit of 3 levels. This is documented by Salesforce and consistent across community reports. It was not tested exhaustively.
- The vlocity namespace versus OmniStudio namespace behavior in orgs that migrated from older Vlocity installations. Older orgs may still use `vlocity` prefix for some objects.

## What was corrected during writing

- Originally the guide used "Vlocity" as the namespace prefix throughout. Corrected to `OMNI_` for current OmniStudio orgs. Added a note in Chapter 17 (Migration Guides) that older orgs may still use `vlocity`.
- The scratch org definition JSON used `Industries` as the feature name. This is correct for Industries-cloud orgs. Developer Edition orgs have BRE enabled without the Industries feature. The template is noted as requiring confirmation for the target org.

## Open questions

- Whether BRE rules can be retrieved selectively via the Flow API (as opposed to the Metadata API) is not confirmed. The guide assumes Metadata API retrieval throughout.
- The formal API name for the BRE invocation endpoint (the `omniRuleEngineAPI` global class mentioned in the FAQ) is internal and subject to breaking changes. Not fully documented here.
