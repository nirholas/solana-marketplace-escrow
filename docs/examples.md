# solana-marketplace-escrow examples

Non-custodial Solana escrow where the vault has no usable private key, so a marketplace moderator can release funds but never steal them. TypeScript SDK, Anchor PDA program, atomic Jito settlement, MCP server and x402 API.

## Example 1

```bash
git clone https://github.com/nirholas/solana-marketplace-escrow.git
cd solana-marketplace-escrow
npm install && npm run build
```

## Example 2

```bash
node --experimental-strip-types examples/devnet-lifecycle.ts
```

## Example 3

```bash
npm install
npm test --workspaces --if-present   # run every package's tests
npm run build --workspaces --if-present
```


Every snippet above is taken from the [repository documentation](https://github.com/nirholas/solana-marketplace-escrow#readme).
