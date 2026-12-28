# 📦 UAAPS — Universal Agentic Artifact Package Specification

> **Version:** 0.9.0-draft &nbsp;|&nbsp; **Status:** 🌐 Open Standard, seeking collaborators

**AI agents need their own package infrastructure. UAAPS is the open standard to build it on.**

Skills, rules, hooks, commands, sub-agents, and MCP servers are becoming a new kind of software. They mix instructions for a model with executable code, they run with the user's access, and each agent platform loads them in its own way. This is a fundamental change in what a package is, and no existing package system was designed for it.

UAAPS (Universal Agentic Artifact Package Specification) defines how these packages are described, versioned, resolved, secured, and distributed. It is not tied to any programming language, technology stack, or agent vendor.

---

## 🚧 The Problem

Open formats such as [Agent Skills](https://agentskills.io) and [Agent Plugins](https://github.com/agentplugins/agent-plugins-spec) are settling what an agent component looks like. What happens around the component is still unsolved:

- **No shared identity or versions.** Skills are copied between repositories, and nobody can tell which copy is current.
- **No reproducibility.** Without a lock file, an agent can behave differently on your laptop and in CI.
- **No dependency model.** A package cannot state which other agent packages, tools, or runtimes it needs.
- **No common trust layer.** Packages can contain executable scripts, yet there is no shared way to declare permissions or verify who published them.
- **No safe composition.** Two packages can carry conflicting instructions or names without any warning.
- **No standard tests.** Broken skills and hooks are often discovered only when someone uses them.

---

## 🧱 Why New Infrastructure

It is tempting to put agent packages into npm, PyPI, or another existing system. Those systems do their own job well, but they answer a different question: how to deliver code to a language runtime. An agent package is delivered to an agent, and that changes the requirements.

| An agent package needs | Why a language package system is a poor fit |
|---|---|
| **Installation per agent platform** | The same skill, rule, or hook belongs in a different place and format on each platform. A language installer does not know these component types. |
| **Compatibility with agents** | What matters is whether the platform supports a component or a hook event, not only which language runtime is installed. |
| **Dependencies across technologies** | One package can need another agent package, a Python library, a system binary, and an MCP server. A language registry resolves only its own ecosystem. |
| **Permissions for agent behavior** | Users need to see which files, hosts, and commands a package asks for before an agent acts on it. |
| **Neutral ground** | A team that writes Go, Java, or only Markdown should not need a JavaScript or Python toolchain to publish a skill. |

Container registries are language-neutral and can store and sign any files. They still do not resolve dependencies between agent packages or understand what is inside them.

**Why this matters now.** The field is young and changes quickly. Mapping it onto one existing ecosystem today would build that ecosystem's assumptions into the standard. UAAPS therefore stays language- and technology-agnostic at this stage.

**What we reuse.** New infrastructure does not mean ignoring what works. UAAPS builds on semantic versioning, lock files, scoped names, checksums, and signatures. Existing package managers keep their role too: a UAAPS package can declare the `pip`, `npm`, or system packages it needs, and the installer checks for them.

### What Has to Be Built

| Layer | What it provides | Status |
|---|---|---|
| **Package format** | One manifest and a standard directory layout | Draft in the spec |
| **Resolution** | Dependencies, version rules, lock file | Draft in the spec |
| **Trust** | Permissions, signing, provenance, policy gates | Draft in the spec |
| **Registry** | Open HTTP protocol, or a plain directory for offline use | Protocol in draft, public registry in development |
| **Client** | Installs packages into each agent platform | [AAM](https://github.com/spazyCZ/agent-package-manager) in development |

---

## 💡 The Solution

A UAAPS package is a directory of plain files. Any language can read it, and no runtime is needed to author one:

```
package-name/
├── package.agent.json   # Single required manifest
├── package.agent.lock   # Reproducible installs
├── skills/              # Agent skills
├── commands/            # Slash commands
├── agents/              # Sub-agent definitions
├── rules/               # Project rules / instructions
├── hooks/               # Lifecycle hooks
└── mcp/                 # MCP server configs
```

A single `package.agent.json` manifest describes the package for any compliant tool:

```jsonc
{
  "name": "@my-org/code-review",
  "version": "1.0.0",
  "description": "Code review skills and commands",
  "engines": {
    "claude-code": ">=1.0",
    "cursor": ">=2.2",
    "copilot": "*",
    "codex": "*"
  },
  "dependencies": {
    "testing-utils": "^2.1.0"
  }
}
```

### Works With Agent Plugins

UAAPS is a functional superset of [Agent Plugins 1.1](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md), not a competing format. A valid Agent Plugin is accepted as it is, with every file preserved. Agent Plugins defines the portable plugin; UAAPS adds the layers around it, such as registry identity, dependencies, a lock file, permissions, and signatures.

### 🏛️ Core Design Principles

| Principle | What It Means |
|---|---|
| 🧭 **Neutrality** | No required programming language, technology stack, or agent vendor |
| 🌍 **Portability** | One package can target many platforms; required components a platform lacks are reported before install |
| 🔍 **Progressive Disclosure** | Metadata loads first; instructions load on activation |
| 🔒 **Deterministic Resolution** | Lock files guarantee reproducible agent behavior in CI |
| 🧩 **Composability** | Namespaced skills prevent conflicts between packages |
| 📁 **Filesystem-First** | No databases, no APIs required — just files |
| 🧪 **Testability** | Two-tier testing: deterministic `tests/` for CI + LLM-judged `evals/` for integration |

---

## 🏗️ Reference Implementation: Skills Concentrator

A reference implementation is being built in the **[Agent Package Manager (AAM)](https://github.com/spazyCZ/agent-package-manager)** project.

Its first part, the **Skills Concentrator**, is ready for testing. It lets agents use skills from remote repositories without keeping a local copy of every artifact. See [how to use remote skills](https://github.com/spazyCZ/agent-package-manager#1-use-remote-skills).

---

## 📖 Full Specification

The specification is published at **[uaaps.github.io/uaaps_docs](https://uaaps.github.io/uaaps_docs/)** and covers:

- 📄 Package manifest schema (`package.agent.json`)
- 🗂️ Directory structure conventions
- 🔗 Dependency resolution and lock file format
- 🪝 Lifecycle hooks
- ✅ System dependency pre-flight checks
- 🛡️ Permission model
- 🧪 Quality / eval definitions
- 🔌 Vendor extension points (`x-claude`, `x-cursor`, …)

The spec source lives in [`docs/spec/`](docs/spec/) — each chapter is a separate Markdown file. To build and preview locally:

```bash
.venv/bin/python -m pip install mkdocs-material
.venv/bin/python -m mkdocs serve
```

---

## 🤝 Call for Collaboration

New infrastructure only works when it is shared. **We want to build this one in the open, before separate silos become permanent.**

We are looking for collaborators who are:

- 🤖 **Building with AI agents** — and hitting the same portability and reproducibility walls.
- 🏢 **Platform developers** — working on agent runtimes who want to adopt or shape a common standard.
- 🔧 **Tooling authors** — building registries, package managers, or IDEs for the agentic ecosystem.
- 🔬 **Spec reviewers** — with experience in package management, developer tooling, or open standards.

### 🚀 How to Contribute

1. 📖 **Read the spec** — [docs/spec/full.md](docs/spec/full.md)
2. 💬 **Open an issue** — Feedback, edge cases, missing scenarios
3. 🔀 **Submit a PR** — Spec improvements, examples, reference implementations
4. 🧪 **Test the Skills Concentrator** — [How to use remote skills](https://github.com/spazyCZ/agent-package-manager/tree/main?tab=readme-ov-file#quick-start)
5. 🗣️ **Start a discussion** — Architecture decisions, cross-platform compatibility

---

## 📜 License

Open specification. See [LICENSE](LICENSE) for details.
