# RFC: Dependencies only at package level (UAAPS v0.9)

| | |
|---|---|
| Status | **Proposed** (approved for submission by PO 2026-12-21) |
| Author | AAH agent team, for Roman (PO) |
| Date | 2026-12-21 |
| Targets | UAAPS `0.8.0-draft` (uaaps_docs 9379291): §4 Skills, §6 Agents, §11 Migration, §12 Packaging, §13 Dependencies, §16 Validation |
| Decision | PO 2026-12-21: dependencies are declared on whole packages (plugins) only; skills that depend on each other are bundled into one package |
| Research | https://claude.ai/artifact/8d3H4KFkF69EohiBYbbbLL |

> **Section numbers.** `§n` refers to the heading numbers inside the spec, not to file names
> (§4 = `docs/spec/03-skills.md`, §6 = `05-agents.md`, §11 = `10-migration.md`, §12 = `11-packaging.md`, §13 = `12-dependencies.md`,
> §16 = `15-validation.md`). Checked against `main` at 9379291; this RFC proposes changes only and edits no spec file.

## 1. Summary

UAAPS today declares dependencies at two places: between packages (§13.1, `package.agent.json`) and between
individual skills (§13.8, a map inside `compatibility` in `SKILL.md`). This RFC removes skill-level dependency
declarations. A package (a plugin, in harness terms) is the only unit that declares, versions, locks and resolves
dependencies. Artifacts (agents, skills, commands) keep referring to each other **by name**, and every such reference
MUST resolve inside the same package or inside a package the package declares as a dependency. Every dependency
has exactly one **source** (a registry), and the resolver uses only that source (§3.4).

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
- Mandatory machine-readable runtime requirements of a skill (binaries, Python, MCP servers) move to the package manifest
  `systemDependencies` (already exists, §3).
- Optional ones (`compatibility.optional`) move to the `systemDependencies` of an `extras` entry, so they stay opt-in and
  never become a requirement of the whole package.

### 3.2 §6 Agents — artifact references

Add a normative reference syntax used by `agent.yaml` `skills` and `commands`:

| Form | Meaning |
|---|---|
| `name` | Artifact in the same package. If present there, it always wins. If absent there, MAY match a unique artifact of that name among **direct** dependencies (warning `UAAPS-W-REF-IMPLICIT`). |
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
  (§3.2 and §3.5 of this RFC). This matches the existing §13.6 namespacing `dependency-name:artifact-name`.
- Bundling guidance (informative): prefer small packages; a **meta-package** (a manifest with only `dependencies`)
  composes them for a team or role. This replaces partial installs.

### 3.4 §13.1 / §13.3 / §13.4 Dependency source

Every dependency has exactly one **source**: the registry it is resolved from. Packages with the same name from
different sources are **different packages**. This closes dependency confusion, where a public package with the
name of a private one is installed instead of it.

**Value forms in `dependencies`, `peerDependencies`, `optionalDependencies` and dependency groups:**

| Form | Source |
|---|---|
| `"^1.3"` (range string) | The registry that the package's scope maps to in the client configuration; for an unscoped package or an unmapped scope, the consumer's default registry |
| `{ "version": "^1.3", "registry": "<registry id or URL>" }` | The named registry. A registry id MUST match a `registries.sources[].name` in the client configuration (§12.6); a URL MUST be a registry base URL |

```jsonc
"dependencies": {
  "@acme/code-review": "^1.3",                                   // source: registry mapped to @acme
  "pdf-tools": { "version": "^2.0", "registry": "https://aamregistry.io" }
}
```

**Scope mapping (client configuration, §12.6):**

```yaml
# ~/.aam/config.yaml
registries:
  default: aamregistry
  sources:
    - {name: aamregistry, url: https://aamregistry.io}
    - {name: myorg, url: https://pkg.myorg.internal/aam, auth: token, token: "${MYORG_AAM_TOKEN}"}
  scopes:
    "@myorg": myorg          # a scope maps to exactly one registry
```

- A scope MUST map to exactly one registry. Tools MUST reject a configuration that maps one scope twice.
- An explicit `registry` in the dependency value MUST take precedence over the scope mapping.

**Resolution (§13.4):**

- The resolver MUST resolve each dependency only from its source.
- The resolver MUST NOT fall back to another registry when the source has no such package or no matching version.
  "First registry that has a match wins" is not conforming.
- Transitive dependencies are resolved by the same rules, using the configuration of the consumer that runs the
  install, not that of the publishing package.
- Lock file version `2` (§13.3) records the source in `source.registry`. With `--frozen`, an install MUST fail when the
  source that the manifest and configuration now determine differs from the locked `source.registry`.

