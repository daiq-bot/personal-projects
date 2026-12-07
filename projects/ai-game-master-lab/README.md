# AI Game Master Lab

## Overview

An extension of [Open Game Master (OGM)](https://github.com/Lebbitheplow/open-game-master) focused on Chinese localization, solo campaigns, and rule-engine enhancements.

## Key Features

- Solo-play campaign workflows with conditional AI companions.
- Chinese UI and narrative localization.
- Combat and party spawn-placement rule-engine modifications built on OGM's tactical engine.
- Hybrid campaign memory retrieval combining rolling summaries and chapter archives on top of persistent SQLite state.

## Architecture

```mermaid
flowchart LR
    A["Player Input<br/>Campaign + Action"] --> B["DM Runtime<br/>Context / Retrieval / LLM"]
    B --> C["Rules & State<br/>Tool Calls + SQLite"]
    C --> D["Narrative Output<br/>Streamed Turn + Memory"]
```

## My Contributions

- Added Chinese localization support and solo-campaign companion workflows.
- Modified combat encounter spawn logic and extended campaign memory retrieval on top of OGM's existing Next.js/TypeScript/SQLite foundation.

## Development Status

Prototype.

## Acknowledgments

Built on [Open Game Master](https://github.com/Lebbitheplow/open-game-master) (MIT License, Copyright © 2026 Jacob Ferrari and Kaleb Lutterman).
