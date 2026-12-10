# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses and update it when the facts change.

## What this repository is

solana-marketplace-escrow is a non-custodial, arbiter-mediated escrow for Solana. The vault has no usable private key, so a marketplace moderator (the arbiter) can release funds to the buyer or seller but can never send them anywhere else. It is a TypeScript npm workspace monorepo plus one Anchor (Rust) program.

- Source: https://github.com/nirholas/solana-marketplace-escrow
- Docs site: https://nirholas.github.io/solana-marketplace-escrow/
- License: all rights reserved (see `LICENSE`). Some package manifests declare MIT; that conflict is unresolved, so do not change either.

## Layout

| Path | Purpose |
|------|---------|
| `packages/sdk` | `keyless-escrow`: `PresignBackend`, `ProgramBackend`, `CustodialBackend`, `AtomicSwapClient`, Jito bundle settlement. Tests in `packages/sdk/test` (vitest). |
| `packages/mcp` | `keyless-escrow-mcp`: MCP server with tools `escrow_signers`, `escrow_open`, `escrow_list`, `escrow_get`, `escrow_status`, `escrow_settle`, `atomic_swap`. |
| `packages/x402` | `keyless-escrow-x402`: Express API paywalled with x402 when `X402_PAY_TO` is set. |
| `apps/dashboard` | Admin and moderator web console for the custodial backend. |
| `demo` | Vite browser demo of the lifecycle on devnet. |
| `program` | Anchor PDA program (`programs/keyless-escrow/src/lib.rs`), tests in `program/tests`. |
| `examples` | Runnable devnet scripts. |
| `specs/protocol.md` | The normative authorization model and wire formats. |
| `plugins/keyless-escrow`, `.claude-plugin/marketplace.json` | Claude Code plugin that wires the MCP server. |
| `vendor` | Patched `bigint-buffer` and `elliptic`, pinned through root `package.json` overrides. Do not edit casually. |

## Setup and commands

Node `^22.20.0` or `>=24.5.0` is required (`engines` in `package.json`).

| Task | Command |
|------|---------|
| install | `npm install` |
| build everything | `npm run build` (builds `keyless-escrow` first, then the other workspaces) |
| test everything | `npm test` (runs each workspace's `test` script) |
| SDK tests only | `npm test -w keyless-escrow` |
| devnet lifecycle | `node --experimental-strip-types examples/devnet-lifecycle.ts` |
| demo | `npm run dev -w keyless-escrow-demo` |
| dashboard | `npm run dev -w keyless-escrow-dashboard` |

The SDK tests are offline: they prove the security invariants (required signers are exactly the vault and the authorizer, destinations are fixed before the vault signs, only the designated authorizer completes each outcome).

## Rules specific to this repo

- The security claim is the product. Never add an outcome that pays an address other than the buyer or seller, and never give the arbiter a path to a third address. Any change to `outcomes`, the presign flow or the Anchor program needs a test in `packages/sdk/test` (or `program/tests`) that shows the new behavior cannot move funds off-script.
- Never persist, log, return or commit a vault secret key or a signer secret. MCP and x402 read signing keys only from `KEYLESS_ESCROW_KEYS`; a tool call must never accept a raw secret key.
- The `program` backend needs the Anchor program deployed. As of 2026-12-10 the program id in `program/README.md` has no account on devnet or mainnet-beta. Do not claim it is deployed until you have checked with `getAccountInfo`.
- Jito bundle delivery needs a mainnet block engine, so `viaBundle: true` does not work on devnet.
- Environment variables: `KEYLESS_ESCROW_KEYS`, `SOLANA_RPC` (default devnet), `KEYLESS_ESCROW_STORE` (MCP and x402), plus `X402_PAY_TO`, `X402_NETWORK`, `X402_FACILITATOR`, `X402_OPEN_PRICE`, `X402_SETTLE_PRICE` and `PORT` for x402. `.env` files are gitignored; never commit credentials.
- Keep `README.md` accurate in the same commit as any behavior, command or configuration change, and add user-visible changes to `CHANGELOG.md`.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the history. Read `CONTRIBUTING.md` before opening a pull request.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/solana-marketplace-escrow/issues
- Questions and ideas: https://github.com/nirholas/solana-marketplace-escrow/discussions
- Security issues: follow `SECURITY.md`, never a public issue.
