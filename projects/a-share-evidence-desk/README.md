# A-Share Evidence Desk

## Project Overview

A-Share Evidence Desk (`v0.5.0a`) is a local Python research workbench for examining Chinese A-share listed companies using original official exchange disclosures, deterministic accounting verification, and a structured multi-agent review workflow.

*Note: This is a personal research prototype and does not provide investment advice, audited valuations, or automated trading.*

## Key Features

- **Official disclosure ingestion:** Automated retrieval and attachment of official Cninfo / exchange PDF filings with strict `as-of` historical point-in-time cutoffs to prevent look-ahead bias.
- **Deterministic accounting checks:** Consolidated balance-sheet and cash-flow extraction (explicit unit normalization such as RMB thousands), cross-disclosure consistency checks, and three-tier asset recovery assumptions.
- **Structured AI review:** Seven-role hierarchical review workflow (Workers → Managers → Chief Reviewer) that links candidate findings to original disclosure evidence IDs and flags missing source verification (`SOURCE_BLOCKED`).
- **Offline & CLI/Workbench exports:** Generates standalone HTML and JSON research drafts for human verification.

## Technical Architecture

```mermaid
flowchart LR
    A["Official Filings<br/>Cninfo PDFs + as-of cutoff"] --> B["Extraction & Reconciliation<br/>PyMuPDF + consolidated checks"]
    B --> C["Deterministic Engine<br/>Asset quality + cash-flow checks"]
    C --> D["Hierarchical AI Review<br/>7-role audit -> HTML/JSON draft"]
```

## Technology Stack

`Python` · `PyMuPDF` · `Deterministic Financial Reconciliation` · `Multi-Agent Review` · `HTML / JSON Reporting`

## Development Status

Local Windows workbench and CLI prototype (`v0.5.0a`). Source code, local filing caches, and private research records remain private.
