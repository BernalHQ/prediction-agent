# prediction-agent

## Project Overview

Ethereum smart contract project built with **Hardhat v3** (JavaScript / ESM).

## Tech Stack

- **Hardhat v3** - Development framework
- **Solidity 0.8.28** - Smart contract language
- **Ethers.js v6** - Ethereum library
- **Mocha + Chai** - Testing framework
- **Hardhat Ignition** - Deployment system

## Project Structure

```
prediction-agent/
├── contracts/          # Solidity smart contracts
├── test/               # Mocha tests
├── ignition/
│   └── modules/        # Ignition deployment modules
├── hardhat.config.js   # Hardhat configuration
└── package.json
```

## Common Commands

```bash
# Compile contracts
npm run compile

# Run tests
npm test

# Start local node
npm run node

# Deploy with Ignition (local)
npx hardhat ignition deploy ignition/modules/Counter.js

# Deploy to Sepolia
npx hardhat ignition deploy ignition/modules/Counter.js --network sepolia
```

## Environment Variables

Create a `.env` file in the project root (never commit this file):

```
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_API_KEY
SEPOLIA_PRIVATE_KEY=0xYOUR_PRIVATE_KEY
```

## Notes

- Uses ESM (`"type": "module"` in package.json) — all JS files use `import`/`export`
- Node.js 22 LTS is recommended (Hardhat v3 does not officially support Node 23)
