## 6. Agents (Sub-agent Definitions)

Agents are **specialized personas** with domain expertise that can be selected automatically or manually. *(Note: This is distinct from `AGENTS.md`, which provides project-wide instructions).*

Agents are defined as a **directory** containing two files, which provides richer structured configuration than a single markdown file.

### Directory Structure

```
agents/
└── code-auditor/
    ├── agent.yaml        # REQUIRED — structured agent definition
    └── system-prompt.md  # REQUIRED — the agent's full system prompt
```

### `agent.yaml` Format

```yaml
name: code-auditor
description: "Security-focused code review agent"
version: 1.0.0

system_prompt: system-prompt.md    # Path to the system prompt file

# Skills this agent uses (resolved from package or dependencies)
skills:
  - pdf-tools                      # from this package
  - "@acme/code-review:lint-check" # from a declared dependency

# Commands this agent references
commands:
  - audit-finding                  # from this package

# Tool allowlist (see Tool Names)
tools:
  - Read
  - Edit
  - Bash

# Behavioral parameters
parameters:
  temperature: 0.3
  style: professional
  output_format: markdown
```

### `system-prompt.md` Format

```markdown
---
description: Security review specialist for vulnerability analysis
capabilities:
  - OWASP Top 10 detection
  - Dependency vulnerability scanning
  - Secret detection
  - Cryptographic implementation review
---

You are a security review specialist. When analyzing code:

1. Check for injection vulnerabilities
2. Verify authentication patterns
3. Review cryptographic implementations
4. Scan for hardcoded secrets
5. Assess dependency security

Provide severity ratings (Critical/High/Medium/Low) with remediation.
```

### `agent.yaml` Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Agent identifier. `[a-z0-9-]`, max 64 chars. |
| `description` | `string` | **Yes** | Role summary for automatic selection. |
| `version` | `string` | No | SemVer version of this agent definition. |
| `system_prompt` | `string` | **Yes** | Relative path to `system-prompt.md`. |
| `skills` | `string[]` | No | Artifact references (see below) to the skills this agent activates. |
| `commands` | `string[]` | No | Artifact references (see below) to the commands, including parameterized templates, this agent uses. |
| `tools` | `string[]` | No | Tool allowlist. See Tool Names below. |
| `parameters` | `map` | No | Behavioral parameters (temperature, style, etc.). |

### Artifact References

Entries in `skills` and `commands` MUST use one of these forms:

| Form | Meaning |
|------|---------|
| `name` | An artifact in the same package. A same-package match always wins. When there is none, tools MAY resolve a unique artifact of that name among **direct** dependencies and MUST emit `UAAPS-W-REF-IMPLICIT`. |
| `package:name` or `@scope/package:name` | The artifact `name` exported by the named package. The package MUST be declared in `dependencies`, `peerDependencies`, `optionalDependencies`, or the `dependencies` of an `extras` entry. |

- Tools MUST resolve references after package resolution, against the resolved package set.
- A qualified reference resolves to the declared dependency including its source (§13.1).
- An agent that references an optional dependency or an extra MUST degrade gracefully when that package is absent.

### Tool Names

UAAPS defines one set of tool names. Package authors SHOULD use these names in `tools` (this section), `allowed-tools` (§4), and hook `matcher` (§8). Names are case-sensitive. They match the names already used by the Agent Skills `allowed-tools` field.

| Name | Capability |
|------|------------|
| `Read` | Read a file |
| `Write` | Create or overwrite a file |
| `Edit` | Change part of an existing file |
| `Grep` | Search file contents |
| `Glob` | Find files by name pattern |
| `Bash` | Run a command in the platform's shell, including PowerShell |
| `WebFetch` | Fetch a URL |
| `WebSearch` | Search the web |
| `Agent` | Start a sub-agent |
| `mcp__<server>__<tool>` | One tool of the MCP server `<server>`, the key in `mcp/servers.json` (§9) |
| `mcp__<server>__*` | All tools of that MCP server |

#### The `tools` Allowlist

