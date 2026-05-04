# 18. CI/CD Recipes

This chapter provides concrete pipeline configurations for deploying BRE rules with GitHub Actions and GitLab CI. The patterns are the same as for other Salesforce metadata, with a few BRE-specific considerations.

## General considerations

BRE metadata deploys as standard Salesforce metadata. The challenges are:

1. Activation is manual. There is no API to activate as part of a pipeline. Plan for this.
2. Row-level files are numerous. Large Decision Tables generate thousands of files. Factor this into retrieval and deployment times.
3. Permission sets must be deployed separately.

## GitHub Actions recipe

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Salesforce CLI
        run: |
          npm install -g sf-cli
          sf --version

      - name: Authenticate to org
        run: sf org login jwt --username ${{ vars.PROD_USERNAME }} --jwt-key-file secrets/jwt.key --client-id ${{ secrets.CONNECTED_APP_CLIENT_ID }} --set-default

      - name: Deploy BRE metadata
        run: |
          sf project deploy start \
            --target-org production \
            --sourcepath force-app/main/default/objects/OMNI_DecisionMatrix__c \
            --sourcepath force-app/main/default/objects/OMNI_DecisionTable__c \
            --sourcepath force-app/main/default/objects/OMNI_ExpressionSet__c \
            --wait 10

      - name: Validate activation (manual step note)
        run: echo "BRE rules deployed as drafts. Navigate to Rule Engine app to activate."
```

The `--sourcepath` flags limit the deploy to specific BRE folders. Adjust to match your project structure.

## GitLab CI recipe

```yaml
image: node:latest

stages:
  - validate
  - deploy

sf-install:
  before_script:
    - npm install -g sf-cli

authenticate:
  stage: validate
  script:
    - sf org login jwt --username $PROD_USERNAME --jwt-key-file $JWT_KEY --client-id $CONNECTED_APP_CLIENT_ID --set-default

deploy-bre:
  stage: deploy
  script:
    - sf project deploy start --target-org production --sourcepath force-app/main/default/objects/OMNI_DecisionMatrix__c --sourcepath force-app/main/default/objects/OMNI_DecisionTable__c
  environment: production
```

## Selective deploy with forceignore

If you want to manage only a subset of rules in source control and leave others managed-only in specific environments, add BRE paths to `forceignore`:

```
**/OMNI_Rule__c/**
**/OMNI_DecisionTable__c/**
```

Then selectively include only the rules you want in source control by using `sf project deploy start --sourcepath` for specific files rather than whole directories.

## Post-deployment notification

Since activation is manual, it helps to notify the right people after a deployment. Add a notification step to your pipeline:

```yaml
- name: Notify activation needed
  run: |
    echo "BRE rules deployed. Activate at: https://<org>/lightning/$_{ { env.USER_NAME } }/omni设计师"
    # Replace with your actual Slack or Teams webhook
```

## Handling large Decision Tables in CI

If a Decision Table has 50,000+ rows, the row files can bloat your repository and slow down git operations. Consider:

- Shallow clone in CI: `git clone --depth 1` to avoid downloading history.
- Separate repo for BRE rules: keeps the main project lean.
- Sparse checkout: only retrieve the specific rules you need to deploy.

## Running tests in CI

Include IP test classes in your test suite. BRE rules are tested through their callers. If the IP test passes, the BRE integration is validated.

```bash
sf apex test run --test-level RunLocalTests --result-format human
```

## References

- [Salesforce CLI Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_plugins.meta/sfdx_cli_plugins/cli_project_deploy.htm)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
