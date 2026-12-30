# Changelog

## [Unreleased]

## 2026-12-30

### Fixed
- Every issue was numbered 1.
- Relevance matched parts of words, and old items were not filtered out.

### Added
- Tests and a CI workflow.
- First architecture decision record: an issue contains only recent, relevant items.
- Security policy.

### Security
- GitHub Actions are pinned to commit hashes, and workflows run with read-only tokens unless a job needs more.
- The dependency lock file is committed, checked in CI and refreshed.

## [0.1.0] - 2026-05-02

### Added
- Weekly agent gathering from RSS, HackerNews, GitHub trending
- LLM scoring and brief generation via OpenRouter
- GitHub Discussions publisher via GraphQL API
- Archive of all briefs in repo
- Template fallback when no API key present