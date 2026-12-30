# weekly-platform-intelligence

> A weekly executive brief on platform engineering, agentic AI, and regulated industry technology -- published every Monday by an autonomous agent.

![Weekly Brief](https://github.com/brianpelow/weekly-platform-intelligence/actions/workflows/weekly.yml/badge.svg)

## What it is

Every Monday at 09:00 UTC, an autonomous agent:

1. Gathers the last seven days of items from RSS feeds, Hacker News and GitHub
2. Scores items for relevance to platform engineering and regulated industries
3. Writes a short brief with a language model, or lists the matching items when no model is available
4. Publishes it as a GitHub Discussion
5. Archives it to this repo

**Follow this repo** to receive the brief in your GitHub notifications every Monday.

## Who it is for

Engineering leaders in regulated financial services and manufacturing who care about:

- Platform engineering and developer productivity
- Agentic AI and autonomous systems
- Compliance automation and AI governance
- DORA metrics, SRE, and operational excellence
- Regulatory developments: OCC, FCA, ECB, FFIEC, EU AI Act

## Correction, December 2026

Every brief published before this date is numbered "Issue #1", and most have no items. The relevance threshold needed about seven keyword matches in one headline, so almost nothing passed. The seven-day window was computed and never applied. The issue number came from an API query that GitHub rejected, and the code fell back to 1. All three are fixed and tested. The old briefs stay in the archive as they were published.

## Browse past issues

All briefs are archived in the [archive/](./archive/) directory and published as [GitHub Discussions](https://github.com/brianpelow/weekly-platform-intelligence/discussions).

## Related work

This brief is published by the author of a four-document strategy series on winning the AI era in regulated industries:

| Document | The argument |
|----------|-------------|
| [The Integrated Strategy](https://github.com/brianpelow/integrated-strategy) | How platform, org, and governance fit together |
| [Platform First](https://github.com/brianpelow/platform-engineering-thesis) | Why platform engineering is the AI prerequisite |
| [Engineering Operating Model](https://github.com/brianpelow/engineering-operating-model) | How to build the org that executes the strategy |
| [AI Governance Framework](https://github.com/brianpelow/ai-governance-framework) | Why 1:1 replay is paramount to staying in business |

## Sources

RSS feeds from Gartner, InfoQ, CISA, ACM, ThoughtWorks, Martin Fowler. HackerNews via Algolia API. GitHub trending repos filtered by platform engineering topics.

## License

Apache 2.0