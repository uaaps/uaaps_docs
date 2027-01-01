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

# Tool access (platform-dependent)
tools:
  - file_read
  - file_write
  - shell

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
| `name` | `string` | **Yes** | Agent identifier. `[a-z0-9-]`, max 64 chars. MUST NOT start or end with `-` or contain `--`. |
| `description` | `string` | **Yes** | Role summary for automatic selection. |
| `version` | `string` | No | SemVer version of this agent definition. |
| `system_prompt` | `string` | **Yes** | Relative path to `system-prompt.md`. |
| `skills` | `string[]` | No | Artifact references (see below) to the skills this agent activates. |
| `commands` | `string[]` | No | Artifact references (see below) to the commands, including parameterized templates, this agent uses. |
| `tools` | `string[]` | No | Tool whitelist (platform-dependent). |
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
