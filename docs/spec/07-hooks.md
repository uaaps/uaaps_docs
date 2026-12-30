## 8. Hooks (Lifecycle Event Handlers)

Hooks execute shell commands at specific points in the agent lifecycle. They run **outside** the context window with zero token overhead.

### Universal `hooks.json` Format

```json
{
  "version": 1,
  "hooks": {
    "pre-tool-use": [
      {
        "matcher": "Write|Edit",
        "hooks": [{
          "type": "command",
          "command": "bash ${PACKAGE_ROOT}/hooks/scripts/validate.sh",
          "timeout": 30
        }]
      }
    ],
    "post-tool-use": [
      {
        "matcher": "Write|Edit",
        "hooks": [{
          "type": "command",
          "command": "npx prettier --write ${file}"
        }]
      }
    ],
    "stop": [
      {
        "hooks": [{
          "type": "prompt",
          "prompt": "Check if all tasks are complete. Context: $ARGUMENTS",
          "timeout": 30
        }]
      }
    ],
    "session-start": [
      {
        "hooks": [{
          "type": "command",
          "command": "bash ${PACKAGE_ROOT}/hooks/scripts/setup.sh"
        }]
      }
    ]
  }
}
```

### Unified Hook Events

| Universal Event | Agent Plugins 1.1 | Claude Code | Codex | Copilot | Cursor | Can Block? | Description |
|----------------|-------------------|-------------|-------|---------|--------|------------|-------------|
| `pre-tool-use` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `preToolUse` | `preToolUse` | **Yes** | Before tool execution |
| `permission-request` | N/A | `PermissionRequest` | `PermissionRequest` | `permissionRequest` | N/A | **Yes** | Permission dialog shown |
| `post-tool-use` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `postToolUse` | `postToolUse` | Feedback | After tool execution |
| `pre-prompt` | `UserPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | `userPromptSubmitted` | `beforeSubmitPrompt` | **Yes** / Copilot: No | Before prompt processed |
| `session-start` | `SessionStart` | `SessionStart` | `SessionStart` | `sessionStart` | `sessionStart` | Context inject | New session begins |
| `session-end` | N/A | `SessionEnd` | `SessionEnd` | `sessionEnd` | `sessionEnd` | Cleanup | Session terminates |
| `stop` | `Stop` | `Stop` | `Stop` | `agentStop` | `stop` | **Yes** | Agent finishes responding |
| `sub-agent-end` | N/A | `SubagentStop` | `SubagentStop` | `subagentStop` | `subagentStop` | **Yes** | Sub-agent finishes |
| `pre-compact` | N/A | `PreCompact` | `PreCompact` | `preCompact` | `preCompact` | No | Before context compaction |
| `notification` | N/A | `Notification` | N/A | `notification` | N/A | No | System notification |

> **Event names only.** Checked against vendor documentation on 2026-12-28. The table maps names and timing. Input payloads, results and blocking behavior differ between platforms, so a renamed hook is not a converted hook.
>
> **Copilot surfaces**: Copilot CLI supports all listed events. The Copilot cloud agent does not fire `notification`, and `permissionRequest` has no effect there.

### Hook Types

| Type | Description | Use Case |
|------|-------------|----------|
| `command` | Execute a shell command | Deterministic rules (lint, format, validate) |
| `prompt` | Query an LLM for context-aware decision | Stop/continue decisions, complex validation |

### Blocking Response Schema

For hooks that support blocking (`pre-tool-use`, `permission-request`, `pre-prompt`, `stop`):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "pre-tool-use",
    "permissionDecision": "allow|deny|ask",
    "permissionDecisionReason": "Reason shown to user or agent",
    "updatedInput": {}
  }
}
```

For `stop` / `sub-agent-end`:

```json
{
  "decision": "block",
  "reason": "Tests not yet executed"
}
```

#### Exit Code Convention

| Code | Behavior |
|------|----------|
| `0` | Success. JSON on stdout parsed for structured control. |
| `2` | Blocking error. `stderr` fed back to agent. |
| Other | Non-blocking error. Logged only. |

### Agent Plugins Hooks

An Agent Plugin (§10) declares hooks in `hooks.json` at its root. Tools MUST accept that file as defined by Agent Plugins 1.1 and MUST keep its handlers apart from UAAPS handlers.

| Aspect | UAAPS `hooks/hooks.json` | Agent Plugins `hooks.json` |
|--------|--------------------------|----------------------------|
| Handler | Shell command string | One executable token plus `args` |
| Exit code `2` | Blocks the action | Handler failure, not a decision |
| Denial | Exit code `2` or a JSON decision | Structured `deny` result with status `0` |
| `matcher`, `timeout`, type `prompt` | Supported | Not defined |

- Tools MUST NOT convert one format to the other implicitly.
- A tool that offers explicit conversion MUST preserve blocking behavior. When it cannot, it MUST treat the hook as unsupported on the target.

> **Security.** A blocking hook that is only renamed can stop blocking.

