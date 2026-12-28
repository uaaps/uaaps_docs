# RFC: Agent Plugins 1.1 compatibility (UAAPS v0.9)

| | |
|---|---|
| Status | **Accepted** 2026-12-28, implemented in `0.9.0-draft` |
| Date | 2026-12-28 |
| Targets | UAAPS `0.8.0-draft`: §3 Manifest, §8 Hooks, §9 MCP, §10 Compatibility, §12 Packaging, §16 Validation |
| Reference | [Agent Plugins Specification 1.1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md) ("AP" below) |
| Decision | PO 2026-12-28: UAAPS is a functional superset of Agent Plugins. The first release covers unchanged import, compatibility tests and the client capability matrix. Export follows later. |

This RFC proposes changes only. It edits no normative rule. `§n` refers to heading numbers inside the UAAPS spec.

## 1. Summary

A valid AP 1.1 plugin becomes a valid input for UAAPS tools and registries without any change to its files.
UAAPS adds identity in a registry, dependencies, a lock file, permissions, signatures and further artifact types
around the plugin. It does not define a rival base format.

## 2. Motivation

AP 1.1 is supported by several major clients, but it defines no dependencies, permissions, signing or registry.
UAAPS defines these. Today a UAAPS tool cannot accept every AP plugin, for the reasons in the next section.

## 3. Gaps in 0.8.0-draft

| # | Area | AP 1.1 | UAAPS 0.8 |
|---|---|---|---|
| G1 | Version | OPTIONAL, SemVer RECOMMENDED | REQUIRED, SemVer only |
| G2 | Name | Allows `.`, forbids `--` | Forbids `.`, allows `@scope/name` |
| G3 | Metadata | `displayName`, object `author`, policy URLs, `extensions` | `author` is a string; the JSON Schema rejects the other fields |
| G4 | MCP file | `mcp.json`, key `mcpServers` | `mcp/servers.json`, key `servers` |
| G5 | Remote MCP | `streamable-http`, `sse`; no variable expansion in `url` or `headers` | `http`, `sse`; input variables in `headers` |
| G6 | Hooks file | `hooks.json`, 5 events | `hooks/hooks.json`, 10 events |
| G7 | Hook handler | One executable token plus `args` | Shell command string, `matcher`, `timeout`, type `prompt` |
| G8 | Skill `compatibility` | String, per Agent Skills | Map (addressed by RFC 0001) |
| G9 | Unsupported component | The client ignores it | §10 warns, and skips an unsupported hook event silently |

## 4. Proposed specification changes

### 4.1 Unchanged import (first release)

A package root that contains `plugin.json` with a recognized AP `$schema` is an **AP plugin**.

- Tools MUST accept every plugin that satisfies AP 1.1, including one without `version` or with `.` in `name`.
- Tools and registries MUST preserve every file of the plugin byte for byte. They MUST NOT rewrite, reformat or
  rename `plugin.json`, `mcp.json`, `hooks.json` or any other plugin file.
- Unknown top-level fields and members of `extensions` MUST be preserved. Tools SHOULD report unknown top-level fields.
- Tools MUST reject a plugin that AP requires a client to reject, and MUST enforce the AP path containment rules before
  they read or extract any file.
- `package.agent.json` is OPTIONAL for an AP plugin. When both files exist, `plugin.json` is authoritative for the
  fields it defines, and `package.agent.json` for everything AP does not define. A conflicting `name` or `version` is an error.

### 4.2 Registry identity (G1, G2)

The registry identity is separate from the plugin name and is stored outside the plugin files.

| Field | Type | Required | Description |
|---|---|---|---|
| `package` | `string` | **Yes** | Registry name, `@scope/name`. Assigned at import. |
| `version` | `string` | **Yes** | SemVer. Taken from `plugin.json` when it is valid SemVer, otherwise supplied by the importer. |
| `pluginName` | `string` | **Yes** | The unchanged `name` from `plugin.json`. |
| `pluginVersion` | `string` | No | The unchanged `version` from `plugin.json`, when present. |
| `treeDigest` | `string` | **Yes** | Digest over the sorted list of file paths and SHA-256 content digests. |

A tool MUST NOT derive one name from the other when it resolves or updates a package.

### 4.3 Manifest and component files (G3 to G7)

- §3 gains `displayName`, `privacyPolicyUrl`, `termsOfServiceUrl` and an object form of `author`.
- §9 accepts the AP `mcp.json` as an input format and adds `streamable-http`. `http` remains an alias.
- §8 accepts the AP `hooks.json` as an input format. Tools MUST keep AP handlers and UAAPS handlers apart and MUST NOT
  convert one to the other implicitly.

> **Security.** The two hook contracts differ. In UAAPS, exit code `2` blocks the action. In AP, any nonzero exit code is a
> handler failure and not a decision; a denial is a structured result. A blocking hook that is only renamed can stop
> blocking. Any future conversion MUST be covered by a test that proves the hook still blocks.

### 4.4 Required and optional capabilities (G9)

A package MAY mark each component as `required` or `optional`. An unmarked hook is `required`; every other unmarked
component is `optional` (PO decision 2026-12-28).

| Situation | Behavior |
|---|---|
| Target client lacks a `required` capability | The tool MUST stop the install and name the component and the client. |
| Target client lacks an `optional` capability | The tool MUST warn and MAY continue. |
| Support is unknown | The tool MUST report it as unknown and MUST NOT treat it as supported. |

The package manager or registry performs this check before installation, because an AP client ignores component
types it does not support.

### 4.5 Export (after the first release)

- An AP plugin exports as its preserved files, so the round trip is lossless by construction.
- A UAAPS package exports to AP only the parts AP can express. The tool MUST list every omitted component.
- Hook type `prompt` and the events without an AP equivalent cannot be exported.
- Data for UAAPS-only components in an exported plugin belongs under the AP extension namespace `io.aamregistry`, in
  `extensions` and, for files, in the top-level directory `io.aamregistry/` (PO decision 2026-12-28).

## 5. New validation rules (§16)

| Rule | Severity |
|---|---|
| `UAAPS-E-AP-INVALID`: `plugin.json` violates AP in a way AP defines as fatal | error |
| `UAAPS-W-AP-UNKNOWN-FIELD`: unknown top-level field in `plugin.json` | warning |
| `UAAPS-W-AP-COMPONENT`: a component file, server or handler is invalid and AP clients skip it | warning |
| `UAAPS-E-AP-CONFLICT`: `plugin.json` and `package.agent.json` disagree on a shared field | error |
| `UAAPS-E-CAPABILITY-REQUIRED`: the target client lacks a required capability | error |

## 6. Compatibility tests

The CI suite uses reference plugins and checks the published AP 1.1.0 schemas:

1. Minimal plugin: `$schema` and `name` only.
2. Name with a period, no version, and a version that is not SemVer.
3. All metadata fields, `extensions` data and an extension directory.
4. Skills, every MCP transport, and all five hook events.
5. Unknown top-level field: accepted, reported, preserved.
6. Invalid plugins: missing `name`, a path or link that escapes the root.
7. For every accepted plugin: import, publish, download, then compare all files byte for byte.

"Fully compatible with Agent Plugins" SHOULD NOT be claimed publicly before this suite passes.

## 7. Open questions

- Q1: Resolved 2026-12-28: the extension namespace is `io.aamregistry`.
- Q2: Resolved 2026-12-28: an unmarked hook is `required`, every other unmarked component is `optional`.
- Q3: AP lists dependencies, permissions, provenance and enterprise controls as future considerations. How does UAAPS
  migrate if AP standardizes them?