**Artifact references (§6):** a qualified reference `@scope/package:name` resolves to the dependency of that name
**including its source**. Two dependencies with the same name from different sources in one package are an error
(`UAAPS-E-REF-AMBIGUOUS`).

**Policy of the source (informative).** Whether an organisation allows a package from a given source, for example
that a company approves a public package before its members use it, is registry or Hub policy and outside UAAPS.
A registry that refuses a package for policy reasons SHOULD return a structured error (§12.6) with a new constant:

| Code | HTTP Status | Meaning |
|---|---|---|
| `SOURCE_NOT_APPROVED` | `403` | The package version from this source is not approved for the requesting organisation |

The client MUST report the code, the package, the version and the source, and MUST NOT retry against another
registry.

On acceptance, `docs/schemas/` gains the object form of a dependency value (AGENTS.md §4).

### 3.5 §16 Validation — new rules

| Rule | Severity | Checked by |
|---|---|---|
| `UAAPS-E-REF-MISSING`: an artifact reference does not resolve in the package or its declared dependencies. Does not apply to a qualified reference into an optional dependency that is not installed or an extra that is not selected | error | `aam validate`, `aam pack` |
| `UAAPS-E-REF-UNDECLARED`: a qualified reference names a package that is not declared in `dependencies`, `peerDependencies`, `optionalDependencies` or the `dependencies` of an `extras` entry | error | `aam validate`, `aam pack` |
| `UAAPS-W-REF-OPTIONAL`: a qualified reference points into `optionalDependencies` or an `extras` dependency, installed or not; the agent MUST degrade gracefully when it is absent | warning | `aam validate` |
| `UAAPS-W-REF-IMPLICIT`: a bare name resolved from a dependency, not from the same package | warning | `aam validate` |
| `UAAPS-E-REF-AMBIGUOUS`: a bare name has no match in the same package and matches artifacts in two or more direct dependencies | error | `aam validate` |
| `UAAPS-E-SKILL-COMPAT-MAP`: `compatibility` in `SKILL.md` is not a string | error (warning during deprecation window) | `aam validate` |
| `UAAPS-E-DEP-SOURCE-UNRESOLVED`: the source of a dependency cannot be determined (unknown registry id, or a scope that maps to no registry and no default registry exists) | error | `aam validate`, `aam install` |
| `UAAPS-E-DEP-SOURCE-MISMATCH`: with `--frozen`, the locked `source.registry` differs from the source the manifest and configuration determine | error | `aam install --frozen` |

### 3.6 §11 Migration / build targets (informative)

When building a Claude Code plugin, `package.agent.json` `dependencies` map to `plugin.json` `dependencies`
(`{ "name", "version" }`), and releases are tagged `<plugin>--v<version>`. For harnesses without native
dependencies (Codex, Cursor, Copilot — to be verified), the package manager installs the resolved closure itself.

## 4. Migration

1. `aam validate` reads a legacy map-form `compatibility`, prints `UAAPS-E-SKILL-COMPAT-MAP` as a **warning** for one
   minor version, and suggests: mandatory system requirements → `systemDependencies`; `optional:` entries → the
   `systemDependencies` of an `extras` entry; `packages:` entries → a package
   dependency plus a qualified reference, or moving the skill into the same package.
2. `aam migrate deps` (OPTIONAL tooling) rewrites the frontmatter to a string and edits the manifest.
3. After the deprecation window the warning becomes an error.

## 5. Rejected alternatives

| Alternative | Why rejected |
|---|---|
| Keep skill deps in `SKILL.md` frontmatter (§13.8 today, sklock-style `requires`) | Breaks the open standard; references travel with copied skills and cannot be resolved |
| `artifacts.skills[].requires` in the manifest | Valid, but PO chose package-level only: simpler, mirrors Claude Code |
| Nested packages inside one archive | Breaks one-archive-one-version identity, the lock file and signing |
| Registry order fallback (try each configured registry, first match wins) | Allows dependency confusion: a public package with the name of a private one, or a higher version elsewhere, is installed silently |
| Partial install of one skill (`pkg#skill`) | Not needed once packages are small and meta-packages compose them; can be revisited |

## 6. Open questions

- RFC-Q1: Do Codex, Cursor and Copilot have native plugin dependencies? (affects §3.6)
- RFC-Q2: Length of the deprecation window for map-form `compatibility` (proposal: one minor version).
- RFC-Q3: Should `UAAPS-W-REF-IMPLICIT` be an error from the start (stricter, simpler)?
