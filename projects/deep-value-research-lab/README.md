# Deep Value Research Lab

## Project Overview

Deep Value Research Lab is a desktop research tool prototype that brings together company disclosures, conservative valuation, and structured AI review. It uses deterministic financial calculations and source-linked evidence to help examine businesses and identify potential value traps.

*Note: This is a personal research tool prototype and does not provide investment advice or automated trading.*

## Motivation

My interest in investing began during a trip to Omaha, Nebraska, for an academic conference. Visiting Warren Buffett’s hometown inspired me to explore his investment philosophy. I came to appreciate treating stocks as ownership in businesses, investing with patience, and seeking a margin of safety. I built this project to explore and share those principles.

## Key Features

- Financial analysis linked to original company disclosures
- Net-net (NCAV) screening and stress scenarios with explicit assumptions
- Tender-offer and special-situation analysis
- Hierarchical AI review paired with human decision-making and audit trails

## Technical Architecture

A deterministic calculation engine prepares financial facts for a layered AI review, keeping quantitative calculations and qualitative judgment separate.

```mermaid
flowchart LR
    A["01 Disclosures<br/>Source snapshots + IDs"] --> B["02 Fact engine<br/>Deterministic calculations"]
    B --> C["03 Review agents<br/>Specialists → manager → chief"]
    C --> D["04 Evidence report<br/>Human review + audit trail"]
```

### Three-Layer AI Review Workflow

The review workflow divides responsibilities across three layers and four AI roles, followed by final human judgment:

```mermaid
flowchart TB
    Input["Shared Input: Source-bound factpack<br/>Original disclosure references · calculated facts · candidate claims"]
    Input --> S1["Level 1 · Financial Specialist<br/>Numbers, units, reporting periods, accounting scope"]
    Input --> S2["Level 1 · Source Specialist<br/>Citations, disclosure dates, support for qualitative claims"]
    S1 --> M["Level 2 · Review Manager<br/>Synthesizes specialist findings and selects from combined candidates"]
    S2 --> M
    M --> C["Level 3 · Chief Reviewer (CEO)<br/>Selects only manager-approved claims, cites evidence, abstains when support is insufficient"]
    C --> Out["Evidence-linked Research Output<br/>Human review and final decision"]
```

### Technical Approach

- **Source-linked evidence:** Bind claims and calculations to disclosure snapshots and evidence IDs.
- **Financial analysis:** Recalculate net current asset value and stress scenarios using explicit assumptions.
- **Layered review:** Specialists examine financial facts and sources; a manager consolidates findings; a chief reviewer selects supported claims.
- **Reproducible evaluation:** Compare single and hierarchical reviewers using fixed inputs and resumable case runs.

### Technology Stack

`Python` · `Streamlit` · `SEC filings` · `Multi-agent review` · `Reproducible analysis`

## Development Status

Research prototype; expanding coverage of real company filings. Source code is currently maintained privately.
