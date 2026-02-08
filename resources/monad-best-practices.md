# Monad Best Practices for High Performance Apps

> Source: https://docs.monad.xyz/developer-essentials/best-practices

## 1. Web Hosting Configuration

Choose hosting based on traffic patterns and cost structure.

- **Serverless platforms** (Vercel, Railway): Convenient but may carry premium pricing at scale
- **Cloud providers** (AWS): More flexible with commodity pricing

**AWS Production Setup:**
- S3 + CloudFront for static files and CDN
- Lambda for serverless functions
- ECS or EKS for containerized applications
- RDS for databases

## 2. Gas Estimation Optimization

Use hardcoded gas values for transactions with static costs instead of calling `eth_estimateGas`.

- Substantially speeds up wallet workflows
- Avoids potential wallet failures when estimation reverts
- Example: Native token transfers always cost 21,000 gas

## 3. Reducing `eth_call` Latency

### Option A: Multicall Aggregation

Use `Multicall3` contract (deployed at `0xcA11bde05977b3631167028862bE2a173976CA11`):

- Aggregate multiple read requests into a single one
- Effective for fetching balances, allowances, contract parameters simultaneously
- Libraries like viem provide helper functions

**Caveat:** Multicall executes serially, so avoid putting too many expensive calls in one batch.

### Option B: Batch RPC Requests

Submit multiple calls as a single message using library support (e.g., `Promise.all()` in viem).

### Option C: Indexers

For read-heavy applications, indexers eliminate repeated `eth_getLogs` calls.

## 4. Indexing Solutions

| Provider         | Details                                                  |
| ---------------- | -------------------------------------------------------- |
| Allium           | SQL-based access, real-time Kafka/Pub/Sub streams        |
| Envio HyperIndex | Network ID: 10143 (testnet) / 143 (mainnet)              |
| GhostGraph       | Specialized indexing framework                           |
| Goldsky          | Subgraphs (`monad-mainnet`/`monad-testnet`) + Mirror     |
| QuickNode Streams| Dashboard or REST API, webhooks/S3/PostgreSQL            |
| The Graph        | Network ID: `monad-mainnet` / `monad-testnet`            |
| thirdweb Insight | REST API, Chain IDs: 143 (mainnet) / 10143 (testnet)     |

## 5. Nonce Management

Only applies when setting nonces manually.

**Issue:** `eth_getTransactionCount` only updates after a transaction is finalized.

**Solution:** Implement local nonce tracking for multiple rapid transactions from the same wallet.

## 6. Concurrent Transaction Submission

**Before (Sequential):**
```javascript
for (let i = 0; i < TIMES; i++) {
  await WALLET_CLIENT.sendTransaction({...})
}
```

**After (Concurrent):**
```javascript
const promises = Array(BATCH_SIZE)
  .fill(null)
  .map((_, i) => WALLET_CLIENT.sendTransaction({...}))
const hashes = await Promise.all(promises)
```

This pattern improves efficiency through parallelization while maintaining proper nonce sequencing.