### Hook Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `matcher` | `string` | No | Regular expression for the tool name (§6). See Tool Matchers below. |
| `hooks[].type` | `string` | **Yes** | `"command"` or `"prompt"`. |
| `hooks[].command` | `string` | For `command` | Shell command. Receives JSON on stdin. |
| `hooks[].prompt` | `string` | For `prompt` | LLM prompt. `$ARGUMENTS` for input. |
| `hooks[].timeout` | `number` | No | Timeout in seconds. |

### Tool Matchers

`matcher` applies to `pre-tool-use`, `permission-request`, and `post-tool-use`.

- Tools MUST compare `matcher` with the UAAPS tool name (§6), not with the platform's own name.
- The expression MUST match the whole name, as if written `^(?:matcher)$`. `Edit` does not match `NotebookEdit`.
- An absent or empty `matcher`, or `*`, matches every tool.
- A tool without a UAAPS name is compared by its platform name.
- When tools convert a hook to a platform format, the converted matcher MUST fire for every call that the original matches. When it also fires for other calls, tools MUST emit a warning. For example, `Edit` becomes `Write` on Cursor and also fires for new files.
- When the platform cannot fire the hook for a matched tool, tools MUST treat the hook as unsupported on that platform (§10).

The payload of a running hook can contain the platform's own tool name. A script that reads `toolName` SHOULD accept the platform names in §6. Test fixtures use UAAPS names.

> **Security.** A matcher filters by tool, not by effect. A hook on `Write|Edit` does not see a file changed by a `Bash` command.

### Hooks Directory

```
hooks/
├── hooks.json           # REQUIRED — hook definitions
├── scripts/             # Shell scripts referenced by hooks
│   ├── validate.sh
│   ├── setup.sh
│   └── format.sh
└── tests/               # Hook tests (optional)
    ├── test-config.json
    ├── fixtures/        # Simulated event payloads
    │   ├── pre-tool-use-write.json
    │   └── stop-incomplete.json
    └── cases/
        ├── 01-pre-tool-block.yaml
        └── 02-post-tool-format.yaml
```

### Hook Testing

Hooks MAY include a `tests/` directory with **deterministic** test cases that verify hook scripts behave correctly for simulated lifecycle events. These tests use the `assert` runner — no LLM calls, no agent sandbox, CI-safe.

> **Eval-based testing** (LLM-judged, agent sandbox) lives in the top-level `evals/` directory. See [§ Evals](01-package-format.md#evals-evals) in the package format spec.

#### Test Config — `tests/test-config.json`

```json
{
  "version": 1,
  "timeout": 30,
  "env": {
    "HOOK_TEST": "true",
    "PACKAGE_ROOT": "."
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | `number` | **Yes** | Test config format version. Currently `1`. |
| `timeout` | `number` | No | Max seconds per test case. Default `30`. |
| `env` | `map<str,str>` | No | Environment variables injected during test runs. |

#### Fixture Payloads — `tests/fixtures/*.json`

Fixtures simulate the JSON event that a hook receives on stdin during real execution.

```json
{
  "hookEventName": "pre-tool-use",
  "toolName": "Write",
  "toolInput": {
    "file_path": "/src/app.ts",
    "content": "console.log('hello');"
  }
}
```

#### Test Case Format — `tests/cases/*.yaml`

```yaml
name: pre-tool-block-forbidden-path
description: Verify pre-tool-use hook blocks writes to protected directories
event: pre-tool-use
hook-index: 0
input:
  fixture: fixtures/pre-tool-use-write.json
  overrides:
    toolInput.file_path: "/etc/passwd"
expected:
  exit-code: 2
  stderr-contains:
    - "blocked"
    - "protected path"
  stdout-json:
    hookSpecificOutput:
      permissionDecision: deny
```

```yaml
name: post-tool-format-success
description: Verify post-tool-use hook runs formatter without error
event: post-tool-use
hook-index: 0
input:
  fixture: fixtures/pre-tool-use-write.json
expected:
  exit-code: 0
  not-contains:
    - "ERROR"
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Test case identifier. `[a-z0-9-]`, max 64 chars. |
| `description` | `string` | No | Human-readable description of what is tested. |
| `event` | `string` | **Yes** | Hook event to test (e.g. `pre-tool-use`, `stop`). |
| `hook-index` | `number` | No | Index of the hook group in the event array. Default `0`. |
| `input.fixture` | `string` | No | Path to a fixture JSON file (relative to `tests/`). |
| `input.overrides` | `map` | No | Dot-path overrides applied on top of the fixture. |
| `expected.exit-code` | `number` | No | Expected exit code from the hook script. |
| `expected.stderr-contains` | `string[]` | No | Substrings that MUST appear in stderr. |
| `expected.stdout-json` | `object` | No | JSON structure that stdout MUST match (deep partial match). |
| `expected.not-contains` | `string[]` | No | Substrings that MUST NOT appear in combined output. |

#### Running Hook Tests

```bash
aam test --hooks                          # Run all hook tests in current package
aam test --hooks --case 01-pre-tool-block # Run a single hook test case
aam test --hooks --event pre-tool-use     # Run tests for a specific event only
```
