I build web3 apps alone, from Solidity contracts to frontend. Mostly payments, wallets and tokenized stocks.

[vaibhav0xq.com](https://vaibhav0xq.com) · [X](https://x.com/vaibhav_0xq) · [hello@vaibhav0xq.com](mailto:hello@vaibhav0xq.com)

### Kyro

API that checks wallets before you pay them. It answers allow, caution or block with reasons and suggested USDC limit. Live on Arc mainnet, no key needed to try it.

```ts
import { Kyro } from "@kyrodev/sdk";

const kyro = new Kyro();
const check = await kyro.decisions.check(wallet, { useCase: "payment" });

if (check.decision === "allow" && amount <= check.recommendedLimit.amountUsdc) {
  await sendUsdc(wallet, amount);
}
```

- [kyro-devkit](https://github.com/vaibhav0xq/kyro-devkit): TypeScript SDK with zero dependencies, examples in curl and Python, demo agent that checks wallets before it pays invoices
- [kyro-public](https://github.com/vaibhav0xq/kyro-public): app code and OpenAPI 3.1 contract
- [docs](https://docs.thekyro.co) and [live check](https://www.thekyro.co/check)

### Other projects

**[turnstile](https://github.com/vaibhav0xq/turnstile)** · [live](https://turnstile.work) · Solidity, Foundry, WebAuthn, React Three Fiber

Event tickets on Monad testnet. One passkey makes three separate keys: account, door and private data. Entry codes change every 30 seconds, so old screenshots do not work. Live demo runs deployed bytecode on EVM inside your browser.

**[clearbook](https://github.com/vaibhav0xq/clearbook)** · [live](https://clearbook.bond) · TypeScript, React, Rust

Brokerage statements for tokenized stocks on Solana. Rebuilds FIFO, LIFO and HIFO tax lots from wallet history in your browser, with no database. Separate Python script replays same history and compares lots. Rust verifier compares statement hash with memo signed onchain.

**[lumenmarc](https://github.com/vaibhav0xq/lumenmarc)** · [live](https://lumenmarc.netlify.app) · TypeScript, viem, Chainlink

Price and authenticity checks for Coinbase tokenized stocks on Base. Fake tokens pass official factory check, so it trusts only pinned addresses. Chainlink prices stop on weekends and US holidays, so every reading says how old its price is.

**[suho-on-giwa](https://github.com/vaibhav0xq/suho-on-giwa)** · [live](https://www.thesuho.xyz) · Solidity, Hardhat, Next.js

Guarded transfers on GIWA Sepolia. Contract holds ETH for 600 seconds and sender can cancel in that time. If recipient gets flagged, claim is blocked and sender can still take funds back.

### Stack

- **Contracts:** Solidity, Foundry, Hardhat, OpenZeppelin, some Sui Move
- **Chain data:** viem, Envio, Chainlink, Rust for Solana
- **Apps:** TypeScript, React, Next.js, Node.js, Hono, Express, Postgres
