## 10. Cross-Platform Compatibility Matrix

### Artifact Support by Platform

Checked against vendor documentation on 2026-12-28. Support means that the platform reads the artifact in its own format and location; conversion can still be needed.

| Artifact | Claude Code | Cursor | Copilot | Codex | Standard | Confidence |
|----------|------------|--------|---------|-------|----------|------------|
| **Skills (SKILL.md)** | ✅ Native | ✅ v2.2+ | ✅ `.github/skills/`, plugin `skills/` | ✅ CLI+App | agentskills.io | Community |
| **Commands** | ✅ Native | ✅ Plugin `commands/` | ✅ `.prompt.md`, plugin `commands/` | ⚠️ Via skills (custom prompts are deprecated) | Package-defined | Official |
| **Agents** | ✅ Native (plugin `agents/*.md`) | ✅ Plugin `agents/` | ✅ `.agent.md` | ✅ `.codex/agents/*.toml` (outside plugins) | Package-defined | Official |
| **Rules / Instructions** | ✅ `CLAUDE.md` | ✅ `.cursor/rules/*.mdc` | ✅ `.instructions.md` | ⚠️ `AGENTS.md` | Package-defined | Official |
| **AGENTS.md** | ✅ | ✅ | ✅† | ✅ | agents.md | Official |
| **Hooks** | ✅ 35 events | ✅ 21 events | ✅ 14 events | ✅ 14 events | Package-defined, Agent Plugins 1.1 (5 events) | Official |
| **MCP Servers** | ✅ Native | ✅ Native | ✅ CCA + VS Code | ✅ Native | MCP Protocol | Official |
| **Agent Plugins 1.1** | ❌ Own plugin format | ⚠️ Skills and MCP; hook support is unclear | ✅ Copilot CLI | ✅ | agent-plugins.org | Official |
| **Plugin dependencies** | ✅ Native | ❌ Not documented | ❌ Not documented | ❌ Not documented | Package-defined | Official |

### Instruction File Compatibility

| File | Claude Code | Cursor | Copilot | Codex | Jules | Confidence |
|------|------------|--------|---------|-------|-------|------------|
| `AGENTS.md` | ✅ | ✅ | ✅† | ✅ | ✅ | Official |
| `CLAUDE.md` | ✅ | ✅* | ❌ | ❌ | ❌ | Official |
| `GEMINI.md` | ❌ | ✅* | ❌ | ❌ | ❌ | Community |
| `.cursor/rules/*.mdc` | ❌ | ✅ | ❌ | ❌ | ❌ | Official |
| `.github/copilot-instructions.md` | ❌ | ❌ | ✅ | ❌ | ❌ | Official |
| `.github/instructions/*.instructions.md` | ❌ | ❌ | ✅ | ❌ | ❌ | Official |
| `.github/agents/*.agent.md` | ❌ | ❌ | ✅ | ❌ | ❌ | Official |

> *Cursor reads `CLAUDE.md` and `GEMINI.md` as agent-specific instruction files alongside `AGENTS.md`.
>
> †GitHub Copilot reads `AGENTS.md` only in **Copilot Coding Agent** (autonomous agent) mode. Standard Copilot chat does not read this file.

### GitHub Copilot Artifact Types

| Artifact | Location | Format | Description |
|----------|----------|--------|-------------|
| **Repo instructions** | `.github/copilot-instructions.md` | Plain Markdown | Repository-wide guidance |
| **Path instructions** | `.github/instructions/*.instructions.md` | YAML frontmatter (`applyTo` glob) + Markdown | Path-scoped rules |
| **Custom agents** | `.github/agents/*.agent.md` | Markdown | Agent definitions (VS Code) |
| **Agent instructions** | `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` | Plain Markdown | Agent-specific instructions |

#### Path Instructions Example

```markdown
---
applyTo: "src/**/*.ts"
---

# TypeScript Standards
- Use strict mode
- Prefer interfaces over type aliases
```

### Platform Capability Discovery

Static compatibility matrices become outdated. To enable runtime discovery, platforms implementing UAAPS Level 2+ SHOULD expose a **capabilities object** queryable by packages and tools.

#### Capabilities Object Schema

```json
{
  "platform": "claude-code",
  "platform_version": "1.4.2",
  "uaaps_conformance_level": 2,
  "spec_version": "0.9.0",
  "supported_artifacts": ["skills", "commands", "agents", "rules", "hooks", "mcp"],
  "hook_events": [
    "pre-tool-use", "post-tool-use", "pre-prompt", "stop",
    "session-start", "session-end", "sub-agent-end",
    "permission-request", "pre-compact", "notification"
  ],
  "permissions_enforcement": {
    "fs": true,
    "network": true,
    "shell": true
  },
  "eval_headless": true,
  "resolver_version": 1
}
```

