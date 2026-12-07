# Telegram Agent Bridges

## Project Overview

A lightweight family of personal Python automation bridges (`tg_codex_bridge`, `tg_agy_bridge`, `tg_copilot_bridge`, `tg_newapi_bridge`) connecting private Telegram commands to local Windows development environments and AI coding/API assistants.

## Key Features

- **Session-aware command forwarding:** Routes authorized messages to local agent workspaces with persistent state tracking and single-instance lock protection.
- **Background Windows operation:** Launches cleanly via hidden Windows script wrappers (`start_hidden.vbs`) with structured local logging.
- **Desktop automation helpers:** Optional Windows control utilities for local workflow triggers.

## Technology Stack

`Python` · `Telegram Bot API` · `Windows Scripting (VBS)` · `Local State Management`

## Development Status

Private personal automation utilities. Bot tokens, private chat allowlists, endpoints, and source configurations are intentionally kept private.
