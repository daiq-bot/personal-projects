# Antigravity Account Switcher

## Project Overview

Antigravity Account Switcher (`v1.3.0`) is a lightweight, portable Windows desktop utility written in C# (Windows Forms) for managing and switching local Antigravity account profiles safely without manually editing configuration files.

## Key Features

- **Portable single-file Windows executable:** Built via PowerShell (`build.ps1`) with zero external runtime dependencies beyond the standard Windows .NET desktop environment.
- **OS-backed credential protection:** Integrates with Windows Credential Manager / DPAPI rather than storing plaintext secrets.
- **Built-in self-test mode:** Includes a `--self-test` CLI verification path to validate profile operations safely before switching.

## Technology Stack

`C#` · `Windows Forms` · `Windows Credential Manager / DPAPI` · `PowerShell`

## Development Status

Active local Windows desktop utility (`v1.3.0`). Source code and local profile storage remain private.
