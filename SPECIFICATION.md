# MCP Skillup Specification

**Protocol revision:** `2026-06-08`
**Status:** Draft (Request for Comments)
**Extends:** [Model Context Protocol](https://modelcontextprotocol.io) (MCP), revision 2025-03-26 or later

> This document specifies an **optional MCP extension**. A compliant MCP host or
> server is not required to implement Skillup. When implemented, it MUST conform
> to this specification.

---

## Abstract

The Model Context Protocol (MCP) lets a server expose **tools**, **resources**,
and **prompts** to a model-driven client. MCP tells a client *what* a server can
do, but it says nothing about *how* an autonomous agent should learn to use those
capabilities correctly before invoking them.

In practice, agents discover tool semantics by trial and error: they call a tool,
read an error, adjust, and retry. This wastes tokens, wastes wall-clock time, and
produces brittle, server-specific agent code.

**Skillup** is an MCP extension that lets a server publish **skills** — short,
structured, tool-linked lessons that teach an agent how and when to use a group of
the server's capabilities. Skills are designed for *progressive disclosure*: an
agent lists lightweight skill metadata, reads only the lessons it needs, and jumps
directly from a lesson to the correct tool call. Skillup turns "learn by 403" into
"learn before you call."

---

## Status of This Document

This is a Draft RFC. It is published for discussion and may change in
backward-incompatible ways until it reaches `Stable` status. Protocol revisions
are date-stamped (`YYYY-MM-DD`). Implementations MUST advertise the revision they
support (see [Capability Negotiation](#capability-negotiation)).

---

## 1. Conventions and Terminology

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this
document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they
appear in all capitals.

All messages defined here are [JSON-RPC 2.0](https://www.jsonrpc.org/specification)
requests, responses, and notifications, transported over an MCP session exactly as
specified by the base MCP protocol.

**Definitions:**

- **Skill** — A single, self-contained lesson that teaches one capability group of
  a server. A skill has structured metadata and a Markdown body.
- **Skill body** — The Markdown lesson text. Intended for a model to read, not a
  human end user, though it MAY be rendered for humans.
- **Topic** — A stable, unique, lowercase-kebab-case identifier for a skill (e.g.
  `getting-started`, `tables`, `oauth-providers`). The topic is the skill's primary
  key and MUST NOT change across revisions of the same skill.
- **Tool linkage** — The set of MCP tool names a skill teaches.
- **Skill registry** — The complete, ordered set of skills a server exposes.
- **Host / Client / Server** — As defined by base MCP.

---

## 2. Motivation

A typical autonomous agent connecting to an unfamiliar MCP server faces three
problems:

1. **Semantic opacity.** A tool's name and JSON Schema describe its *shape*, not
   its *correct use*, ordering constraints, idempotency, or common mistakes.
2. **Discovery cost.** `tools/list` may return dozens or hundreds of tools. Loading
   every description into context is expensive and degrades reasoning.
3. **No canonical workflow.** Multi-step operations ("create, then grant, then
   deploy") are not expressible in `tools/list`; the agent must infer ordering.

MCP **resources** can carry documentation, but resources are an undifferentiated
blob space with no notion of *which tools a document teaches*, *when to reach for
it*, or *what to read first*. MCP **prompts** are user-invoked templates, not a
self-service learning surface for the agent itself.

Skillup fills this gap with a first-class, tool-linked, progressively disclosed
lesson surface.

### 2.1 Non-goals

- Skillup is **not** a replacement for tool input schemas. Schemas remain the
  authoritative contract for tool arguments.
- Skillup is **not** a workflow execution engine. A skill may *describe* a
  multi-step workflow, but executing it is the agent's responsibility (or that of a
  separate extension).
- Skillup does **not** define human-facing documentation rendering, though hosts
  MAY render skill bodies for humans.

---

## 3. Capability Negotiation

A server that supports Skillup MUST declare it during `initialize`, under a new
`skills` capability key in `ServerCapabilities`:

```jsonc
{
  "capabilities": {
    "skills": {
      "listChanged": true,   // OPTIONAL: server emits list_changed notifications
      "search": true,        // OPTIONAL: server implements skills/search
      "revision": "2026-06-08"
    }
  }
}
```

- A server that exposes any skill MUST include the `skills` capability object.
- `listChanged` (boolean, OPTIONAL, default `false`) — if `true`, the server MAY
  emit `notifications/skills/list_changed`.
- `search` (boolean, OPTIONAL, default `false`) — if `true`, the server MUST
  implement [`skills/search`](#54-skillssearch).
- `revision` (string, OPTIONAL) — the Skillup revision the server implements. If
  omitted, the client MUST assume the earliest revision it is willing to support.

A client that intends to consume skills SHOULD declare a corresponding client
capability so the server MAY tailor responses:

```jsonc
{
  "capabilities": {
    "skills": { "revision": "2026-06-08" }
  }
}
```

If neither party declares `skills`, the server MUST NOT send Skillup notifications
and the client MUST NOT call Skillup methods.

---

## 4. Data Types

### 4.1 Skill metadata (`SkillSummary`)

Returned by `skills/list` and `skills/search`. Designed to be cheap to load in
bulk.

```jsonc
{
  "topic": "tables",                       // string, REQUIRED, stable unique id
  "title": "Working with tables",          // string, REQUIRED, short human title
  "summary": "Create tables, add columns, expose them over REST.", // REQUIRED, one line
  "category": "database",                  // string, OPTIONAL, grouping key
  "tools": ["create_table", "apply_migration", "describe_table"], // OPTIONAL
  "estimatedTokens": 420,                  // integer, OPTIONAL, body cost hint
  "version": "1.4.0",                      // string, OPTIONAL, semver of this skill
  "prerequisites": ["getting-started"]     // OPTIONAL, topics to read first
}
```

Field rules:

- `topic` MUST match `^[a-z][a-z0-9-]{0,63}$` and MUST be unique within a server.
- `summary` SHOULD be a single sentence and SHOULD NOT exceed 200 characters.
- `tools` MUST contain only names that appear (or will appear) in `tools/list`. A
  client MAY use this to map from a tool name back to the skill that teaches it.
- `estimatedTokens` is an advisory hint to let an agent budget context before
  fetching the body. Servers SHOULD populate it.

### 4.2 Skill (`Skill`)

Returned by `skills/get`. Identical to `SkillSummary` plus the body:

```jsonc
{
  "topic": "tables",
  "title": "Working with tables",
  "summary": "Create tables, add columns, expose them over REST.",
  "category": "database",
  "tools": ["create_table", "apply_migration", "describe_table"],
  "estimatedTokens": 420,
  "version": "1.4.0",
  "prerequisites": ["getting-started"],
  "body": "## Working with tables\n\nWhen you reach for this: ...\n\nTypical flow:\n1. ...\n\nCommon mistakes:\n- ...\n\nNext steps: read the `auth` skill.",
  "mimeType": "text/markdown"             // OPTIONAL, default "text/markdown"
}
```

- `body` (string, REQUIRED) — the lesson. It SHOULD follow the
  [recommended structure](#7-recommended-skill-structure).
- `mimeType` (string, OPTIONAL) — defaults to `text/markdown`. Servers SHOULD use
  Markdown; clients MUST be prepared to treat an unknown type as opaque text.

---

## 5. Methods

### 5.1 `skills/list`

Lists skill **metadata** (not bodies). Supports cursor pagination identical to base
MCP's pagination model.

**Request:**

```jsonc
{
  "jsonrpc": "2.0", "id": 1, "method": "skills/list",
  "params": {
    "cursor": "optional-opaque-cursor",
    "category": "database"               // OPTIONAL filter
  }
}
```

**Response:**

```jsonc
{
  "jsonrpc": "2.0", "id": 1,
  "result": {
    "skills": [ /* array of SkillSummary */ ],
    "nextCursor": "opaque-cursor-or-absent"
  }
}
```

- The server MUST return `SkillSummary` objects only. It MUST NOT include `body` in
  `skills/list` results. (Bodies are fetched on demand to preserve context.)
- If `category` is supplied, the server MUST return only skills in that category.
- Ordering SHOULD be stable and SHOULD place onboarding/foundational skills first.

### 5.2 `skills/get`

Fetches one full skill, including its body.

**Request:**

```jsonc
{
  "jsonrpc": "2.0", "id": 2, "method": "skills/get",
  "params": { "topic": "tables" }
}
```

**Response:** a single `Skill` object in `result`.

- If `topic` does not exist, the server MUST respond with a JSON-RPC error, code
  `-32002` (resource/skill not found), and a `message` naming the missing topic.
- The error `data` SHOULD include a `nearest` array of up to 3 valid topics with
  the smallest edit distance, to support agent self-correction.

### 5.3 `skills/list_changed` (notification)

If `capabilities.skills.listChanged` is `true`, the server MAY notify the client
that the registry changed:

```jsonc
{ "jsonrpc": "2.0", "method": "notifications/skills/list_changed" }
```

On receipt, a client SHOULD invalidate any cached `skills/list` result and re-list
before relying on skill metadata.

### 5.4 `skills/search`

OPTIONAL. Present only if `capabilities.skills.search` is `true`. Lets an agent
find the right skill (and therefore the right tool) by free-text query, without
loading every summary.

**Request:**

```jsonc
{
  "jsonrpc": "2.0", "id": 3, "method": "skills/search",
  "params": { "query": "how do I let users log in with google", "limit": 5 }
}
```

**Response:**

```jsonc
{
  "jsonrpc": "2.0", "id": 3,
  "result": {
    "matches": [
      {
        "topic": "oauth-providers",
        "title": "OAuth sign-in",
        "score": 0.91,                    // 0..1, server-defined ranking
        "tools": ["configure_oauth_providers"],
        "tip": "Start here to add Google/GitHub login."  // OPTIONAL one-liner
      }
    ]
  }
}
```

- `limit` (integer, OPTIONAL, default server-defined, e.g. 5) bounds the result
  count. The server MUST NOT return more than `limit` matches.
- `score` MUST be in the inclusive range `[0, 1]`; higher is more relevant.
- Matches MUST be returned in descending `score` order.
- The ranking algorithm is server-defined and out of scope for this spec.

---

## 6. Tool Linkage and Discovery Flow

Skillup is most valuable when the client wires skills into its tool-selection loop.
The RECOMMENDED agent flow is:

1. On connect, call `skills/list` and keep only the lightweight summaries in
   context (topic, title, summary, tools).
2. When the agent forms an intent ("add Google login"), call `skills/search` (if
   available) or scan summaries to find the relevant `topic`.
3. Call `skills/get` for that topic, read the body, then call the linked tool(s).
4. On a tool error whose `data` references a `topic`, fetch that skill and retry.

Servers SHOULD make tool linkage **bidirectional**: a tool's error responses MAY
carry a `skill` hint, e.g.:

```jsonc
{
  "code": "INVALID_ARGUMENT",
  "message": "slug must be lowercase-kebab-case",
  "data": { "skill": "apps", "fixHint": "use my-app, not my_app" }
}
```

This lets an agent recover by reading exactly the lesson that explains the failure.

---

## 7. Recommended Skill Structure

This section is non-normative guidance. A skill body SHOULD read like a senior
engineer briefing a new contractor, and SHOULD contain:

1. **What it is** — one or two sentences.
2. **When to reach for it** — the triggering intent.
3. **Typical flow** — the canonical ordered steps, naming the exact tools.
4. **Common mistakes** — the failure modes agents actually hit.
5. **Next steps** — links to related `topic`s.

Bodies SHOULD be short enough to orient an agent in well under a minute of reading
(as a rule of thumb, under ~200 lines / ~1,500 tokens). Long reference material
belongs in resources, not skills.

---

## 8. Caching and Freshness

- Clients MAY cache `skills/list` and `skills/get` results for the duration of a
  session.
- A client MUST treat a `notifications/skills/list_changed` as cache invalidation.
- A skill's `version` field, when present, MAY be used as a cache key; a changed
  `version` for an unchanged `topic` indicates the body or metadata changed.

---

## 9. Versioning

- The **protocol** is versioned by the dated `revision` string negotiated at
  `initialize`.
- An **individual skill** MAY carry a `version` (SemVer). The `topic` is the stable
  identity; `version` tracks content evolution.
- A server MUST NOT reuse a retired `topic` for unrelated content.

---

## 10. Security and Privacy Considerations

- **Untrusted content.** Skill bodies are model-readable instructions authored by
  the server operator. A malicious server could embed prompt-injection payloads in
  a skill body. Clients MUST treat skill bodies with the same caution as any other
  server-supplied content and MUST NOT grant them elevated authority over the
  host's own instructions. Hosts SHOULD make clear to the model that skill bodies
  are *reference material*, not commands from the user.
- **Capability leakage.** A server SHOULD scope `skills/list` results to the
  caller's authorization context, so that skills describing tools the caller cannot
  invoke are not disclosed. Returning a skill for an inaccessible tool is permitted
  but discouraged.
- **No secrets in bodies.** Servers MUST NOT embed credentials, tokens, or
  tenant-specific secrets in skill bodies; bodies are assumed cacheable and
  broadly readable within a session.
- **Resource exhaustion.** Servers SHOULD bound body size and `skills/list` page
  size to avoid context-flooding a client.

---

## 11. Relationship to Base MCP

| Base MCP primitive | Purpose | Why Skillup is distinct |
|--------------------|---------|--------------------------|
| `tools/list`       | Declares callable operations and their schemas | No pedagogy, ordering, or "when to use" |
| `resources`        | Arbitrary readable content | Untyped; no tool linkage or progressive metadata |
| `prompts`          | User-invoked templates | Triggered by the human, not self-served by the agent |
| **`skills`**       | **Self-served, tool-linked lessons for the agent** | **Discovery + pedagogy + tool linkage in one** |

Skillup is layered cleanly on top of base MCP and requires no changes to existing
tool, resource, or prompt behavior.

---

## 12. Conformance

An implementation is **Skillup-conformant** if it:

1. Declares the `skills` capability at `initialize` whenever it exposes ≥1 skill.
2. Implements `skills/list` (with pagination) and `skills/get` per §5.
3. Returns metadata-only results from `skills/list` (no bodies).
4. Implements `skills/search` **if and only if** it advertises `search: true`.
5. Emits `notifications/skills/list_changed` only if it advertises
   `listChanged: true`.
6. Honors the data-type field rules in §4.

---

## Appendix A. Worked Example

```text
→ initialize  (server advertises skills: { listChanged: true, search: true })
→ skills/list
←   [ {topic:"getting-started"}, {topic:"tables"}, {topic:"oauth-providers"}, ... ]
→ skills/search { query: "let users log in with google" }
←   matches: [ { topic:"oauth-providers", score:0.93, tools:["configure_oauth_providers"] } ]
→ skills/get { topic: "oauth-providers" }
←   { ...body: "## OAuth sign-in\nWhen to reach for this: ...\n1. call configure_oauth_providers ..." }
→ tools/call { name: "configure_oauth_providers", arguments: { ... } }
←   { ok: true }
```

The agent learned the correct tool and its usage in three cheap round trips,
without a single failed `tools/call`.
