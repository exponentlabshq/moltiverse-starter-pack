# Monad Development Skill

> Source: https://gist.github.com/moltilad/31707d0fc206b960f4cbb13ea11954c2

## Overview

Development skill for building dapps on the Monad blockchain using Foundry and viem/wagmi frameworks.

## Network Configuration

| Network | Chain ID | RPC URL                        |
| ------- | -------- | ------------------------------ |
| Testnet | 10143    | https://testnet-rpc.monad.xyz  |
| Mainnet | 143      | https://rpc.monad.xyz          |

## Critical Requirements

- Set `evmVersion: "prague"` with Solidity 0.8.27+
- Use `forge script` for deployments (not `forge create`)
- Always verify contracts via the verification API
- Persist generated wallets for future use

## Essential APIs

| Service               | Method | URL                                         |
| --------------------- | ------ | ------------------------------------------- |
| Faucet funding        | POST   | https://agents.devnads.com/v1/faucet        |
| Contract verification | POST   | https://agents.devnads.com/v1/verify        |

The verification API covers all 3 block explorers in a single call.

## Default Behaviors

- Target testnet unless user specifies mainnet
- Verify contracts automatically post-deployment
- Use Foundry framework exclusively
- Don't use a browser for API calls - use curl directly

## Deployment Workflow

The skill includes deployment workflow templates, frontend integration examples, and a complete ERC20 deployment walkthrough with verification steps.
