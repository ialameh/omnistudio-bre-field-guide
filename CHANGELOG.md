# Changelog

All notable changes to the OmniStudio BRE Field Guide are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.1.0] - 2026-05-04

### Added

- 18 chapters covering Quickstart through CI/CD Recipes
- 4 cookbook examples, 5 templates, 3 case studies
- 5 SVGs: quickstart-architecture, mental-model-layers, call-chain, decision-matrix-vs-table, expression-set-flow
- mkdocs site with GitHub Pages deploy workflow
- 4 cookbook examples (initial rules, Omniscript integration, pricing matrix, deployment)
- 5 templates (scratch org definition, permission sets, package manifest)
- 3 case studies (silent no-match, overlapping boundaries, expression nesting depth)
- mkdocs.yml configured with full navigation
- GitHub Actions deployment workflow
- .gitignore, CONTRIBUTING.md, CODE_OF_CONDUCT.md
- REFERENCES.md with canonical source index
- VERIFICATION.md with what was checked and what remains open
- LICENSE (CC BY 4.0)

### Known issues at v0.1.0

- No SVGs authored yet. Diagrams folder is present but empty.
- The metadata JSON examples in cookbook and templates are illustrative. They are not guaranteed to be deployable without adaptation to your specific org structure and namespace.
- Chapters 12, 13, and 14 (Decision Matrices, Decision Tables, Expression Sets) cover the declarative configuration but do not show the full XML metadata output from a real org. The examples are constructed from the documented structure, not retrieved from a live org.
