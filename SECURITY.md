# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately via GitHub Security Advisories
(**Security → Report a vulnerability**) on
[nirholas/solana-marketplace-escrow](https://github.com/nirholas/solana-marketplace-escrow/security/advisories/new),
or by opening a minimal private channel with the maintainers. Do not open a
public issue for an unpatched vulnerability. We aim to acknowledge within 72
hours.

## What this project guarantees

The security claim is narrow and specific: **a moderator (arbiter) can release
escrowed funds to a trade party but can never redirect them to an address of
their choosing.** This is enforced structurally, and covered by tests:

- The complete outcome set is fixed (four outcomes; see [specs/protocol.md](specs/protocol.md)).
- Every outcome's destination is bound at funding time, not at settlement time.
- No outcome pays the arbiter; no signer can pay themselves.
- `packages/sdk` ships offline invariant tests that prove the construction:
  required signers are exactly `{vault, authorizer}`, a destination change breaks
  the signed message, and only the designated authorizer can settle.

## Trust assumptions

| Backend | Vault keyless… | Residual trust |
|---------|----------------|----------------|
| `program` | by construction | The deployed program is the audited source; the upgrade authority (if retained) can change program logic. Deploy immutable, or behind a multisig/timelock, for production. |
| `presign` | by convention | Relies on the ephemeral vault secret key being destroyed. The SDK generates it ephemerally, never persists/returns it, and overwrites it after signing, but JS managed memory cannot *prove* zeroization. Use `program` where that proof matters. |

Additional operational notes:

- **Program upgrade authority.** For the `program` backend, a retained upgrade
  authority is a trust vector. Production deployments SHOULD set the program
  immutable or place the upgrade authority behind a multisig + timelock.
- **Arbiter selection.** The arbiter can still *choose the wrong winner*. This
  project removes theft, not the need to pick a trustworthy arbiter (which MAY
  itself be a multisig / DAO).
- **Operator keys.** The MCP server and x402 service load operator secret keys
  from environment variables only, never from tool calls, and can only settle
  outcomes whose authorizer key they hold.

## Scope

In scope: the SDK, the on-chain program, the MCP server, and the x402 service in
this repository. Out of scope: third-party facilitators, RPC providers, and the
security of keys held by integrators.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| Transport (Rust) | TLS from the crates in `Cargo.toml`. | Current rustls 0.23 releases with the aws-lc-rs provider offer X25519MLKEM768 by default; native-tls follows the system OpenSSL (3.5+ needed). |
| Solana keys | Solana accounts and transactions are signed with Ed25519. | Quantum-vulnerable. NIST IR 8547 deprecates EdDSA after 2030 and disallows it after 2035. Account keys can only move to a post-quantum scheme through a Solana protocol change; this repository will follow one when it ships. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