#### Capabilities Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `platform` | `string` | **Yes** | Platform identifier (e.g. `claude-code`, `cursor`, `copilot`, `codex`). |
| `platform_version` | `string` | **Yes** | Platform version string. |
| `uaaps_conformance_level` | `number` | **Yes** | Declared conformance level (1, 2, or 3). See §1 Conformance Levels. |
| `spec_version` | `string` | **Yes** | Highest UAAPS spec version supported. |
| `supported_artifacts` | `string[]` | **Yes** | Artifact types the platform can consume. |
| `hook_events` | `string[]` | **Yes** | Hook event names the platform fires. |
| `permissions_enforcement` | `object` | **Yes** | Which permission categories are enforced at runtime. |
| `eval_headless` | `boolean` | **Yes** | Whether the platform supports headless eval execution. |
| `resolver_version` | `number` | No | Dependency resolver version supported. Default `1`. |

#### Querying Capabilities

```bash
# CLI query
aam platform info
aam platform info --json

# Programmatic (within a hook or skill script)
# Read from well-known path: .agent-packages/.platform-capabilities.json
# Written by the platform on session start
```

Platforms MUST write the capabilities object to `.agent-packages/.platform-capabilities.json` at session start. Packages MAY read this file to adapt behavior based on platform support (e.g., falling back to `AGENTS.md` injection when hooks are unsupported).

#### Component Requirements at Install Time

Before installation, tools MUST compare the component types and hook events in the package with the target platform. `componentRequirements` (§3) determines the result.

| Situation | Behavior |
|-----------|----------|
| The platform lacks a `required` component type, or an event used by `required` hooks | The tool MUST stop the install with `UAAPS-E-CAPABILITY-REQUIRED` and name the component and the platform. |
| The platform lacks an `optional` component type or event | `aam install` emits a `WARN` that names what is ignored. Installation proceeds. |
| Support is unknown | The tool MUST report it as unknown and MUST NOT treat it as supported. |
| Missing permission enforcement | `aam install` emits a `WARN`: "Platform cannot enforce `<category>` permissions. Package runs with platform defaults." |
| Lower conformance level than package requires | `aam install` emits a `WARN` listing which features will be unavailable. |

### Agent Plugins Compatibility

UAAPS is a functional superset of [Agent Plugins 1.1](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md). An **Agent Plugin** is a package whose root contains `plugin.json` with a recognized Agent Plugins `$schema`. Tools MUST recognize version 1.1.0 and SHOULD recognize version 1.0.0.

#### Import

- Tools MUST accept every plugin that satisfies the declared Agent Plugins version, including one without `version` or with `.` in `name`.
- Tools MUST reject a plugin that Agent Plugins requires a client to reject (`UAAPS-E-AP-INVALID`).
- Tools and registries MUST preserve every file of the plugin byte for byte. They MUST NOT rewrite, reformat, rename, or remove any of them.
- Tools MUST preserve unknown top-level fields and all members of `extensions`, and SHOULD report unknown top-level fields.
- Tools MUST enforce the Agent Plugins path containment rules before they read or extract any file.
- An Agent Plugin MUST NOT need a UAAPS runtime on a platform that supports Agent Plugins and every component in the plugin.

#### Plugins With a UAAPS Manifest

`package.agent.json` is OPTIONAL for an Agent Plugin. When both manifests exist:

- `plugin.json` is authoritative for the fields it defines, and `package.agent.json` for everything else.
- The `version` values MUST be equal when both are present.
- The unscoped part of the UAAPS `name` MUST equal the plugin `name`, with every `.` replaced by `-`.
- A violation is an error (`UAAPS-E-AP-CONFLICT`).

Without `package.agent.json`, the defaults of `componentRequirements` apply, so hooks are `required`.

#### Export

- An imported Agent Plugin MUST be exported as its preserved files.
- When a tool exports another UAAPS package as an Agent Plugin, it MUST list every component it omits.
- Tools MUST stop the export when an omitted component is `required`.
- Data for UAAPS-only components MUST use the extension namespace `io.aamregistry`, in `extensions` and, for files, in the top-level directory `io.aamregistry/`.
- A tool MUST NOT claim that an exported package is a valid Agent Plugin unless it satisfies the Agent Plugins 1.1.0 schemas.
