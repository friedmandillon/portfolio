# Dillon Friedman — Project Portfolio

I'm a consultant and builder focused on operational technology transformation for SMBs and PE portfolio companies. These projects are built with [Claude Code](https://claude.ai/claude-code) (Anthropic's AI coding agent) as my primary development partner.

---

## LMM Target Finder

**Automated M&A deal sourcing pipeline for lower middle market companies.**

Finds, researches, scores, and generates contact information for acquisition targets under $100M revenue. Replaces weeks of manual research with a 4-stage automated pipeline. Industry-agnostic — configure it for any fragmented services market.

**How it works:**
1. **Discovery** — Claude AI generates Google Maps search terms, Apify crawls Maps for business listings, then Claude qualifies each result (filters out businesses that consume a service vs. provide it)
2. **Scrape & Enrich** — Detects tech stack from homepage, enriches via Apollo.io (revenue, employees, ownership, funding), crawls up to 5 website pages, Claude extracts structured company data with bad-domain detection
3. **Scorecard** — Scores each company against a 9-criterion investment scorecard using Claude AI with hard rules to prevent score inflation when data is missing
4. **Contact Finder** — Apollo people search for owner/executive contacts on high-scoring companies only, assigns outreach tiers (letter / phone / email)

**Tech:** Python, SQLite, Claude API (Sonnet), Apollo.io, Apify (Google Maps + website crawler)

**Output:** CSV with scored, ranked companies — owner name, title, email, phone, LinkedIn, investment score, reasoning, and outreach recommendation.

[View on GitHub](https://github.com/friedmandillon/target-sourcing) (public)

---

## Kalshi Trading System

**Algorithmic trading system for Kalshi prediction market contracts.**

A suite of bots that trade hourly Bitcoin contracts (KXBTCD) on Kalshi, the first CFTC-regulated prediction market exchange. The system runs multiple strategies simultaneously with real-time orderbook analysis, volatility detection, and automated position management.

**Components:**

| Component | What It Does |
|-----------|-------------|
| **Live Agent** | Production trading bot running three strategies: bracket scalping during calm volatility, hold-to-settle plays in the final 15 minutes, and paired-range volatility fades during spikes. Trades real money. |
| **Orderbook Monitor** | Async WebSocket listener capturing all orderbook deltas (~350/second) across 300+ tickers to SQLite. Pure data collection for momentum and depth analysis. |
| **Shadow Agent** | Simulates alternative position sizing (Kelly criterion) against live market data without placing orders. Validates edge assumptions before promoting to live. |
| **v2 Rebuild** | Ground-up rewrite of the core strategy focused on execution correctness: cash-flow P&L from confirmed fills, orderbook-informed entries, and historical pattern matching. |

**Tech:** Python, asyncio + WebSockets, SQLite (38GB+ orderbook history), scikit-learn (swing prediction models), Coinbase WebSocket (BTC price feed), Kalshi REST + WebSocket APIs

**Architecture decisions:**
- Single-process agent dispatching between strategies based on market regime (calm/volatile/end-of-hour)
- Shared orderbook database as read-only data layer for all bots
- Shadow-before-live discipline — every strategy change runs in simulation first
- Version-stamped logging for every trade, enabling segmentation by code version

*Private repositories — available on request.*

---

## About the Stack

All projects are built using **Claude Code** as a development partner. Claude handles code generation, debugging, architecture decisions, and iterative refinement. I handle product direction, domain expertise, and quality judgment.

**Common patterns across projects:**
- Python for everything — single-file bots where complexity doesn't warrant splitting
- SQLite for local data (no external DB dependencies)
- Claude API for intelligent decision-making (scoring, qualification, extraction)
- Retry logic with exponential backoff on all external API calls
- JSONL logging for machine-readable audit trails
