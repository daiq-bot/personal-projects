# GTO PokerTrainer

## Project Overview

GTO PokerTrainer is a personal software project designed to provide a more approachable way to learn poker strategy through hands-on practice and structured hand review. The local solver prototype reconstructs betting sequences from completed hands and compares actions using expected value (EV).

## Motivation

I started playing poker with friends and gradually became interested in the strategy behind the game. As I explored existing poker training software, I found that the many features of commercial tools made it difficult to know where to begin. I wanted a simpler way to practice, review decisions, and build an understanding of strategy.

## Key Features

- Street-by-street hand review
- Preflop strategy feedback
- Postflop action EV and conditional EV loss
- Asynchronous hand analysis with runtime limits and solver quality checks

## Technical Architecture

The local prototype reconstructs betting sequences, combines a preflop strategy with a native postflop solver, and checks solution quality before displaying feedback.

```mermaid
flowchart LR
    A["01 Completed hand<br/>Exact action replay"] --> B["02 Range + tree<br/>Preflop policy / native solver"]
    B --> C["03 Quality gate<br/>Comparable action EVs"]
    C --> D["04 Review UI<br/>EV loss + evidence tier"]
```

### Technical Approach

- **State reconstruction:** Replay the betting sequence with exact action sizes and compatible hand ranges.
- **Hybrid strategy reference:** Combine a 100bb heads-up preflop policy with a native Rust postflop solver.
- **Decision feedback:** Calculate EV loss from comparable action values at the same decision node.
- **Runtime management:** Use asynchronous jobs, time limits, and solver quality checks.

### Technology Stack

`Python` · `FastAPI` · `Rust solver integration` · `React / TypeScript` · `Game theory`

## Screenshots

![Local PokerTrainer interface with sample hand data](images/poker-review-fixture.png)

*Local prototype interface shown with synthetic sample hand review data.*

## Live Demo

- **GTO AI Coach Alpha (Public Live Demo):** [https://gto-ai-coach-alpha.streamlit.app/](https://gto-ai-coach-alpha.streamlit.app/) *(Hosted on Streamlit Community Cloud free tier; if inactive, the first visit may display a wake-up button and take ~20–30 seconds to resume.)*

## Development Status

Online training alpha is available; local postflop solver integration is under active development. Source code is currently maintained privately.
