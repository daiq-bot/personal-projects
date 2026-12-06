# Self-hosted Lab

## Project Overview

Self-hosted Lab is a small cloud environment built on an Ubuntu instance for independently hosting my personal applications and automation services. It uses containerized deployments, private networking, automated monitoring, and encrypted off-host backups.

## Motivation

As my personal projects grew, I wanted an independent hosting environment for them rather than relying solely on third-party platforms. I started with a small cloud server and built the infrastructure needed to deploy, monitor, back up, and recover my own applications.

## Key Features

- Minimal and full Docker Compose deployment profiles tailored to constrained memory budgets
- Private connectivity and device access controls separating application access from internet exit traffic
- Automated health checks and service monitoring
- Consistent online SQLite snapshots and encrypted off-host backups with recovery verification

## Technical Architecture

### Private Service Access

The deployment uses lightweight containers, loopback-only published ports, and private network access to make efficient use of a small cloud instance.

```mermaid
flowchart LR
    A["01 Private clients<br/>SSH tunnel / WireGuard / Tailscale"] --> B["02 Access control<br/>Peer allowlists / nftables / private proxies"]
    B --> C["03 Service gateway<br/>Caddy / loopback-only published ports"]
    C --> D["04 Container services<br/>FreshRSS / ntfy; optional Forgejo / Uptime Kuma"]
```

### Encrypted Off-Host Backup & Recovery

```mermaid
flowchart LR
    A["01 Capture<br/>SQLite online snapshots + config inventory"] --> B["02 Transfer<br/>SSH pull to a separate Windows machine"]
    B --> C["03 Protect<br/>AES-256-GCM + DPAPI key storage + SHA-256"]
    C --> D["04 Verify & recover<br/>Decryption check / SQLite integrity / Compose validation"]
```

### Technical Approach

- **Resource-aware deployment:** Docker Compose defines combined container memory limits of 416 MiB for the minimal profile and 1,504 MiB for the optional full profile.
- **Private access:** WireGuard, Tailscale, and `nftables` separate private application access from internet exit traffic.
- **Encrypted backups:** SQLite online snapshots, SSH pull transfer, AES-256-GCM encryption, SHA-256 verification, and Windows DPAPI key protection.
- **Monitoring and recovery:** `systemd` timers and Windows Task Scheduler automate health checks, backups, and isolated recovery validation.

### Technology Stack

`Ubuntu` · `Docker Compose` · `Caddy` · `WireGuard` · `Tailscale` · `nftables` · `Python` · `Node.js` · `PowerShell` · `SQLite` · `AES-256-GCM` · `systemd`

## Development Status

Core infrastructure is operational; migrating personal applications into the environment is the next step. Live deployment configurations, network addresses, and credentials are intentionally kept private.
