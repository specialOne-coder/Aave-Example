# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a Hardhat/Solidity smart contract project ("dispenser") — a DeFi lending/borrowing protocol wrapper around Aave. It is a single-package Node.js project (not a monorepo) with no backend API, no frontend, and no database.

### Node.js version
Hardhat 2.9.3 requires Node.js 12, 14, or 16. Use **Node 16** via nvm (`nvm use 16`). The VM is configured with `nvm alias default 16`.

### Environment setup
A `.env` file (gitignored) is needed with `PRIVATE_KEY` and optionally `NETWORK_API_KEY` for the Hardhat config to load without errors. For local development, any valid hex private key works (e.g. `PRIVATE_KEY=0x0000000000000000000000000000000000000000000000000000000000000001`).

### Known source code issues
The Solidity contracts **do not compile** due to issues in the existing source code:
- `hardhat.config.js` sets `solidity: '0.8.1'` but interface files (`contracts/interfaces/*.sol`) require `^0.8.7`.
- `Lending.sol` has a syntax error on the contract declaration line (missing comma).
- `Lending.sol` references undefined variables (`dai`, `s_tokenToPriceFeed`, `amount` vs `_amount`).
- `Lending.sol` assigns to a `constant` variable in the constructor.
- `@chainlink/contracts` is imported but not listed in `package.json` (install with `npm install --no-save @chainlink/contracts@0.4.1`).
- `test/sample-test.js` references a `Greeter` contract that does not exist.

These are **code issues**, not environment issues. `npx hardhat compile` and `npx hardhat test` will fail until these are fixed.

### Running the local development node
```bash
npx hardhat node --no-deploy
```
This starts a JSON-RPC server at `http://127.0.0.1:8545` with 20 funded test accounts. The `--no-deploy` flag skips contract deployment (which would fail due to compilation errors).

### Available Hardhat commands
See `npx hardhat help` for all tasks. Key ones: `compile`, `test`, `node`, `accounts`, `deploy`, `console`, `run`.

### Lint
No linting tools (ESLint, Solhint, Prettier) are configured in this project.
