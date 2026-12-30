# Security policy

## Reporting a vulnerability

Open a [private security advisory](https://github.com/brianpelow/weekly-platform-intelligence/security/advisories/new) rather than a public issue. Expect a first response within seven days.

## Scope

Fetches public feeds and commits the issue to this repository with the workflow's own token. Feed text is untrusted input: it is shown and linked, never executed. `OPENROUTER_API_KEY` is optional. When it is set, prompt text built from the inputs is sent to OpenRouter, a third party.

## Supported versions

Fixes go to the `main` branch. There are no maintained release branches.
