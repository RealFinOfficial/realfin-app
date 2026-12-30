# RealFin App

DeFi dashboard frontend for the RealFin chain, built with React, TypeScript,
Vite, and Tailwind CSS. Wallet connectivity uses CosmJS with Keplr-compatible
chain info.

## Pages

| Route         | Page      |
| ------------- | --------- |
| `/login`      | Login     |
| `/dashboard`  | Dashboard |
| `/lend`       | Lend      |
| `/bonds`      | Bonds     |
| `/stocks`     | Stocks    |
| `/crypto`     | Crypto    |
| `/rwa`        | RWA       |
| `/chain-data` | ChainData |
| `/stake`      | Stake     |

## Getting started

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

The dev server starts with Vite's default settings. No environment variables
are required by the current codebase.

## Scripts

| Command             | Description                          |
| ------------------- | ------------------------------------ |
| `npm run dev`       | Start the Vite dev server            |
| `npm run build`     | Production build into `dist/`        |
| `npm run preview`   | Preview the production build locally |
| `npm run lint`      | Run ESLint                           |
| `npm run typecheck` | Run TypeScript type checking         |

## Chain configuration

Wallet chain info lives in `src/wallet/chainInfo.ts` (chain ID `realfin`).
By default it points at a local node:

- RPC: `https://localhost:26657`
- REST: `https://localhost:1317`

Update those endpoints there if you run against a different node or network.

## Project layout

```text
src/
  components/   Shared UI (Layout)
  context/      React context providers
  pages/        Route pages (Dashboard, Lend, Bonds, ...)
  wallet/       Wallet auth, chain info, tx extensions
```
