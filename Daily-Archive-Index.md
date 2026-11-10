# 🗄️ Daily Archive Index

Welcome to the chronological archive index for **Troubles Trading Post**. Every morning at **1:00 AM EST (`America/Toronto`)**, our automated GitHub Action (`scripts/generate_daily_post.py`) commits the day's full Markdown alpha brief to `/posts/` and updates `/data/archive.json` and `index.html`.

---

## 📅 Published Editions Log (November 2026)

| Date | Edition Link | Top 5 Tokens (`#00ff66`) | Top 5 NFTs (`#00f3ff`) | Key On-Chain Highlight |
| :--- | :--- | :--- | :--- | :--- |
| **2026-11-10** *(Live)* | [`posts/2026-11-10-alpha-brief.md`](../blob/main/posts/2026-11-10-alpha-brief.md) | `$MORI`, `$KNTQ`, `$SLOP`, `$CIFORUS`, `$ARXAI` | `Fungo Genesis`, `Moods (GVC)`, `Elysium Souls`, `Golden Pixels`, `Schallern` | `$KNTQ` $340k net whale DEX inflow; `Fungo Genesis` Zama FHE mint today. |
| **2026-11-09** | [`posts/2026-11-09-alpha-brief.md`](../blob/main/posts/2026-11-09-alpha-brief.md) | `$HYPER`, `$LIQUID`, `$MAXI`, `$VFX`, `$HUNTR` | `Primate Legends`, `My Shadow`, `ANYWAY`, `Glyph Visages`, `Minehood Miners` | `$HYPER` crossed $33.25M presale with 7 smart money entities ($265k/24h). |
| **2026-11-08** | [`posts/2026-11-08-alpha-brief.md`](../blob/main/posts/2026-11-08-alpha-brief.md) | `$HYPER`, `$LIQUID`, `$MAXI`, `$SLOP`, `$OBY` | `ANYWAY`, `Primate Legends`, `My Shadow`, `Cogito Agents`, `Minehood Miners` | 3 Automated Whale Exclusion Checks (`CEX Dump`, `Wash-Trading`, `Sybil Bundles`) deployed. |
| **2026-11-07** | [`posts/2026-11-07-alpha-brief.md`](../blob/main/posts/2026-11-07-alpha-brief.md) | `$ALPE`, `$HYPER`, `$LIQUID`, `$MAXI`, `$HUNTR` | `Primate Legends`, `Glyph Visages`, `Mintegra`, `Schallern`, `Hood Junkies` | Inaugural 1:00 AM EST automated dispatch & neon cyberpunk UI launch. |

---

## 🔍 How to Query the Archive Programmatically

### 1. Via Static JSON (`/data/archive.json`)
Your frontend or external scripts can fetch the entire historical dataset in a single request:
```bash
curl -s [https://raw.githubusercontent.com/YOUR_USERNAME/troubles-trading-post/main/data/archive.json](https://raw.githubusercontent.com/YOUR_USERNAME/troubles-trading-post/main/data/archive.json) | jq '.[0]'