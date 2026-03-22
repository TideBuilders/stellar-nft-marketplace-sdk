# stellar-nft-marketplace-sdk

> A composable developer SDK and React UI kit for building NFT marketplaces on
> Stellar — powered by Soroban smart contracts for escrow and NFT standard compliance.

## Overview

`stellar-nft-marketplace-sdk` is a **monorepo** that ships two things:
1. A **TypeScript SDK** (`@stellar-nft/sdk`) — wraps all Soroban contract calls into clean,
   typed async functions any developer can drop into their marketplace app
2. A **React UI Kit** (`@stellar-nft/ui-kit`) — pre-built, styled components for listing,
   bidding, and gallery views, built with Tailwind and fully documented in Storybook

---

## 🏗️ Technical Architecture

### Smart Contracts (`/contracts`)
- `nft_standard`: Rust/Soroban — implements a Stellar-native NFT with on-chain metadata,
  transfer, and approval logic aligned with SEP standards
- `escrow`: Rust/Soroban — holds funds during bid/ask negotiation, releasing atomically
  on settlement or returning on cancellation

### SDK Package (`/packages/sdk`)
- Pure **TypeScript** library using `@stellar/stellar-sdk` and Soroban RPC
- Exports: `createListing()`, `placeBid()`, `settleTrade()`, `fetchListings()`
- Fully typed with generated contract bindings; publishable to npm

### UI Kit (`/packages/ui-kit`)
- **React 18** components styled with **Tailwind CSS**
- **Storybook** for isolated component development and documentation
- Components: `<ListingCard>`, `<BidModal>`, `<GalleryGrid>`

---

## 🌊 Drips Wave Program

This repository is an **active participant in the [Drips Wave Program](https://www.drips.network/)** —
a decentralized funding protocol that streams token rewards to contributors who solve labeled
GitHub issues.

### How to Earn Rewards as a Contributor

1. **Register on Drips**
   - Go to [drips.network](https://www.drips.network/) and connect your wallet
   - Find `stellar-nft-marketplace-sdk` in the Projects directory

2. **Browse Open Issues**
   - All funded issues are in the [Issues tab](../../issues) and labeled:
     - 🟢 `drips:trivial` — Storybook stories, type fixes, README improvements (~$25–$50)
     - 🟡 `drips:medium` — New SDK methods, additional UI components, test suites (~$100–$250)
     - 🔴 `drips:high` — Escrow contract logic, SDK architecture, security audits (~$300–$800)

3. **Claim an Issue**
   - Comment `/claim` on your chosen issue
   - Do not begin work until a maintainer approves your claim

4. **Submit Your Work**
   - Open a PR referencing the issue (e.g., `Closes #7`)
   - SDK changes must include unit tests; contract changes must include Soroban test cases

5. **Get Paid**
   - Merged PRs trigger automatic Drips reward streaming to your registered wallet

---

## 📁 Project Structure
```
stellar-nft-marketplace-sdk/
├── packages/
│   ├── sdk/
│   │   └── src/
│   │       ├── index.ts
│   │       ├── contracts/
│   │       │   ├── escrow.ts       # Escrow contract bindings
│   │       │   └── nft.ts          # NFT contract bindings
│   │       ├── utils/
│   │       │   ├── format.ts       # Token/metadata formatting
│   │       │   └── rpc.ts          # Soroban RPC helpers
│   │       └── types/index.ts
│   └── ui-kit/
│       └── components/
│           ├── ListingCard/        # NFT listing display
│           ├── BidModal/           # Bid placement modal
│           └── GalleryGrid/        # Responsive NFT grid
├── contracts/
│   ├── escrow/src/
│   │   └── lib.rs
│   └── nft_standard/src/
│       ├── lib.rs
│       └── metadata.rs
├── tests/
├── examples/
│   └── basic-marketplace/
├── scripts/
│   ├── deploy_all.ts
│   └── mint_sample.ts
└── turbo.json
```

## Getting Started
```bash
# Install all workspace packages
npm install

# Build contracts
cargo build --manifest-path contracts/escrow/Cargo.toml --target wasm32-unknown-unknown --release

# Run Storybook
cd packages/ui-kit && npm run storybook

# Use the SDK in your project
npm install @stellar-nft/sdk
```

## License
Tidebuilders
