# GTO PokerTrainer

## Overview

GTO PokerTrainer is a strategy training and hand-review application for No-Limit Hold'em. It combines preflop strategy references with postflop solver integration to replay completed hands and measure decision quality using expected value (EV) loss.

## Live Demo

- **GTO AI Coach Alpha:** [https://gto-ai-coach-alpha.streamlit.app/](https://gto-ai-coach-alpha.streamlit.app/) *(May require a wake-up after inactivity.)*

## Key Features

- Bilingual (English / Simplified Chinese) decision training, strategy training, and range study workflows.
- Street-by-street hand replay reconstructing exact betting sequences and compatible hand ranges.
- Postflop action EV comparison and conditional EV-loss feedback at decision nodes.
- Asynchronous solver job management with runtime limits and solution quality checks.

## Architecture

```mermaid
flowchart LR
    A["Completed Hand<br/>Exact action replay"] --> B["Strategy & Solver Layer<br/>Preflop policy + Rust postflop solver"]
    B --> C["Quality Gate<br/>Comparable action EVs"]
    C --> D["Review UI<br/>EV loss + evidence tier"]
```

## Screenshots

![Local GTO PokerTrainer hand-review interface with synthetic sample data](images/poker-review-fixture.png)

## My Contributions

- Developed the web training interface (`GTO AI Coach Alpha`), hand-state reconstruction logic, EV-loss calculation pipeline, asynchronous job runner, and solver quality gates.
- Integrated third-party preflop policy tables and the open-source Rust postflop solver [`postflop`](https://github.com/ucsandman/postflop).

## Development Status

Public Alpha (web trainer) / In Development (local postflop solver workbench).

## Acknowledgments

Postflop solver integration uses [postflop](https://github.com/ucsandman/postflop) (MIT License, Copyright © 2026 Wes Sander).
