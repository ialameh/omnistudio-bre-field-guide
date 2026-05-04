# OmniStudio BRE Field Guide

A practical handbook for developers and architects who are building decision logic on the Salesforce OmniStudio Business Rule Engine. Written by people who hit these problems in production and wrote down what they learned.

The aim is simple: keep you out of the kind of trouble that costs a day or two and produces an error message that names the wrong layer.

## Who this is for

- Developers who are wiring BRE decision tables, decision matrices, and expression sets into Omniscripts, Integration Procedures, or Flows and need a checklist that prevents the obvious failure modes.
- Architects who are designing the broader decision logic layer and need to know which seams require deployment discipline, which require manual activation, and which silently diverge between environments.
- Tech leads who are setting up the team's first OmniStudio BRE project and want a baseline that survives the first round of "it works in my org but not in yours".

It is not a beginner's introduction to Salesforce or to OmniStudio. It assumes you know what an Integration Procedure is, what a decision table is, and what a business rule is meant to do.

## How to read it

Pick the chapter that matches what you are doing right now.

### Quickstart

| Chapter | Read it when |
|---------|--------------|
| [00. Quickstart](./00-quickstart.md) | You want a working decision table and matrix in 15 minutes, end to end. |

### Foundations

| Chapter | Read it when |
|---------|--------------|
| [01. The Mental Model](./01-mental-model.md) | You are starting on BRE and want the layered architecture in your head. |
| [02. Key Concepts](./02-key-concepts.md) | You want a concise definition of every term you will encounter. |
| [03. Project Structure](./03-project-structure.md) | You are setting up source control for BRE metadata. |
| [04. Starting Checklist](./04-starting-checklist.md) | You are about to build a new rule or rule set. Run through this first. |

### Operations

| Chapter | Read it when |
|---------|--------------|
| [05. Troubleshooting](./05-troubleshooting.md) | The rule is not firing and you need a structured way to find the broken layer. |
| [06. Release and Activation](./06-release-and-activation.md) | You are promoting rules from sandbox to production. |
| [07. Anti-Patterns](./07-anti-patterns.md) | You want to know what to avoid before you do it. |
| [08. Glossary](./08-glossary.md) | You see a term and want one paragraph of context. |

### Design and Engineering

| Chapter | Read it when |
|---------|--------------|
| [09. Security](./09-security.md) | You are designing rules that touch sensitive data. |
| [10. Testing](./10-testing.md) | You want a real testing strategy, not just a simulation pass. |
| [11. Observability](./11-observability.md) | You need to know what your rules are doing in production. |
| [12. Decision Matrices](./12-decision-matrices.md) | You need a single-row exact-match lookup. |
| [13. Decision Tables](./13-decision-tables.md) | You need a multi-row lookup with ranges. |
| [14. Expression Sets](./14-expression-sets.md) | You need chained calculations and conditional logic. |
| [15. Performance and Limits](./15-performance-and-limits.md) | The rule is slow, or you want to design within the budgets. |

### Reference and Migration

| Chapter | Read it when |
|---------|--------------|
| [16. FAQ](./16-faq.md) | You have a quick question and want a quick answer. |
| [17. Migration Guides](./17-migration-guides.md) | You are moving from legacy Vlocity calculation procedures, or from another platform. |
| [18. CI/CD Recipes](./18-cicd-recipes.md) | You want concrete pipeline configurations for GitHub or GitLab. |

### Worked Material

| Folder | What's in it |
|--------|--------------|
| [Cookbook](./cookbook) | Four end-to-end worked examples with all files: decision table, matrix, expression set, and deployment. |
| [Templates](./templates) | Copy-paste skeletons for scratch org definitions, permission sets, and metadata manifests. |
| [Case Studies](./case-studies) | Anonymised real incidents and how they were resolved. |

## The thirty-second version

If you only have time to remember three things, remember these.

1. BRE is layered, and the error messages do not tell you which layer broke. A single "Rule not found" can mean a missing activation, a wrong input map, a permission set issue, or a misspelled matrix name. Always work through the layers in order, cheapest first.

2. Authoring state is not runtime state. Saving in the BRE UI edits the draft. Simulation runs against the draft. Production runs against the activated version. Activate after every meaningful change.

3. Decision tables slow down above 100,000 rows. Split large tables, chain expression sets instead of nesting them deeper than 3 levels, and always simulate before you activate.

## Project status

This guide is at v0.1.0. Chapters 00 through 18 are drafted. Diagrams, cookbook examples, and case studies are in progress.

## License

Released under CC BY 4.0. Salesforce, OmniStudio, Vlocity, Industries, and related marks are trademarks of Salesforce, Inc.
