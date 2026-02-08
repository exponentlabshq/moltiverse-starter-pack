# Monad Network Information

> Source: https://docs.monad.xyz

## Overview

Monad is a Layer-1 blockchain emphasizing high performance, true decentralization, and EVM compatibility. Public mainnet launched November 24, 2025.

## Key Performance Metrics

| Metric      | Value                    |
| ----------- | ------------------------ |
| Throughput  | 10,000 transactions/sec |
| Block time  | 400ms                   |
| Finality    | 800ms                   |

## Architectural Innovations

1. **MonadBFT** - BFT consensus mechanism addressing the tail-forking problem
2. **RaptorCast** - Efficient block transmission protocol
3. **Asynchronous Execution** - Pipelining that increases execution time budgets
4. **Parallel Execution & JIT Compilation** - Optimized transaction processing
5. **MonadDb** - Ethereum state storage system

## Mainnet Network Details

| Detail           | Value         |
| ---------------- | ------------- |
| Network Name     | Monad Mainnet |
| Chain ID         | 143           |
| Currency Symbol  | MON           |
| Current Version  | v0.12.8 / MONAD_EIGHT |

## Block Explorers

| Explorer         | URL                            |
| ---------------- | ------------------------------ |
| MonadVision      | https://monadvision.com        |
| Monadscan        | https://monadscan.com          |
| Socialscan       | https://monad.socialscan.io    |
| Network Viz      | https://gmonads.com            |

## Public RPC Endpoints

| Provider       | HTTP URL                              | Rate Limit | Batch Limit |
| -------------- | ------------------------------------- | ---------- | ----------- |
| QuickNode      | https://rpc.monad.xyz                 | 25 rps     | 100         |
| Alchemy        | https://rpc1.monad.xyz                | 15 rps     | 100         |
| Goldsky Edge   | https://rpc2.monad.xyz                | 300/10s    | 10          |
| Ankr           | https://rpc3.monad.xyz                | 300/10s    | 10          |
| MF             | https://rpc-mainnet.monadinfra.com    | 20 rps     | 1           |

All endpoints support WebSocket connections (prefix: `wss://`).

## Key Canonical Contracts

Notable deployed contracts include Wrapped MON, ERC-4337 EntryPoint versions, Permit2, Safe smart accounts, and Multicall3.

- **Multicall3:** `0xcA11bde05977b3631167028862bE2a173976CA11`

## Developer Resources

- Full EVM bytecode compatibility
- Ethereum RPC API compatibility
- Open-source codebase (C++ and Rust)
- Deploy guides: Foundry, Hardhat, Remix
