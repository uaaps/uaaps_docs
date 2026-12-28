# UAAPS — Universal Agentic Artifact Package Specification

**AI agents need their own package infrastructure. UAAPS is the open standard to build it on.**

Skills, rules, hooks, commands, sub-agents, and MCP servers are a new kind of software. They mix instructions for a model with executable code, they run with the user's access, and each agent platform loads them in its own way. UAAPS defines how such packages are described, versioned, resolved, secured, and distributed, independently of any programming language, technology stack, or agent vendor.

[Read the introduction](spec/00-introduction.md) · [Implement UAAPS](guides/implementers.md) · [View on GitHub](https://github.com/uaaps/uaaps_docs)

---

## Why New Infrastructure?

Package systems such as npm and PyPI deliver code to a language runtime. An agent package is delivered to an agent, and that changes the requirements. An existing system would cover only part of them:

| An agent package needs | What UAAPS defines |
|---------|----------------|
| Installation into different agent platforms | [Component types and platform mapping](spec/09-compatibility.md) |
| A check that the platform supports what the package uses | [Component requirements](spec/09-compatibility.md#component-requirements-at-install-time), evaluated before install |
| Dependencies on agent packages, tools, and runtimes in any language | [Dependency resolution](spec/12-dependencies.md) and system dependency checks |
| The same result on every machine and in CI | [Lock file](spec/12-dependencies.md#133-lock-file-packageagentlock) with exact versions |
| Visible permissions and a verifiable publisher | [Permissions](spec/16-security.md#171-permissions-model) and [signing](spec/13-signing.md) |
| Distribution without a required language toolchain | [Registry](spec/11-packaging.md) over HTTP or in a plain directory |
| Proof that skills and hooks work | Deterministic `tests/` and LLM-judged `evals/` |

!!! note "Language- and technology-agnostic by design"
    The field is young and changes quickly. Tying it to one existing ecosystem now would build that ecosystem's assumptions into the standard. UAAPS reuses proven ideas, such as semantic versioning, lock files, and signatures, without requiring any particular package manager. A package can still declare the `pip`, `npm`, or system packages it needs.

## Works With Agent Plugins

UAAPS is a functional superset of [Agent Plugins 1.1](spec/09-compatibility.md#agent-plugins-compatibility), not a competing format. A valid Agent Plugin is accepted as it is, with every file preserved. UAAPS adds the layers around it: registry identity, dependencies, a lock file, permissions, and signatures.

---

## Quick Navigation

- **[Full Specification](spec/full.md)** — Complete specification in a single document
- **[Introduction & Principles](spec/00-introduction.md)** — Design goals and core principles
- **[Package Manifest](spec/02-manifest.md)** — `package.agent.json` schema reference
- **[Skills](spec/03-skills.md)** — The primary portable artifact
- **[Hooks](spec/07-hooks.md)** — Lifecycle event handlers
- **[Dependency Resolution](spec/12-dependencies.md)** — Lock files and version resolution
- **[Compatibility Matrix](spec/09-compatibility.md)** — Platform support at a glance
- **[Migration Guides](spec/10-migration.md)** — Migrating from Claude Code, Cursor, or Copilot
- **[Implementers Guide](guides/implementers.md)** — Getting started as a platform implementer

---

## Current Version

**0.9.0-draft** — See the [Changelog](changelog.md) for version history. The specification is a draft, and the public registry and the [AAM](https://github.com/spazyCZ/agent-package-manager) reference client are in development.

---

## Contributing

1. Read the [specification](spec/00-introduction.md)
2. Open an issue with feedback, edge cases, or missing scenarios
3. Submit a PR with spec improvements or examples
4. Test the [Skills Concentrator](https://github.com/spazyCZ/agent-package-manager)
