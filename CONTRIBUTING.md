# Contributing

Thanks for considering a contribution. The OmniStudio BRE Field Guide is built and maintained by people who hit these problems in production and wrote down what they learned. Every contribution that helps the next person is welcome.

## What contributions are welcome

- Fixes. Typos, broken links, outdated commands, factual errors.
- New case studies. Real incidents you have run into, anonymised.
- New cookbook examples. Worked-out patterns that fill a gap.
- Diagram improvements. Clearer SVGs, additional perspectives.
- Updates for newer Salesforce releases. When something the guide covers changes.

## What we ask you to keep

- Tone. Plain prose, conversational, technically precise.
- No em dashes. Use commas, parentheses, or sentence breaks.
- No marketing language. This is a working document, not a brochure.
- Concrete over abstract. Examples beat principles. Code beats prose.
- Generic, not project-specific. Anonymise org names, customer names, project names.

## How to contribute

1. Open an issue describing what you want to change.
2. Fork the repository.
3. Create a branch with a descriptive name.
4. Make your change.
5. Open a pull request.

## Conventions

### Markdown

- Plain markdown. No HTML unless necessary.
- Tables for reference data. SVGs for conceptual diagrams.
- Code blocks with language tags (`bash`, `apex`, `xml`, `json`, etc.).
- Sentence-case headings. No title case.

### File names

- Chapters use `NN-name-with-dashes.md` where NN is the chapter number.
- Diagrams use `descriptive-name.svg`, lowercase, dashes.
- Cookbook examples are folders with `NN-name/`.

### Diagrams

- SVG, hand-authored or generated from a tool that produces clean output.
- Embed via `![alt text](diagrams/name.svg)`.
- No embedded fonts. Use system fonts (`system-ui, -apple-system, ...`).

### Code samples

- Apex samples should be deployable as-is, with placeholders clearly marked.
- JSON should validate.
- `sf` commands should target the latest stable Salesforce CLI.

### Tone

Write like you are explaining to a colleague who is competent but unfamiliar with the specific topic.

Compare:
- "It is generally recommended that practitioners consider the implications."
- "Activate after every change. Trust the test, not the simulation."

The second version is the tone we are looking for.

## Adding a new case study

The structure is: Context, Symptoms, Initial hypothesis, What was actually wrong, What you did, What you learned.

Anonymise everything. Use "the team", "the org", or invented names. No real org names, customer names, or project codenames.

## Licensing

By contributing, you agree that your contributions will be licensed under CC BY 4.0.

## Getting help

Open an issue for questions. For broader Salesforce questions, the Salesforce Trailblazer Community is a better venue.

Thanks again for considering a contribution.