| Situation | Behavior |
|-----------|----------|
| `tools` is absent | The agent gets the platform's default tools. |
| `tools` has entries | The agent MUST NOT get a tool that no entry names. |
| `tools` is an empty list | The agent MUST NOT get any tool. |
| An entry is not in the table above | It is a platform-specific name. Platforms and tools that do not know it MUST ignore it with a warning. |

- An entry is a name only. It MUST NOT carry an argument pattern such as `Bash(git:*)`. Command and path limits belong in `permissions` (§17.1).
- Versions up to 0.9 used `file_read`, `file_write`, and `shell` in examples. Tools MUST read them as `Read`, as `Write` plus `Edit`, and as `Bash`, and SHOULD warn that they are deprecated.

#### Platform Tool Names

Checked against vendor documentation on 2026-12-29. ❌ means that the documentation names no equivalent.

| UAAPS | Claude Code | Copilot agent `tools` | Copilot hooks | Cursor hooks | Codex hooks |
|-------|-------------|-----------------------|---------------|--------------|-------------|
| `Read` | `Read` | `read` | `view` | `Read` | ❌ |
| `Write` | `Write` | `edit` | `create` | `Write` | `apply_patch` |
| `Edit` | `Edit` | `edit` | `edit`, `str_replace_editor`, `apply_patch` | `Write` | `apply_patch` |
| `Grep` | `Grep` | `search` | `grep`, `rg` | `Grep` | ❌ |
| `Glob` | `Glob` | `search` | `glob` | ❌ | ❌ |
| `Bash` | `Bash`, `PowerShell` | `execute` | `bash`, `powershell` | `Shell` | `Bash` |
| `WebFetch` | `WebFetch` | `web` | `web_fetch` | `WebFetch` | ❌ |
| `WebSearch` | `WebSearch` | `web` | `web_search` | `WebSearch` | ❌ Does not fire hooks |
| `Agent` | `Agent` | `agent` | `task` | `Task` | `spawn_agent` |
| `mcp__<server>__<tool>` | Same; `mcp__plugin_<plugin>_<server>__<tool>` for a server in a plugin | `<server>/<tool>` | Not verified | `MCP:<tool>` | Same |

> **No agent allowlist.** Cursor and Codex document no tool list for a custom agent. Cursor has only `readonly`. Codex agents inherit the sandbox of the parent session.
>
> **Cursor source.** Cursor's documentation now redirects to the Grok Build documentation, which still describes `.cursor/` files. The Cursor column comes from there.

#### Converting Tool Names

- Tools MUST translate names with the table above when they build for a platform or install in its native format. The files in the package itself MUST stay unchanged.
- When a platform name covers more than the requested tool, for example Copilot `edit` for `Write`, tools MUST emit a warning that names the added capability.
- When an entry has no equivalent, tools MUST omit it with a warning.
- Tools MUST NOT turn a declared `tools` list into an unrestricted agent. When no entry remains, they MUST write an empty list, or stop when the target reads an empty list as unrestricted.
- When the target has no allowlist for agents, tools MUST emit a warning that the restriction is not enforced. For Cursor, tools SHOULD also set `readonly: true` when `tools` contains none of `Write`, `Edit`, and `Bash`.
- On import, tools MUST replace a platform name with every UAAPS name that maps to it, and MUST keep a name without an equivalent unchanged.

### `system-prompt.md` Frontmatter Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | `string` | **Yes** | One-line role summary shown in agent listings and used for automatic agent selection. |
| `capabilities` | `string[]` | No | List of key capabilities for discovery and UI display. |

> **Legacy format**: A single `agent-name.md` file (without a separate `agent.yaml`) is also accepted for backward compatibility. In this case the frontmatter fields from the `system-prompt.md` table below apply directly to the single file.

### Platform Mapping

| Platform | Native Support | Migration |
|----------|---------------|-----------|
| Claude Code | ✅ Yes (`agents/` dir) | Direct |
| Cursor | ✅ Plugin `agents/` | Convert to a single Markdown agent file |
| GitHub Copilot | ✅ `.github/agents/*.agent.md` | Convert to `.agent.md` |
| Codex | ✅ `.codex/agents/*.toml` (outside plugins) | Convert to TOML with `name`, `description` and `developer_instructions` |
