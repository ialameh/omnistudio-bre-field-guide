# 03. Project Structure

BRE metadata lives in source control the same way as the rest of your Salesforce project. This chapter explains how to organize it and what to watch out for.

## Where BRE metadata lives

BRE components are stored as custom objects in the `OmniStudio` namespace (or `vlocity` in older orgs). When you retrieve them with the Salesforce CLI, they appear in:

```
force-app/
  main/
    default/
      objects/
        OMNI_Rule__c/
        OMNI_RuleSet__c/
        OMNI_Expression__c/
        OMNI_ExpressionSet__c/
        OMNI_DecisionMatrix__c/
        OMNI_DecisionTable__c/
```

Each object has fields for the configuration and version data. You also get related objects for the rows and columns.

In practice, the folder structure for BRE objects is deeper than most metadata. A single Decision Matrix with 50 rows can generate 60+ files across the parent object, the column definitions, the row definitions, and the row data.

## What to commit

Commit everything under `objects/` that has `OMNI_` in the path. These are your BRE rules.

Also commit the Integration Procedures and Omniscripts that call them, since those contain the action configurations that reference the BRE rules by name.

Do not commit draft versions you are not ready to activate. Once activated, a version is immutable, so it is safe to commit. Drafts are ephemeral.

## The problem with row-level metadata

Decision Tables with large row sets generate a large number of metadata files. A table with 10,000 rows generates 10,000 row definition files. This has two consequences:

1. Git operations on the `objects/` directory can become slow.
2. Merge conflicts on row files are common in teams.

Mitigations:
- Use a shallow clone (`--depth 1`) if you do not need history for BRE files.
- Agree in your team that row-level edits are done by one person at a time, or use a feature branch strategy where row files are owned by a specific person.
- Consider whether a table with 10,000 rows is the right architecture. See Chapter 13 (Decision Tables) for alternatives.

## Scratch org definition

Include OmniStudio in your scratch org definition file. Here is the minimum you need:

```json
{
  "orgName": "<ORG> OmniStudio Demo",
  "edition": "Developer",
  "features": ["Industries"],
  "settings": {
    "industriesSettings": {
      "enableOmniStudio": true
    }
  }
}
```

If `Industries` is not available in your environment, contact your Salesforce AE. Developer Edition orgs have it automatically.

## forceignore

Add BRE object paths to `forceignore` if you want to deploy rules selectively and avoid retrieving everything:

```
**/OMNI_Rule__c/**
**/OMNI_RuleSet__c/**
**/OMNI_Expression__c/**
**/OMNI_ExpressionSet__c/**
**/OMNI_DecisionMatrix__c/**
**/OMNI_DecisionTable__c/**
```

This is useful when you want to manage a subset of rules in source control and leave others managed-only in specific environments.

## Metadata API versus Flow API

BRE rules can be retrieved and deployed via both the Metadata API and the Flow API. The Salesforce CLI defaults to the Metadata API for most operations.

One known issue: some BRE components do not retrieve cleanly with `sf project retrieve start`. If you are missing rows or column definitions, try:

```bash
sf project retrieve start -x package.xml
```

where `package.xml` explicitly lists the BRE component types you want.

## Version files

Every BRE component has a version number. When you retrieve, you get all versions. When you deploy, you deploy all versions. There is no way to retrieve only the latest version.

This means your CI pipeline deploys all history. This is usually fine, but be aware that old versions are still in the target org and can be re-activated if someone needs to roll back.

## References

- [Salesforce CLI Project Deploy](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_plugins.meta/sfdx_cli_plugins/cli_project_deploy.htm)
- [Metadata API Developer Guide: OmniStudio Components](https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/omnistudio_metadata.htm)
