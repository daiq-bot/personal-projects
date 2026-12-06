# ElectronicDealHunter

## Project Overview

ElectronicDealHunter is a personal multi-channel electronics and hardware deal monitoring system for the U.S. market. It runs on Python 3.11+ using only the Python standard library (zero third-party PyPI runtime dependencies) inside a lightweight container (`mem_limit: 160m`) on a private network.

## Motivation

Tracking specialized hardware deals across multiple marketplaces, surplus auctions, RSS feeds, and email alerts manually is repetitive and prone to missing time-sensitive listings or falling for misleading listings (such as defective GPUs, carrier-locked phones, or auction starting bids). I built a lightweight, self-hosted aggregator with explicit filtering and valuation rules to automate deal discovery without relying on paid subscriptions or single-platform API keys.

## Key Features

- **Multi-category hardware monitoring (600+ compiled rules + Web UI dynamic expansion):**
  - Local LLM inference GPUs (≥24 GB VRAM) with filters for defective cards, missing coolers, and empty-box listings.
  - High-capacity unified-memory AI devices (≥32 GB unified memory), explicitly separating unified-memory platforms from standard DDR4/DDR5 systems.
  - Unlocked smartphones (separating U.S. unlocked models from international variants and filtering carrier-locked or financed devices).
  - Budget homelab and enterprise surplus hardware, estimating total landed cost (including shipping, auction fees, and missing components such as PSU/RAM/SSD) and preventing auction current bids from polluting buy-it-now baselines.
- **Multi-channel ingestion pipeline:**
  - Unified webhook endpoint (`POST /api/ingest`) with Bearer token and `HMAC-SHA256` timestamp replay protection, sensitive-message blocking, and multi-layer deduplication.
  - Read-only IMAP-SSL email collector with strict sender allowlists for saved search alerts.
  - Optional Android notification/share forwarding client and Manifest V3 browser extension for sending listing text or screenshots.
  - Visual extraction collector for multi-item listing screenshots.
  - Integration with self-hosted FreshRSS, public surplus RSS feeds, and lightweight HTTP `ETag`/`If-Modified-Since` (304) page-change and Schema.org JSON-LD monitoring.
- **Market valuation & Web UI:**
  - Four-tier market valuation engine with 90-day SVG price-history curves, explicitly labeling listings as unvalued when no reliable reference data exists.

## Technical Architecture

```mermaid
flowchart LR
    A["Multi-Channel Sources<br/>Webhooks / IMAP / FreshRSS / Page Monitors / Visual"] --> B["Ingestion & Filtering<br/>Auth / Deduplication / Trap & Lock Filters"]
    B --> C["Rule Engine & Valuation<br/>Compiled Hardware Rules / 4-Tier Market Baseline"]
    C --> D["Storage & Delivery<br/>SQLite / Private Web UI (90-Day SVG Curves) / Alerts"]
```

### Technology Stack

`Python 3.11+ (stdlib only)` · `SQLite` · `Docker` · `IMAP-SSL` · `RSS / JSON-LD` · `Chrome/Edge Manifest V3`

## Development Status

Active personal tool running in a private self-hosted environment. Source code, private endpoints, and personal alert configurations are kept private.
