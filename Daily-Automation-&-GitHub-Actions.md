# ⚙️ Daily Automation & GitHub Actions

Welcome to the CI/CD and autonomous publishing documentation for **Troubles Trading Post**. Every morning at **1:00 AM EST (`America/Toronto`)**, our automated pipeline synthesizes the trailing 24 hours of on-chain whale accumulation and grounded web research into a structured alpha brief, archives the Markdown and JSON records in the repository, injects the live payload into `index.html`, and deploys the update to GitHub Pages.

---

## 1. Automated Publishing Lifecycle

```text
[ 00:30 AM EST ]  FastAPI Scoring Engine (app.py) rolls up 24h Nansen + Arkham alerts
        │
        ▼
[ 01:00 AM EST ]  GitHub Actions Cron (.github/workflows/daily-post.yml) triggers
        │
        ├─► 1. Calls scripts/generate_daily_post.py
        ├─► 2. Fetches /api/candidates/daily (optional webhook rollup)
        ├─► 3. Queries Gemini 2.5 Flash + Google Search Grounding (Pydantic Schema)
        ├─► 4. Writes posts/YYYY-MM-DD-alpha-brief.md (Markdown Archive)
        ├─► 5. Prepends entry to data/archive.json (Master JSON Database)
        ├─► 6. Syncs window.TROUBLES_ARCHIVE inside index.html
        │
        ▼
[ 01:02 AM EST ]  Git Commit & Push to main ──► GitHub Pages Live Deployment