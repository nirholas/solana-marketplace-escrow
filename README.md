# solana-marketplace-escrow: non-custodial Solana escrow where the moderator can release funds but never steal them

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/solana-marketplace-escrow?style=flat&logo=github)](https://github.com/nirholas/solana-marketplace-escrow/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/solana-marketplace-escrow?style=flat)](https://github.com/nirholas/solana-marketplace-escrow/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/solana-marketplace-escrow/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/solana-marketplace-escrow/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->

**solana-marketplace-escrow** is a TypeScript SDK, an Anchor program, an MCP server and an x402 API that run non-custodial, arbiter-mediated escrow on Solana. The escrow vault has no usable private key, so a marketplace moderator can release funds to a participant but can never redirect them to themselves or to a third address.

> The escrow where the moderator can't run off with the money.

TypeScript SDK (`keyless-escrow`) | Anchor PDA program | MCP server (`keyless-escrow-mcp`) | x402 pay-per-use API (`keyless-escrow-x402`) | browser demo.

**Demo:** [`demo/`](demo) runs the keyless escrow, atomic swaps and the moderator console against real devnet transactions in your browser. Run it locally with `npm install && npm run build && npm run dev -w keyless-escrow-demo`, or host the static `demo/dist/` output anywhere. The documentation site is at https://nirholas.github.io/solana-marketplace-escrow/.

---

## Install

The three packages are published on npm at version 0.1.0:

```bash
npm install keyless-escrow          # TypeScript SDK
npx -y keyless-escrow-mcp           # MCP server (stdio), needs KEYLESS_ESCROW_KEYS
npm install keyless-escrow-x402     # x402 pay-per-use escrow API
```

The repository may be ahead of the published 0.1.0 release. To work from the latest source:

```bash
git clone https://github.com/nirholas/solana-marketplace-escrow.git
cd solana-marketplace-escrow
npm install && npm run build
```

## Quickstart

```ts
import { Connection } from '@solana/web3.js';
import { PresignBackend } from 'keyless-escrow';

const connection = new Connection('https://api.devnet.solana.com', 'confirmed');
const escrowSvc = new PresignBackend({ connection });

// Buyer opens and funds the escrow (buyer must already hold `amount` of `mint`).
const escrow = await escrowSvc.open(buyer, {
  parties: { buyer: buyer.publicKey, seller: SELLER, arbiter: ARBITER },
  mint: MINT,
  amount: 1_000_000n, // 1.0 of a 6-decimal token
});

escrow.vaultKeyDestroyed; // true: nothing can move the funds off-script now

// Dispute resolved for the seller. ONLY the arbiter can run this, and it can
// ONLY pay the seller, never the arbiter.
await escrowSvc.settle(escrow, 'release:by-arbiter', arbiter, { viaBundle: true });
```

`{ viaBundle: true }` delivers the settlement as a Jito bundle, which needs a mainnet block engine (see [docs/jito.md](docs/jito.md)). Omit it on devnet.

Run the full lifecycle live on devnet:

```bash
node --experimental-strip-types examples/devnet-lifecycle.ts
```

## The problem

The naive way to run a marketplace with a human moderator is to hold funds in an escrow wallet and hand the moderator that wallet's **private key** so they can pay out dispute winners. That key can send funds **anywhere**: one leak, one compromised laptop, one rogue moderator, and every escrow drains at once. A `Keypair.fromSecretKey(...)` escrow is a loaded gun pointed at every user's money.

This is how many escrow bots and marketplace backends work: a hot key in an environment variable with unlimited authority over pooled funds.

## The insight

You cannot leak a key that does not exist.

Put the funds where **no drainable key exists**, and reduce the moderator's power from "move money anywhere" to "pick one of a few outcomes the buyer fixed in advance." The moderator becomes a **referee, not a custodian**: they can declare the winner, but the destinations were set at funding time and cannot be changed.

The authorization model, enforced by construction:

| Outcome              | Pays    | Authorized by | When |
|----------------------|---------|---------------|------|
| `release:by-buyer`   | seller  | buyer         | buyer confirms delivery (happy path) |
| `release:by-arbiter` | seller  | arbiter       | dispute resolved for the seller |
| `refund:by-seller`   | buyer   | seller        | seller cancels (happy path) |
| `refund:by-arbiter`  | buyer   | arbiter       | dispute resolved for the buyer |

- The **buyer** can only ever push funds **to the seller**. Never a self-refund.
- The **seller** can only ever push funds **to the buyer**. Never a self-payout.
- The **arbiter** can pick either party, but can **never** redirect funds to a third address, including their own. There is no instruction, in any outcome, that pays anyone else, and no key to forge a new one.

## Three backends, one API

| Backend     | Trust model | Needs a deployed program? | Best for |
|-------------|-------------|---------------------------|----------|
| **`presign`** | keyless by **convention** (ephemeral key destroyed) | No, runs anywhere | Fast integration, zero deploy |
| **`program`** | keyless by **construction** (PDA has no key) | Yes, the Anchor PDA program | Production, maximal assurance |
| **`custodial`** | **platform-custodial** (backend holds keys) | No | Admin/moderator console; master-funded atomic release (the `nirholas/atomic` pattern) |

The first two are **keyless**: nobody can steal, not even the platform. The third, **`custodial`**, is the pattern you may want for a moderated marketplace: the **platform** holds a master wallet (SOL) plus each escrow key, and a **moderator releases from a web console**. The backend fires **one atomic transaction** where the master pays the fee and the escrow key signs the transfer (the master acting on behalf of the escrow wallet). Moderators hold no keys. See [`apps/dashboard`](apps/dashboard) and [docs/custodial.md](docs/custodial.md).

**`presign`**: an ephemeral vault token account and a **durable nonce** hold the funds. The vault key pre-signs the complete set of fixed-destination outcomes, then is **destroyed**. From that moment, the only transactions that can ever move the funds are those four, each missing exactly one signature (its authorizer's), each paying a destination fixed at funding time. Settling one advances the nonce, atomically voiding the rest.

**`program`**: funds live in a **Program Derived Address**, which is provably off-curve, so **no private key exists** for it. Only the escrow program can move the funds, via `invoke_signed`, and only into a destination its code hardcodes. The arbiter is a stored pubkey whose signature merely triggers a constrained instruction. This is keyless by construction.

Both keyless backends settle atomically, optionally as a **Jito bundle**, so a multi-step resolution (release, fee, account close) lands indivisibly with no front-running window.

## Custody vs. atomicity: which layer solves what?

A common instinct is to reach for Jito bundles or atomic swaps to stop a moderator stealing. They are the wrong layer for **custody**, but exactly right for their own layer, and this SDK ships both (see [Atomic swaps and Jito bundles](#atomic-swaps-and-jito-bundles)). Use each for the job it does.

| Mechanism | Layer it solves | Stops a moderator stealing? | In this repo |
|-----------|-----------------|-----------------------------|--------------|
| **Jito bundle** | delivery: atomic, ordered, front-run-proof | No. A delivery envelope, not authorization; every tx still needs its own signatures | Used for atomic settlement with `{ viaBundle: true }` |
| **Atomic swap** | simultaneous trade: both legs or neither | n/a. It removes the need for escrow when the trade is instant | First-class `AtomicSwapClient` |
| **Multisig** (Squads) | key threshold: no single key | No. A quorum can still send funds anywhere | Recommended for the arbiter and the upgrade authority |
| **Keyless vault** (PDA / presign) | **custody: destination is fixed, not chosen** | **Yes, structurally** | The core primitive |

So: **keyless vault** for custody, **Jito bundles** for atomic settlement, **atomic swaps** for the instant-trade happy path.

## Atomic swaps and Jito bundles

Escrow is for the asynchronous trade. When a trade is **simultaneous and fully on-chain**, you do not need escrow at all: settle it as an **atomic swap**. Both assets move in one transaction, both parties sign, and either both legs execute or neither does. No custody, no arbiter.

```ts
import { AtomicSwapClient } from 'keyless-escrow';
const swap = new AtomicSwapClient({ connection });
await swap.execute(
  { a: { owner: alice.publicKey, mint: tokenA, amount: 1_000_000n },
    b: { owner: bob.publicKey,   mint: tokenB, amount: 2_000_000_000n } },
  [alice, bob],                          // both sign: the atomicity guarantee
  { viaBundle: true },                   // optional: front-run-proof via Jito
);
```

A settlement or swap can be delivered as an atomic bundle with the required tip to a Jito tip account, which a naive `sendBundle` omits. See [docs/atomic-swap.md](docs/atomic-swap.md) and [docs/jito.md](docs/jito.md).

## MCP server and x402 API

**MCP.** `keyless-escrow-mcp` exposes seven tools: `escrow_signers`, `escrow_open`, `escrow_list`, `escrow_get`, `escrow_status`, `escrow_settle` and `atomic_swap`. It signs only with keys from the `KEYLESS_ESCROW_KEYS` environment variable (comma-separated base58 secrets) and never accepts a raw secret key inside a tool call. Other variables: `SOLANA_RPC` (default devnet) and `KEYLESS_ESCROW_STORE` (JSON file that persists opened escrows). Config for any MCP client:

```json
{
  "mcpServers": {
    "keyless-escrow": {
      "command": "npx",
      "args": ["-y", "keyless-escrow-mcp"],
      "env": { "KEYLESS_ESCROW_KEYS": "<comma-separated base58 secret keys>" }
    }
  }
}
```

The repo is also a Claude Code plugin marketplace: `/plugin marketplace add nirholas/solana-marketplace-escrow`, then install the `keyless-escrow` plugin.

**x402.** `keyless-escrow-x402` is an Express service that charges per call with the x402 payment protocol. The paywall turns on when `X402_PAY_TO` (the payee address) is set. Default prices are `$0.10` for `POST /escrow/open` and `$0.05` for `POST /escrow/settle` (override with `X402_OPEN_PRICE` and `X402_SETTLE_PRICE`); the default network is Solana devnet and the default facilitator is `https://facilitator.x402.org` (`X402_NETWORK`, `X402_FACILITATOR`). `GET /outcomes`, `GET /escrow`, `GET /escrow/get?id=` and `GET /escrow/status?id=` are free. It listens on `PORT` (default 4021).

## Repository layout

| Path | What it is |
|------|-----------|
| [`packages/sdk`](packages/sdk) | `keyless-escrow`: the TypeScript SDK (presign backend, Jito settlement, atomic swaps, outcomes). Offline tests with vitest. |
| [`program`](program) | Anchor PDA escrow program (the `program` backend). Not deployed on devnet or mainnet-beta as of 2026-12-10; deploy it with [docs/deployment.md](docs/deployment.md). |
| [`packages/mcp`](packages/mcp) | MCP server exposing the escrow lifecycle as agent tools |
| [`packages/x402`](packages/x402) | x402 pay-per-use escrow-as-a-service API |
| [`apps/dashboard`](apps/dashboard) | Admin/moderator web console (custodial atomic release) |
| [`demo`](demo) | Browser demo of the full lifecycle on devnet |
| [`examples`](examples) | Runnable end-to-end scripts |
| [`plugins`](plugins) | Claude Code plugin (`keyless-escrow`) |

## Documentation

- [specs/protocol.md](specs/protocol.md): the normative authorization model and wire formats
- [docs/architecture.md](docs/architecture.md): how the pieces fit together
- [docs/atomic-swap.md](docs/atomic-swap.md): custody-free P2P swaps. [docs/jito.md](docs/jito.md): atomic bundle settlement
- [docs/custodial.md](docs/custodial.md): the custodial backend and admin/moderator console (`nirholas/atomic` pattern)
- [docs/security-model.md](docs/security-model.md): threat model and trust assumptions
- [program/AUDIT.md](program/AUDIT.md): audit scope and invariants. [docs/deployment.md](docs/deployment.md): mainnet runbook
- [SECURITY.md](SECURITY.md) | [CONTRIBUTING.md](CONTRIBUTING.md) | [CHANGELOG.md](CHANGELOG.md)

## Security model

The SDK ships **offline security-invariant tests** (`npm test -w keyless-escrow`) that check the construction rather than assert it: required signers are exactly `{vault, authorizer}`, destinations are fixed before the vault signs, any destination change breaks the signed message (a theft attempt fails), and only the designated authorizer can complete each outcome.

The `program` backend was exercised against a Solana validator during development: opening deposits into the keyless PDA vault, the arbiter releases to the seller, and an unauthorized signer attempting to release is rejected by the program. The program is not currently deployed to a public cluster, so deploy it before relying on that backend.

**Trust note (presign backend):** the guarantee rests on the ephemeral vault key actually being destroyed. The SDK generates it, never persists it, never returns it, and overwrites it after signing, but JavaScript's managed memory cannot prove zeroization. For a vault that is keyless by construction, use the `program` backend (a PDA has no private key in existence).

## FAQ

### What is a keyless escrow on Solana?

An escrow whose vault has no private key that anyone can use to move the funds. With the `presign` backend the vault key pre-signs the four fixed outcomes and is then destroyed. With the `program` backend the vault is a Program Derived Address, which has no private key at all.

### Can the moderator (arbiter) steal the funds?

No. The arbiter can choose `release:by-arbiter` (pay the seller) or `refund:by-arbiter` (pay the buyer). Both destinations were fixed at funding time, and no outcome pays any other address, including the arbiter.

### What are the four escrow outcomes?

`release:by-buyer`, `release:by-arbiter`, `refund:by-seller` and `refund:by-arbiter`. The table in [The insight](#the-insight) shows who is paid and who authorizes each one.

### Which backend should I use: presign, program or custodial?

Use `presign` to integrate quickly with no program deploy. Use `program` when you want a vault that is keyless by construction, after you deploy the Anchor program. Use `custodial` when the platform wants to hold the keys and let moderators release from the web console in `apps/dashboard`.

### Does it support atomic swaps and Jito bundles?

Yes. `AtomicSwapClient` swaps two assets (SPL tokens or native SOL) between two signers in one transaction, and `{ viaBundle: true }` on `settle` or `execute` sends the transaction as a Jito bundle with the required tip. Bundle delivery needs a mainnet block engine; see [docs/jito.md](docs/jito.md).

### Can an AI agent use it?

Yes. `keyless-escrow-mcp` exposes the lifecycle as MCP tools, and the repo ships a Claude Code plugin. Run the server with only the arbiter key and it can declare a dispute winner but cannot move funds anywhere the buyer did not pre-authorize.

### How do I charge for escrow as an API?

Run `keyless-escrow-x402` with `X402_PAY_TO` set to your payee address. It gates `POST /escrow/open` and `POST /escrow/settle` behind x402 payments, `$0.10` and `$0.05` by default, configurable with `X402_OPEN_PRICE` and `X402_SETTLE_PRICE`.

### Is the program deployed, and has it been audited?

The Anchor program is not deployed on devnet or mainnet-beta as of 2026-12-10, and no audit report is recorded in this repository. [program/AUDIT.md](program/AUDIT.md) is a scope and invariants brief for an auditor, not an audit result, and [docs/deployment.md](docs/deployment.md) is the deploy runbook.

### What is the license?

The [LICENSE](LICENSE) file states all rights reserved. Some package manifests declare MIT, which conflicts with it, so confirm with the author before reusing the code.

## Development

```bash
npm install
npm test --workspaces --if-present   # run every package's tests
npm run build --workspaces --if-present
```

## License

All rights reserved. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/solana-marketplace-escrow&type=Date)](https://www.star-history.com/#nirholas/solana-marketplace-escrow&Date)

<!-- three.ws:growth -->
## Support the project

If solana-marketplace-escrow saves you time, **[star it on GitHub](https://github.com/nirholas/solana-marketplace-escrow)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=solana-marketplace-escrow%3A%20Solana%20escrow%20SDK%3A%20non-custodial%2C%20smart-contract%20escrow%20where%20the%20vault%20has%20no%20private%20key%2C%20so&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-marketplace-escrow) · [Share on Bluesky](https://bsky.app/intent/compose?text=solana-marketplace-escrow%3A%20Solana%20escrow%20SDK%3A%20non-custodial%2C%20smart-contract%20escrow%20where%20the%20vault%20has%20no%20private%20key%2C%20so%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-marketplace-escrow) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-marketplace-escrow) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-marketplace-escrow&t=solana-marketplace-escrow%3A%20Solana%20escrow%20SDK%3A%20non-custodial%2C%20smart-contract%20escrow%20where%20the%20vault%20has%20no%20private%20key%2C%20so) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-marketplace-escrow&title=solana-marketplace-escrow%3A%20Solana%20escrow%20SDK%3A%20non-custodial%2C%20smart-contract%20escrow%20where%20the%20vault%20has%20no%20private%20key%2C%20so)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/solana-marketplace-escrow` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/solana-marketplace-escrow/issues) or [start a discussion](https://github.com/nirholas/solana-marketplace-escrow/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/solana-marketplace-escrow)](https://github.com/nirholas/solana-marketplace-escrow/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
