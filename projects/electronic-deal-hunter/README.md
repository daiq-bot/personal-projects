# ElectronicDealHunter

## Overview

ElectronicDealHunter is a zero-dependency Python system for monitoring U.S. electronics and hardware listings across marketplaces, surplus auctions, RSS feeds, and email alerts. It normalizes multi-channel inputs, filters defective or carrier-locked listings, and estimates total landed cost against a four-tier market valuation baseline.

## Links

- **Source Code:** https://github.com/daiq-bot/electronic-deal-hunter
- **Documentation:** https://github.com/daiq-bot/electronic-deal-hunter#readme
- **Latest Release:** https://github.com/daiq-bot/electronic-deal-hunter/releases/latest

## Key Features

- **Multi-source ingestion:** Unified webhook endpoint (`POST /api/ingest`) with Bearer token and `HMAC-SHA256` replay protection, read-only IMAP-SSL saved-search email collection, RSS/surplus feed polling, and HTTP `ETag`/`If-Modified-Since` page-change monitoring.
- **Rule-based filtering & matching:** Over 600 compiled hardware rules covering local LLM GPUs (≥24 GB VRAM), high-capacity unified-memory systems (≥32 GB), U.S. unlocked smartphones, and homelab surplus hardware, filtering empty boxes, defective units, and carrier-locked devices.
- **Deduplication & valuation:** Multi-layer listing deduplication, landed-cost estimation (shipping, fees, missing components), four-tier market valuation, and 90-day SVG price-history curves in a local Web UI.

## Architecture

```mermaid
flowchart LR
    A["Multi-Channel Sources<br/>Webhooks / IMAP / RSS / Page Monitors"] --> B["Ingestion & Filtering<br/>Auth / Deduplication / Hardware Rules"]
    B --> C["Valuation Engine<br/>Landed Cost + 4-Tier Market Baseline"]
    C --> D["Storage & Alerts<br/>SQLite + Web UI (90-Day SVG) + Notifications"]
```

## My Contributions

- Designed and implemented the entire Python 3.11+ standard-library backend, SQLite schema, 600+ compiled hardware matching rules, valuation engine, SVG charting UI, and optional browser/mobile capture clients.

## Screenshots

![ElectronicDealHunter synthetic demo report](images/dealhunter-demo.png)

## Development Status

Self-hosted Application (runs in a Python 3.12 container with `mem_limit: 160m`; 168 unit tests passing).
