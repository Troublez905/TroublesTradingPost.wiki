Welcome to the TroublesTradingPost wiki!

**Troubles Trading Post** is an automated crypto and NFT alpha intelligence platform, daily research publication, and MEV (Maximal Extractable Value) educational lab. Every morning at **1:00 AM EST (America/Toronto)**, our autonomous trading agent scans on-chain orderflow, whale wallet clusters, and smart contract deployments to publish an actionable morning briefing before the market wakes up.

> **Disclaimer:** *All content published by Troubles Trading Post is strictly for informational, research, and educational purposes. Nothing in this repository or wiki constitutes financial, investment, legal, or trading advice. Cryptocurrencies and NFTs are highly speculative and volatile assets.*

---

## Core Ecosystem Modules

### 1. Daily 1:00 AM Alpha & Execution Brief

Published daily to the live web interface, archived in GitHub (`posts/` and `data/archive.json`), and dispatched via morning email digest. Each edition breaks down into four color-coded neon channels on a `#050508` cyberpunk interface:

* **Top 5 Tokens to Watch (Neon Green `#00ff66`):** High-traction presales, Token Generation Events (TGEs), Layer-2/Layer-3 infrastructure plays, and newly seeded DEX pairs expected to move within 24–48 hours.
* **Top 5 NFTs to Watch (Neon Cyan `#00f3ff`):** Curated generative art drops, gamified mints, and high-velocity collections backed by verified allowlist whale reserves.
* **Morning Game Plan (Neon Magenta `#ff007f`):** Pre-market setup checklists, anti-MEV sniping execution rules (such as the 90-second post-launch cooldown rule), and strict profit-scaling targets (50% principal off at 2x, 15% trailing stops).
* **What to Watch Out For (Electric Purple `#bf00ff`):** Contract security audits, liquidity lock verifications, and automated trap disqualifications.

### 2. On-Chain Whale & Smart Money Scoring Engine

Rather than relying on social hype alone, every asset featured in the daily post is vetted through our FastAPI ingestion pipeline (`app.py`), which aggregates real-time webhooks from **Nansen Smart Alerts** and **Arkham Intelligence**:

* **Accumulation Status:** Tracks net USD inflows across labeled *Smart DEX Traders*, *Top 0.1% PnL Wallets*, and *Tier-1 VC Entities* over a rolling 24-hour window, alongside net CEX outflow percentages.
* **Top 10 Holder Concentration:** Audits non-contract, ex-liquidity-pool holder distribution to ensure healthy dispersion (targeting $< 18\%$ held by the top 10 wallets).
* **Cross-Source Confluence:** Assets triggering accumulation alerts on both Nansen and Arkham simultaneously receive a **1.5x conviction score multiplier**.
* **Morning Watch Item:** Pinpoints exact order book support levels, bridge TVL thresholds, or mint gas spike triggers (in Gwei / micro-lamports).

### 3. Automated Exclusion Red Flags (Anti-Rug Filter)

Our scanner automatically disqualifies candidate tokens and mints that trigger any of our three core trap rules:

1. **The "CEX Dump Setup":** Any asset where $> 1\%$ of circulating supply flows into Binance, Coinbase, or Bybit hot wallets within 12 hours of an unlock or listing.
2. **Wash-Trading Bounces:** Volume spikes $> 300\%$ that lack a proportional increase in Unique Active Wallets (UAW).
3. **Sybil Sniper Bundles:** Contracts where $20+$ fresh wallets were funded by the deployer address minutes prior to liquidity injection to artificially game holder counts and launch volume.

### 4. Troubles MEV Command Center

An interactive sandbox and quantitative execution lab built to visualize and capture non-toxic mempool value:

* **Cross-DEX Atomic Arbitrage:** Uses 0%-fee Balancer V2 and Aave V3 Flash Loans to equalize price spreads across Uniswap V2/V3, Sushiswap, Curve, and Raydium/Orca with zero upfront capital risk.
* **MEV-Share Backrun Kickbacks:** Connects to Flashbots MEV-Share and MEVBlocker streams to backrun large whale swaps, restoring pool equilibrium while capturing arbitrage spreads.
* **DeFi Liquidation Sniper:** Monitors borrower Health Factors ($HF < 1.0$) on Aave V3 and Morpho to execute atomic flash-loan liquidations.
* **Strict Atomic Profit Guard:** Enforces on-chain verification (`endingBalance >= startingBalance + flashLoanFee + builderBribe + minNetProfit`) inside `TroublesMEVExecutor.sol`—reverting unprofitable transactions automatically.

---

## Repository & Wiki Navigation

* **[[Architecture & Data Pipeline]]:** Deep dive into the FastAPI webhook listener (`app.py`), SQLite candidate scoring, and Nansen/Arkham payload schemas.
* **[[Daily Automation & GitHub Actions]]:** How `.github/workflows/daily-post.yml` and `scripts/generate_daily_post.py` build, archive, and deploy each morning's edition at `0 1 * * *` (America/Toronto).
* **[[MEV Protection & RPC Presets]]:** Optimal priority fee, compute unit, and builder bribe configurations for Ethereum (Flashbots Protect / MEVBlocker) and Solana (Jito Bundles).
* **[[Troubles MEV Command Center Guide]]:** Documentation for `TroublesMEVExecutor.sol`, constant-product ($x \cdot y = k$) optimal trade sizing, and paper-trading simulations.
* **[[Daily Archive Index]]:** Full chronological log of all past **Troubles Trading Post** alpha dispatches.

---

## Quick Start for Contributors & Operators

1. **View the Live Terminal:** Open `index.html` or visit the deployed GitHub Pages URL to browse today's live alpha brief, inspect historical archives, or run the interactive Contract Red-Flag Scanner.
2. **Run the Webhook Scoring Server:**
```bash
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000

```


3. **Trigger a Manual Alpha Build:**
```bash
export GEMINI_API_KEY="your_api_key"
python scripts/generate_daily_post.py

```



---

*Stay sharp, protect your principal, and trade the data. — **Troubles Trading Post Elite Desk***