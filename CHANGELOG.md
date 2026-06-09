# Changelog

All notable changes to the MCP Skillup Specification are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This specification is versioned by **dated protocol revisions** (`YYYY-MM-DD`),
mirroring the Model Context Protocol's revision scheme.

## [Unreleased]

- Collecting feedback on the Draft RFC.

## [2026-06-08] — Initial Draft

### Added

- First public Draft (Request for Comments) of the MCP Skillup Specification.
- `skills` server capability, negotiated at `initialize`, with optional
  `listChanged`, `search`, and `revision` fields.
- `SkillSummary` and `Skill` data types, with stable kebab-case `topic` as the
  primary key, `tools` linkage, and an advisory `estimatedTokens` budgeting hint.
- Methods: `skills/list` (paginated, metadata-only), `skills/get` (full body),
  and optional `skills/search` (ranked, tool-linked matches).
- `notifications/skills/list_changed` for registry invalidation.
- Progressive-disclosure discovery flow: list summaries → search → get body →
  call the linked tool, with bidirectional tool-error → skill hints.
- Recommended skill body structure (what / when / flow / mistakes / next steps).
- Security and privacy considerations: untrusted-content / prompt-injection
  handling, capability-scoped listing, no-secrets-in-bodies rule, and
  resource-exhaustion bounds.
- Conformance criteria and a worked end-to-end example.

[Unreleased]: https://github.com/hassard0/mcp-skillup/compare/v2026-06-08...HEAD
[2026-06-08]: https://github.com/hassard0/mcp-skillup/releases/tag/v2026-06-08
