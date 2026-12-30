# ADR 0001: An issue contains only recent, relevant items

**Status:** Accepted
**Date:** 2026-12-30

## Context

The newsletter published every week as "Issue #1", and most issues were nearly empty because its relevance filter matched parts of words and its date limit was not applied.

## Decision

1. Items must be from the last seven days.
2. Relevance matches whole words and needs a minimum score.
3. The issue number comes from the archive.
4. A quiet week is published as a quiet week.

## Consequences

Earlier issues stay in the archive as published, with a note in the README.
