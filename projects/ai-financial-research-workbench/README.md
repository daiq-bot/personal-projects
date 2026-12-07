# AI-Assisted Financial Research Workbench

## Overview

Two local Python research prototypes exploring evidence-bound financial analysis across U.S. equities and China A-share equities. Both modules pair official regulatory filing processing and deterministic financial calculations with structured multi-agent review workflows so every candidate claim remains traceable to primary disclosures.

*Research prototype only; does not provide investment advice or automated trading.*

## Modules

### U.S. Equity Research (Deep Value Research Lab)

- Processes SEC filings and links calculated figures and qualitative claims to source disclosure snapshots and evidence IDs.
- Performs deterministic net current asset value (NCAV / net-net) screening, stress scenarios with explicit assumptions, and special-situation analysis.
- Runs a three-layer AI review pipeline (Financial Specialist and Source Specialist → Review Manager → Chief Reviewer) that abstains when primary disclosure support is insufficient.

### China A-Share Research (A-Share Evidence Desk)

- Retrieves and attaches official exchange / Cninfo PDF filings with strict point-in-time (`as-of`) cutoffs to prevent look-ahead bias.
- Extracts consolidated balance-sheet and cash-flow figures using PyMuPDF with explicit unit normalization, cross-disclosure consistency checks, and three-tier asset recovery assumptions.
- Coordinates a seven-role hierarchical review workflow and exports standalone HTML and JSON research drafts for human verification.

## Architecture

```mermaid
flowchart LR
    A["Primary Filings<br/>SEC / Cninfo PDFs + as-of cutoff"] --> B["Deterministic Engine<br/>Unit normalization + accounting checks"]
    B --> C["Multi-Agent Review<br/>Specialists -> Manager -> Chief Reviewer"]
    C --> D["Traceable Output<br/>Source-linked HTML/JSON draft"]
```

## My Contributions

- Built the deterministic accounting verification engines, source-ID traceability schema, and `as-of` historical cutoff checks across both prototypes.
- Designed and tested the multi-agent review pipelines, reproducible evaluation harnesses, and HTML/JSON report generators.

## Development Status

Prototype (two separate local Windows/CLI applications).
