
# Fryday — NFT-DEX Marketplace

Project details for the NFT-DEX Marketplace prototype contained in this workspace.

## Overview

This repository contains a minimal Clarity smart contract (NFT-DEX Marketplace) and a test harness designed to run with the Clarinet / Clarinet JS SDK testing environment.

The contract is intentionally small and implements a basic NFT trait and two public functions as stubs:

- `create-nft-listing` — create a listing for an NFT (stubbed response)
- `execute-trade` — execute a trade against a listing (stubbed response)

The project uses the Hiro/Stacks Clarinet tooling and runs TypeScript tests via Vitest with the `vitest-environment-clarinet` environment.

## Repository layout

- `NFT-DEX-Marketplace/contracts/` — Clarity contract(s). Primary contract: `NFT-DEX-Marketplace.clar`
- `NFT-DEX-Marketplace/tests/` — Vitest tests for the contract(s)
- `NFT-DEX-Marketplace/package.json` — scripts and dependencies used for running tests
- `Clarinet.toml`, `settings/` — Clarinet configuration

## Requirements & assumptions

- Node.js (recommended v16+)
- npm or compatible package manager
- Clarinet (for local chain tooling). Tests use `vitest-environment-clarinet` so Clarinet is expected to be available in the environment. If you prefer, follow the Clarinet installation guide from Hiro: https://docs.hiro.so/clarinet

Notes: If Clarinet is not installed globally, the tests may still work because `vitest-environment-clarinet` can bring up a simnet environment, but having Clarinet available ensures parity with Clarinet configuration files in the repo.

## Setup

Open a terminal (PowerShell on Windows) and run:

```powershell
cd NFT-DEX-Marketplace
npm install
```

This installs the dev/test dependencies listed in `package.json` (including `vitest`, `vitest-environment-clarinet`, and `@hirosystems/clarinet-sdk`).

## Running tests

There are a few test scripts configured in `NFT-DEX-Marketplace/package.json`:

- `npm test` — run tests once (uses `vitest run`)
- `npm run test:report` — run tests with coverage and cost reporting (`vitest run -- --coverage --costs`)
- `npm run test:watch` — watch tests and contract files for changes and re-run `test:report` on change (requires `chokidar-cli`)

Example (PowerShell):

```powershell
cd NFT-DEX-Marketplace
npm test
```

If your environment requires Clarinet to be installed separately, install Clarinet first (see the Clarinet docs) and then run the same commands above.

## Contract details (quick)

File: `NFT-DEX-Marketplace/contracts/NFT-DEX-Marketplace.clar`

- Implements an `nft-trait` with helper read-only functions and a `transfer` signature for compatibility with external NFT contracts.
- Public functions present as simple stubs to demonstrate intended behavior:
	- `create-nft-listing(nft-contract, token-id, price)`
	- `execute-trade(listing-id, shares-to-buy)`

These functions currently return stubbed `ok` responses. They are a good starting point for expanding the marketplace logic (listing lifecycle, order book, settlement, fees, share accounting, etc.).

## Extending the project

Some obvious next steps if you want to continue development:

- Implement real storage for listings (map of listings, ownership, pricing)
- Add validation (ownership checks on listing creation, price checks, sufficient balances)
- Implement trade settlement and partial fills (if doing fractional shares)
- Add more unit tests and integration tests using the Clarinet JS SDK
- Add a simple front-end or scripts to deploy/interact with the contract

## Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repository and create a feature branch
2. Add/modify Clarity contracts in `contracts/` and tests in `tests/`
3. Run `npm test` to ensure tests pass
4. Open a pull request describing changes

## License & contact

This repository does not specify an author in `package.json`. Add or update licensing and author information as appropriate for your project.

---

If you'd like, I can also:

- Add a short badge and usage example to the top of this README
- Create a `README.md` inside `NFT-DEX-Marketplace/` with a focused developer guide
- Implement one or two example tests that exercise `create-nft-listing` and `execute-trade`

Requirements coverage: Created a detailed project README at repository root with setup, test instructions, contract summary, and next steps. (Done)

