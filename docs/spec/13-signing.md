## 14. Package Signing & Verification

AAM supports multiple levels of integrity and authenticity verification for packages.

### 14.1 Signing Methods

| Method | Description | When to Use |
|--------|-------------|-------------|
| **Checksum** | SHA-256 hash of archive, always applied | Automatic — all packages |
| **Sigstore** | Keyless, identity-based via OIDC | Recommended for public packages |
| **GPG** | Traditional key-based signing | Teams with existing GPG infrastructure |
| **Registry Attestation** | Server-side signatures | Automated trust for verified registries |

### 14.2 Signing Flow

```
Author                          Registry                         User
  │  aam pkg publish --sign       │                               │
  ├──────────────────────────────►│                               │
  │  1. Calculate SHA-256         │                               │
  │  2. Sign with Sigstore / GPG  │  Verify signature             │
  │  3. Upload archive+signature  │  Store attestation            │
  │                               │         aam install pkg       │
  │                               │◄──────────────────────────────┤
  │                               │  1. Download archive          │
  │                               ├──────────────────────────────►│
  │                               │  2. Verify checksum           │
  │                               │  3. Verify signature          │
  │                               │  4. Check signer is trusted   │
  │                               │     for this package (§14.3)  │
```

### 14.3 Verification Policy

A valid signature proves only that the holder of some identity or key signed the archive. Anyone can create one. The verification policy therefore states **which signer** the consumer expects for **which package**.

Configure it in global `~/.aam/config.yaml` or project `.aam/config.yaml`:

