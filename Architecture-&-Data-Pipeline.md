# 📡 Architecture & Data Pipeline

Welcome to the backend systems and data pipeline documentation for **Troubles Trading Post**. Rather than relying on unverified social hype, our autonomous alpha engine uses an event-driven ingestion pipeline (`app.py`) to capture real-time whale movements and smart-money accumulation from **Nansen Smart Alerts** and **Arkham Intelligence**, score candidates quantitatively in SQLite, and pipe the highest-conviction assets into our daily 1:00 AM EST (`America/Toronto`) synthesis workflow.

---

## 1. End-to-End Pipeline Topology

```text
┌───────────────────────────────────────┐     ┌───────────────────────────────────────┐
│      Nansen Smart Alerts (Webhook)    │     │   Arkham Intelligence (Entity/Whale)  │
│  • Smart Money Netflow > $25,000/24h  │     │  • Tier-1 VC / Market Maker Transfers │
│  • ≥3 Labeled Wallets in 6h Window    │     │  • DEX Swaps ≥ $50,000 (New Pools)    │
└───────────────────┬───────────────────┘     └───────────────────┬───────────────────┘
                    │  POST /api/webhooks/nansen                  │  POST /api/webhooks/arkham
                    │  (HMAC-SHA256 Verified)                     │  (HMAC-SHA256 Verified)
                    └──────────────────────┬──────────────────────┘
                                           ▼
                    ┌─────────────────────────────────────────────┐
                    │   FastAPI Ingestion Engine (app.py)         │
                    │  • Payload Normalization & Lowercase Addr   │
                    │  • Async SQLite Persistence (aiosqlite)     │
                    └──────────────────────┬──────────────────────┘
                                           │
                                           ▼  00:30 AM EST Aggregation Query
                    ┌─────────────────────────────────────────────┐
                    │   Daily Candidate Scoring Engine            │
                    │  • GET /api/candidates/daily (X-Admin-Key)  │
                    │  • Volume + Whale Count + 1.5x Confluence   │
                    │  • Automated Anti-Rug & Trap Filtering      │
                    └──────────────────────┬──────────────────────┘
                                           │
                                           ▼  01:00 AM EST Cron (scripts/generate_daily_post.py)
                    ┌─────────────────────────────────────────────┐
                    │   Gemini 2.5 Flash + Google Search Grounding│
                    │  • Generates Top 5 Tokens & Top 5 NFTs      │
                    │  • Updates data/archive.json & index.html   │
                    │  • Commits posts/YYYY-MM-DD-alpha-brief.md  │
                    └─────────────────────────────────────────────┘