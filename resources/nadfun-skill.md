# NadFun Integration Guide

> Source: https://nad.fun/skill.md

## Overview

NadFun is a Monad blockchain token launchpad featuring bonding curves, enabling users to trade tokens, launch new ones, and monitor events using pure viem.

## Documentation Modules

| Module       | Function                             |
| ------------ | ------------------------------------ |
| skill.md     | Architecture and setup fundamentals  |
| ABI.md       | Smart contract interfaces            |
| QUOTE.md     | Pricing and curve state queries      |
| TRADING.md   | Buy/sell operations and signatures   |
| TOKEN.md     | Balance and transfer operations      |
| CREATE.md    | Token launching and uploads          |
| INDEXER.md   | Event history retrieval              |
| AGENT-API.md | REST API and key management          |
| WALLET.md    | Account generation                   |
| AUSD.md      | Cross-chain swaps and vaults         |

## Network Configuration

Two environments available (testnet/mainnet) with distinct chain IDs, RPC endpoints, and contract addresses for router, bonding curve, lens, and factory contracts.

## Key Technical Components

**Bonding Curve Mechanics:** Tokens begin on curves where price appreciation occurs with increased purchases. Progress tracking ranges from 0-10000 (representing 0-100%).

**Graduation Process:** When reserve targets are met, tokens transition from bonding curves to Uniswap V3 decentralized exchanges.

**Permit Signatures:** Off-chain signing via EIP-2612 enables gasless approvals through the `generatePermitSignature()` function.

## Authentication Details

Login functionality exists solely for API key administration. All core features - trading, creation, queries - operate without authentication. Rate limiting applies: 10 requests/minute baseline, 100 with valid API keys.

## Critical Implementation Requirements

- Gas estimation required before all transactions
- Deadlines must be future timestamps (recommended: current time + 300 seconds)
- Slippage buffers essential for output calculations
- Permit nonces require fresh fetching pre-signing

## Common Error Conditions

| Error                | Description                        |
| -------------------- | ---------------------------------- |
| InsufficientAmount   | Insufficient token or MON balance  |
| DeadlineExpired      | Transaction deadline has passed    |
| AlreadyGraduated     | Token has graduated to Uniswap V3 |
| BondingCurveLocked   | Bonding curve is locked            |
| InvalidProof         | Invalid proof provided             |
