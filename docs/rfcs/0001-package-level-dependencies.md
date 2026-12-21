# RFC: Dependencies only at package level (UAAPS v0.9)

| | |
|---|---|
| Status | **Proposed** (approved for submission by PO 2026-12-21) |
| Author | AAH agent team, for Roman (PO) |
| Date | 2026-12-21 |
| Targets | UAAPS `0.8.0-draft` (uaaps_docs 9379291): §4 Skills, §6 Agents, §11 Migration, §13 Dependencies, §16 Validation |
| Decision | PO 2026-12-21: dependencies are declared on whole packages (plugins) only; skills that depend on each other are bundled into one package |
| Research | https://claude.ai/artifact/8d3H4KFkF69EohiBYbbbLL |

> **Section numbers.** `§n` refers to the heading numbers inside the spec, not to file names
> (§4 = `docs/spec/03-skills.md`, §6 = `05-agents.md`, §11 = `10-migration.md`, §13 = `12-dependencies.md`,
> §16 = `15-validation.md`). Checked against `main` at 9379291; this RFC proposes changes only and edits no spec file.

## 1. Summary

UAAPS today declares dependencies at two places: between packages (§13.1, `package.agent.json`) and between
individual skills (§13.8, a map inside `compatibility` in `SKILL.md`). This RFC removes skill-level dependency
declarations. A package (a plugin, in harness terms) is the only unit that declares, versions, locks and resolves
dependencies. Artifacts (agents, skills, commands) keep referring to each other **by name**, and every such reference
MUST resolve inside the same package or inside a package the package declares as a dependency.

## 2. Motivation

1. **Conflict with the Agent Skills open standard.** agentskills.io defines `compatibility` as a free-text string of
   1–500 characters. UAAPS §13.8 puts a map (`requires`, `packages`, `optional`) there, so a UAAPS `SKILL.md` fails
   `skills-ref validate` and harnesses can drop or reject the field.
2. **One version identity.** Artifacts have no version of their own that a resolver can use; the package version is what
   is published, signed (§14), locked and revoked. A second dependency graph without versions cannot be locked.
3. **Matches the harnesses.** Claude Code resolves dependencies between whole plugins only (`plugin.json`
   `dependencies`, semver ranges against `<plugin>--v<version>` git tags). Exporting a UAAPS package to a plugin is a
   1:1 mapping only if UAAPS uses the same unit.
4. **Simpler for authors and for the resolver.** Two skills that cannot work apart belong in one package.

## 3. Specification changes

### 3.1 §4 Skills — `SKILL.md`

- `compatibility` follows the Agent Skills standard: an OPTIONAL **string**, 1–500 characters, human-readable.
- Remove the map form (`compatibility.requires`, `compatibility.packages`, `compatibility.optional`).
- Machine-readable runtime requirements of a skill (binaries, Python, MCP servers) move to the package manifest
  `systemDependencies` (already exists, §3).

### 3.2 §6 Agents — artifact references

Add a normative reference syntax used by `agent.yaml` `skills` and `commands`:

| Form | Meaning |
|---|---|
| `name` | Artifact in the same package. If absent there, MAY match a unique artifact of that name among **direct** dependencies (warning `UAAPS-W-REF-IMPLICIT`). |
| `@scope/package:name` or `package:name` | Artifact `name` exported by the named package, which MUST be a declared dependency. |

Example:

```yaml
name: backend-developer
system_prompt: system-prompt.md
skills:
  - team-board                       # same package
  - "@acme/code-review:lint-check"   # from a declared dependency
```

### 3.3 §13.6 / §13.8 Dependencies

- §13.8 "Skill-Level Dependencies" is **removed** and replaced by a short note: "Skills do not declare dependencies.
  Skills that require each other MUST be shipped in the same package; a skill that needs another package's skill
  makes its package depend on that package."
- §13.6 adds: references from artifacts are resolved after package resolution, against the resolved package set
  (§3.2 and §3.4 of this RFC). This matches the existing §13.6 namespacing `dependency-name:artifact-name`.
- Bundling guidance (informative): prefer small packages; a **meta-package** (a manifest with only `dependencies`)
  composes them for a team or role. This replaces partial installs.

### 3.4 §16 Validation — new rules

| Rule | Severity | Checked by |
|---|---|---|
| `UAAPS-E-REF-MISSING`: an artifact reference does not resolve in the package or its declared dependencies | error | `aam validate`, `aam pack` |
| `UAAPS-E-REF-UNDECLARED`: a qualified reference names a package that is not in `dependencies` or `peerDependencies` | error | `aam validate`, `aam pack` |
| `UAAPS-W-REF-OPTIONAL`: a reference points into `optionalDependencies` or an `extras` dependency; the agent MUST degrade gracefully | warning | `aam validate` |
| `UAAPS-W-REF-IMPLICIT`: a bare name resolved from a dependency, not from the same package | warning | `aam validate` |
| `UAAPS-E-REF-AMBIGUOUS`: a bare name matches artifacts in two or more direct dependencies | error | `aam validate` |
| `UAAPS-E-SKILL-COMPAT-MAP`: `compatibility` in `SKILL.md` is not a string | error (warning during deprecation window) | `aam validate` |

### 3.5 §11 Migration / build targets (informative)

When building a Claude Code plugin, `package.agent.json` `dependencies` map to `plugin.json` `dependencies`
(`{ "name", "version" }`), and releases are tagged `<plugin>--v<version>`. For harnesses without native
dependencies (Codex, Cursor, Copilot — to be verified), the package manager installs the resolved closure itself.

## 4. Migration

1. `aam validate` reads a legacy map-form `compatibility`, prints `UAAPS-E-SKILL-COMPAT-MAP` as a **warning** for one
   minor version, and suggests: system requirements → `systemDependencies`; `packages:` entries → a package
   dependency plus a qualified reference, or moving the skill into the same package.
2. `aam migrate deps` (OPTIONAL tooling) rewrites the frontmatter to a string and edits the manifest.
3. After the deprecation window the warning becomes an error.

## 5. Rejected alternatives

| Alternative | Why rejected |
|---|---|
| Keep skill deps in `SKILL.md` frontmatter (§13.8 today, sklock-style `requires`) | Breaks the open standard; references travel with copied skills and cannot be resolved |
| `artifacts.skills[].requires` in the manifest | Valid, but PO chose package-level only: simpler, mirrors Claude Code |
| Nested packages inside one archive | Breaks one-archive-one-version identity, the lock file and signing |
| Partial install of one skill (`pkg#skill`) | Not needed once packages are small and meta-packages compose them; can be revisited |

## 6. Open questions

- RFC-Q1: Do Codex, Cursor and Copilot have native plugin dependencies? (affects §3.5)
- RFC-Q2: Length of the deprecation window for map-form `compatibility` (proposal: one minor version).
- RFC-Q3: Should `UAAPS-W-REF-IMPLICIT` be an error from the start (stricter, simpler)?
