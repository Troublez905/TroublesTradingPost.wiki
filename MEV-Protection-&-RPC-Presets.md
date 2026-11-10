# 🛡️ MEV Protection & RPC Presets

Welcome to the execution security and RPC routing guide for **Troubles Trading Post**. When sniping newly seeded liquidity pools, claiming TGE allocations, or minting high-demand NFT drops, broadcasting transactions to public mempools exposes orders to frontrunning and sandwich attacks.

This page documents our calibrated **Private RPC endpoints**, **EIP-1559 priority fee tiers**, and **Solana Jito bundle tips** used across the Morning Game Plan.

---

## 1. Ethereum & EVM Networks (Private RPCs & MEV-Boost)

On Ethereum Mainnet, Base, and Arbitrum, transactions must bypass the public mempool and route directly to block builders via private RPCs or Orderflow Auctions (OFAs).

### Recommended Private RPC Endpoints

| Provider | RPC Endpoint URL | Key Benefit |
| :--- | :--- | :--- |
| **Flashbots Protect (Fast)** | `https://rpc.flashbots.net/fast` | Routes to all major builders (`Flashbots`, `Beaver`, `Titan`, `Rsync`); zero frontrun leakage; automatic revert protection. |
| **MEVBlocker** | `https://rpc.mevblocker.io` | Aggregates across builders and returns up to **90% backrun kickbacks** directly to the sender wallet. |
| **Titan Builder RPC** | `https://rpc.titanbuilder.xyz` | Direct low-latency line to Titan Builder for time-sensitive block-top inclusion. |

### EIP-1559 Gas & Priority Fee Calibration

Always set `maxFeePerGas` to $(2 \times \text{Base Fee}) + \text{Max Priority Fee}$ so transactions do not stall if the base fee jumps by $12.5\%$ across consecutive blocks.

| Execution Scenario | Max Priority Fee (`maxPriorityFeePerGas`) | Direct Builder Bribe (`block.coinbase`) | Slippage Tolerance |
| :--- | :--- | :--- | :--- |
| **Routine Protected Swap** | `1.5 – 3.0 Gwei` | None (RPC default) | `≤ 0.5%` |
| **Contested TGE / New LP Entry** | `5.0 – 15.0 Gwei` | `0.005 – 0.02 ETH` | `≤ 1.0% - 1.5%` |
| **High-Velocity NFT Gas War** | `25.0 – 80.0+ Gwei` | `0.02 – 0.10 ETH` | Exact Mint Price |
| **Atomic MEV Backrun Bundle** | `0 – 1.0 Gwei` (Tip paid via coinbase) | `75% – 90%` of gross spread | Strict Atomic Revert |

---

## 2. Solana Network (Compute Budget & Jito Bundles)

On Solana, transaction inclusion depends on two separate parameters:
1. **Compute Unit (CU) Priority Fee:** Paid to the current slot leader via `ComputeBudgetProgram`.
2. **Jito MEV Tip:** Paid via a direct SOL transfer to one of Jito's