```yaml
security:
  require_checksum: true           # Always enforced (non-configurable)
  require_signature: false         # true = every package needs a trusted signer
  on_signature_failure: error      # error (default) | warn
  trusted_identities:              # Sigstore signers
    - packages: ["@myorg/*"]
      issuer: "https://token.actions.githubusercontent.com"
      identity: "https://github.com/myorg/agents/.github/workflows/publish.yml@refs/tags/v*"
    - packages: ["pdf-tools"]
      issuer: "https://accounts.google.com"
      identity: "maintainer@example.com"
  trusted_keys:                    # GPG signers
    - packages: ["@myorg/legacy-tools"]
      fingerprint: "0123456789ABCDEF0123456789ABCDEF01234567"
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `require_signature` | `boolean` | No | Default `false`. When `true`, every package MUST have a valid signature from a trusted signer. |
| `on_signature_failure` | `string` | No | `error` (default) or `warn`. This enumeration is **closed** (§1). |
| `trusted_identities[].packages` | `string[]` | **Yes** | Packages that this identity is trusted to sign. MUST NOT be empty. |
| `trusted_identities[].issuer` | `string` | **Yes** | URL of the OIDC issuer that authenticated the signer. MUST use `https`. |
| `trusted_identities[].identity` | `string` | **Yes** | Signer identity in the certificate: an email address or a CI workflow URI. |
| `trusted_identities[].source_repository` | `string` | No | URL of the source repository. Needed when a shared workflow signs the package. |
| `trusted_keys[].packages` | `string[]` | **Yes** | Packages that this key is trusted to sign. MUST NOT be empty. |
| `trusted_keys[].fingerprint` | `string` | **Yes** | Full primary key fingerprint, 40 or 64 hexadecimal digits. Short key IDs MUST be rejected. |

An entry that lacks a field marked **Yes** above, has an invalid field value, or is a plain string as in UAAPS 0.9 and earlier, is a configuration error (`UAAPS-E-SIG-POLICY`). Tools MUST stop the install and MUST NOT guess the missing value.

Unknown fields in `security`, other than `x-*`, and in its entries are also `UAAPS-E-SIG-POLICY`. A misspelled field could otherwise turn off a check without notice. The forward-compatibility rules in §1 apply to packages, not to this policy.

#### Package Binding

- An entry in `packages` MUST be an exact package name or `@scope/*`, which matches every package in that scope. Other wildcards, including a bare `*`, are not valid.
- A package is **bound** when at least one entry in `trusted_identities` or `trusted_keys` matches its name. When several entries match, a signature from any one of their signers is sufficient.
- A signer MUST NOT be trusted for a package that its entry does not match.
- A registry attestation (§14.1) identifies the registry, not the author. It MUST NOT satisfy a binding.

A registry MAY also bind a package to the signers that are allowed to publish it. A registry that does so MUST require a valid signature on every publish of that package. It MUST reject an unsigned publish with `SIGNATURE_REQUIRED` and a publish by any other signer with `SIGNER_NOT_ALLOWED` (§12.6). This check does not replace the consumer's policy, because a compromised registry can bypass it.

#### Identity Matching

- The OIDC issuer recorded in the certificate MUST equal `issuer` exactly. This is not the X.509 Issuer field, which names the certificate authority. An identity without its issuer is ambiguous: different issuers can assert the same email address.
- `identity` MUST match the whole identity in the certificate, case-sensitively. `*` matches any sequence of characters except `/` and `@`.
- When the certificate identity is a CI workflow URI, the certificate MUST name a source repository. Otherwise tools MUST NOT accept the signer.
- The workflow URI is the workflow file that signed. A reusable workflow can belong to a different repository than the package, and other projects can call the same workflow. When the certificate identity does not start with the URL of the source repository followed by `/`, tools MUST NOT accept the signer unless `source_repository` is set.
- When `source_repository` is set, it MUST equal the source repository in the certificate exactly.

| Value in a Sigstore certificate | Location |
|---------------------------------|----------|
| OIDC issuer | Issuer (V2) extension, OID `1.3.6.1.4.1.57264.1.8` |
| Identity | Subject Alternative Name |
| Source repository | Source Repository URI extension, OID `1.3.6.1.4.1.57264.1.12` |

#### Signature Verification

On every install, including `--frozen` installs and installs from the cache, tools MUST complete these checks before they extract files to the install directory or write the lock file:

1. The signature is cryptographically valid for the exact bytes of the archive.
2. For Sigstore, the certificate chains to a trusted root, and the transparency log evidence in the bundle is valid and shows that the signature was made while the certificate was valid. For GPG, the key is neither revoked nor expired at the time of the check. The signer sets the time in a GPG signature, so that time is not evidence that the key was valid.
3. The name and version in the signed archive match the package that was resolved (see Signed Name and Version below). This stops a registry from serving a validly signed archive as a different package or version.
4. The signer is trusted for the package, as defined above.

| Result | Package is not bound | Package is bound | `require_signature: true` |
|--------|----------------------|------------------|---------------------------|
| Check 1, 2, or 3 fails | `UAAPS-E-SIG-INVALID`, except for an unverified Agent Plugin name or version (see below) | `UAAPS-E-SIG-INVALID` | `UAAPS-E-SIG-INVALID` |
| Valid, but the signer is not trusted for the package | Install; report the signer as not verified | `UAAPS-E-SIG-UNTRUSTED` | `UAAPS-E-SIG-UNTRUSTED` |
| No signature | Install; report the package as unsigned | `UAAPS-E-SIG-MISSING` | `UAAPS-E-SIG-MISSING` |
| Valid, and the signer is trusted | — | Install | Install |

- A missing signature on a bound package is a failure. Otherwise an attacker could avoid the check by removing the signature.
- When a tool cannot obtain or verify a signature, for example because of a network error, it MUST report `UAAPS-E-SIG-INVALID`. It MUST NOT treat the package as unsigned.

#### Signature Location

| Source | Location | Unsigned when |
|--------|----------|---------------|
| HTTP registry | `GET /packages/:name/:version/signature` (§12.6) | The response is `404` with the code `SIGNATURE_NOT_FOUND`. Any other error is a failure to obtain the signature. |
| Filesystem registry, `file`, `bundle` | Next to the archive: `<archive>.sigstore.json` for a Sigstore bundle, `<archive>.asc` for a detached, ASCII-armored GPG signature | Neither file exists. |

- When both files exist, one signature that passes all checks is sufficient.
- The signature of a `bundle` source (§12.4) covers the bundle archive. Check 3 then uses `package` and `package_version` in `bundle.json`.
- A local directory has no archive to sign. Tools MUST report a package installed from one as unsigned. A binding does not make it fail; `require_signature: true` does.

#### Signed Name and Version

For a package that is not an Agent Plugin, `name` and `version` in the signed UAAPS manifest MUST equal the resolved package.

The registry name of an Agent Plugin is assigned at import (§12.2) and can differ from the name in the signed files. The signed name is the `name` in the UAAPS manifest. Without a UAAPS manifest, it is the `name` in `plugin.json`, converted to a package name as defined in §10.

| Agent Plugin | Check |
|--------------|-------|
| The signed name is scoped | It MUST equal the full resolved name. |
| The signed name is unscoped | It MUST equal the part of the resolved name after `/`, or the whole name when that is unscoped. |
| The signed files state a valid SemVer version | It MUST equal the resolved version. |
| The signed files state no valid SemVer version | The version is not verified. |

The registry name can be one that the publisher chose and that does not match the signed name, and a plugin can omit its version. The signature then does not cover the registry name or version, and a registry could serve another or an older plugin of the same signer. Check 3 therefore fails with `UAAPS-E-SIG-INVALID` if the package is bound or a signature is required. Otherwise this alone is not a failure, and tools MUST report the name or version as not verified. All other failures still apply: an invalid signature or a signed version that differs from the resolved one always fails.

#### Failure Handling

- By default, each `UAAPS-E-SIG-*` code above stops the install. A failed install MUST NOT change the lock file or the install directory.
- With `on_signature_failure: warn`, tools MUST print the code, the package, and the reason, and MUST NOT report the package as verified. `warn` MUST NOT apply when `require_signature` is `true` here or in `governance.install_policy` (§15.1), or to `UAAPS-E-SIG-POLICY`.
- A tool that saves configuration MUST NOT add `on_signature_failure: warn` unless the user chose it.
- The value `ignore` is no longer valid. Tools MUST treat it as `UAAPS-E-SIG-POLICY`.
- The error for an untrusted signer MUST show the signer that was found and the signers that were expected.

#### Combining Global and Project Configuration

A project configuration can come from a cloned repository, so it MUST NOT weaken the user's policy:

- `require_signature` is `true` when either file sets it to `true`.
- `warn` takes effect only when the global configuration sets it and the project configuration does not set `error`.
- When the global configuration binds a package, tools MUST ignore the project's entries for that package.
- When the global configuration sets `require_signature: true`, in `security` or in `governance.install_policy`, tools MUST ignore all signer entries of the project. Otherwise a project could approve its own signers.

### 14.4 Lock File Integrity

The `package.agent.lock` stores SHA-256 hashes for every resolved package. On `--frozen` install, hashes are re-verified — any mismatch aborts with an error, preventing supply-chain tampering.

### 14.5 Provenance Attestation (SLSA-Aligned)

Beyond signing (which proves *who* published), provenance proves *how* a package was built — from which source, at which commit, using which build system. UAAPS defines four provenance levels aligned with the [SLSA framework](https://slsa.dev/).

#### Provenance Levels

| Level | Name | Requirement | Verification |
|-------|------|-------------|-------------|
| **L0** | Checksum | SHA-256 hash of archive (always applied) | `aam install` verifies hash automatically |
| **L1** | Signed | Author identity verified via Sigstore OIDC or GPG | `aam install` verifies signature per trust policy |
| **L2** | Provenance | Build provenance attestation linking archive to source repo, commit, and build system | `aam audit --provenance` verifies attestation chain |
| **L3** | Reproducible | Deterministic build from source — anyone can rebuild and obtain the same archive hash | `aam audit --reproducible` rebuilds from source and compares hash |

Each level subsumes all requirements of lower levels (L3 includes L2 includes L1 includes L0).

#### Provenance Attestation Format

Provenance attestations follow the [in-toto attestation framework](https://github.com/in-toto/attestation) with a UAAPS-specific predicate type.

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    {
      "name": "@myorg/code-review-1.3.0.aam",
      "digest": { "sha256": "abc123..." }
    }
  ],
  "predicateType": "https://uaaps.github.io/provenance/v1",
  "predicate": {
    "builder": {
      "id": "https://github.com/actions/runner"
    },
    "buildType": "https://uaaps.github.io/build/aam-pack/v1",
    "invocation": {
      "configSource": {
        "uri": "git+https://github.com/myorg/code-review@refs/tags/v1.3.0",
        "digest": { "sha1": "def456..." },
        "entryPoint": ".github/workflows/publish.yml"
      }
    },
    "metadata": {
      "buildStartedOn": "2026-02-22T14:30:00Z",
      "buildFinishedOn": "2026-02-22T14:30:45Z",
      "completeness": {
        "parameters": true,
        "environment": true,
        "materials": true
      },
      "reproducible": false
    },
    "materials": [
      {
        "uri": "git+https://github.com/myorg/code-review@refs/tags/v1.3.0",
        "digest": { "sha1": "def456..." }
      }
    ]
  }
}
```

#### Provenance Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `predicateType` | `string` | **Yes** | MUST be `https://uaaps.github.io/provenance/v1`. |
| `predicate.builder.id` | `string` | **Yes** | URI identifying the build system (e.g. GitHub Actions, GitLab CI). |
| `predicate.buildType` | `string` | **Yes** | URI identifying the build process type. |
| `predicate.invocation.configSource.uri` | `string` | **Yes** | Git URI + ref of the source repository. |
| `predicate.invocation.configSource.digest` | `object` | **Yes** | Cryptographic digest of the source commit. |
| `predicate.metadata.reproducible` | `boolean` | No | Whether the build is deterministic. Required for L3. |
| `predicate.materials` | `array` | **Yes** | All input materials (source repos, dependencies) with digests. |

#### CLI Commands

```bash
# Generate provenance attestation during publish
aam pkg publish --provenance

# Verify provenance of an installed package
aam audit --provenance @myorg/code-review

# Attempt reproducible build verification (L3)
aam audit --reproducible @myorg/code-review

# View provenance attestation
aam inspect provenance @myorg/code-review@1.3.0
```

#### Verification Policy

The provenance level requirement is configured alongside signing policy in `config.yaml`:

```yaml
security:
  require_provenance: L1            # L0 | L1 | L2 | L3
  on_provenance_failure: warn       # warn | error | ignore
```

`on_provenance_failure` applies only to provenance. It MUST NOT change the result of signature verification (§14.3).

Consumers MUST ignore unrecognized fields in the provenance attestation to support forward-compatible predicate evolution.
