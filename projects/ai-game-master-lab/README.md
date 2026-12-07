# AI Game Master Lab

## Project Overview

AI Game Master Lab is a personal experiment customizing the open-source Open Game Master (OGM) platform for solo tabletop role-playing adventures, focusing on flexible storytelling, rule-based play, and continuity across sessions.

*Attribution: Built as a personal extension on top of the open-source [Open Game Master (OGM)](https://github.com/Lebbitheplow/open-game-master) platform (MIT License, Copyright © 2026 Jacob Ferrari and Kaleb Lutterman). Original upstream engine authorship belongs to the Open Game Master authors.*

## Motivation

Tabletop games have been a long-standing interest of mine. As I learned more about AI through my work in construction engineering and management, I began exploring how it might shape interactive entertainment. I am particularly interested in AI game masters that can respond to players’ choices, sustain evolving worlds, and make tabletop adventures easier to explore.

## Key Features

- Solo campaigns with conditional AI companions
- Chinese UI and narrative localization support
- Rule-engine and combat spawn-placement extensions on top of OGM's core engine
- Persistent character, inventory, and campaign state
- Rule-based actions and narrative generation via LLM tool calling
- Campaign memory and hybrid context retrieval across sessions

## Technical Architecture

The game master combines narrative generation with rule-based tools and persistent game state, allowing the story to evolve across sessions.

```mermaid
flowchart LR
    A["01 Player input<br/>Campaign + action"] --> B["02 DM runtime<br/>Context / retrieval / LLM"]
    B --> C["03 Rules + state<br/>Tool calls + SQLite"]
    C --> D["04 Narrative<br/>Streamed turn + memory"]
```

### Technical Approach

- **Game engine:** Build on OGM’s rules engine, world simulation, and SQLite game state.
- **Campaign memory:** Use rolling summaries, chapter archives, and hybrid retrieval.
- **Solo play:** Explore companion agents and rule adjudication in solo-world mode.
- **Narrative interaction:** Refine tool selection and narration to support player-driven stories.

### Technology Stack

`Next.js` · `React` · `TypeScript` · `SQLite` · `LLM tool calling` · `Hybrid retrieval`

## Development Status

Personal extension of Open Game Master, focused on solo play and storytelling. Source code is currently maintained privately.
