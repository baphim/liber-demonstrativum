---
status: Running
host: "a dedicated VM"
tags: [service]
---

# Valheim

## Overview
| Field | Value |
|-------|-------|
| **Purpose** | A modded Valheim dedicated server, for a small group of friends and family rather than for the lab itself |
| **Host** | A dedicated VM, see [Infrastructure](../infrastructure.md) |
| **Status** | Running |

Runs in Docker Compose with BepInEx enabled for mods. I put this on its own VM rather than an LXC specifically because it's the only thing in the lab reachable directly from the internet through the router rather than over the tailnet, which is why it gets its own firewall treatment below.

## Access
Players outside the house connect with the public IP and a server password. The server is hidden from the in-game server browser, crossplay is off, and only a small allowlist of player IDs can join.

## Deployment
I used a cloud VM image rather than an interactive installer, with cloud-init for the network config and SSH key, built from [a deploy runbook](../runbooks/deploy-a-fenced-valheim-server.md). Everything the server needs lives under one directory: the compose file, an environment file holding the server name, world name and password, and the mod and world data.

## Configuration
- The server's resource rate is adjusted upward from default via a startup argument, which gets baked into the world once it's first generated; changing it back later needs an explicit reset flag rather than just removing the setting.
- Player and admin allowlists use each player's SteamID64, one per line, space separated.
- Mods are managed through a mod-manager profile on a separate machine and copied in rather than installed on the server directly; changing the mod list means exporting a new profile code for the other players too.
- Snapshots are taken before any mod change, so a bad update can be rolled back.
- Covered by the backup job on the [backup drive](backup-drive.md), same as every other guest.

## Dependencies
- [Proxmox](proxmox.md)
- Docker
- A port forward on the home router
- The [backup drive](backup-drive.md)

## Known Issues
- The game server checks for its own updates automatically; installed mods don't, so a patch can break mods without warning.
- One player hit a version-mismatch error on first connect, from a stale local mod state; resolved on their end, cause not confirmed.
- No monitoring agent on this VM. The outbound firewall rules would need an explicit exception for it to reach one.
- The public IP isn't tracked, so a change on the ISP's side isn't caught automatically.
- No restore from a backup has been tested yet, only that the backup job includes this guest.

## Related Notes
- [Infrastructure](../infrastructure.md)
- [Deploy a fenced Valheim server](../runbooks/deploy-a-fenced-valheim-server.md)
- [Proxmox firewall and tailnet traffic](../concepts/proxmox-firewall-and-tailnet-traffic.md)
- [backup-drive](backup-drive.md)

## Tags
#service
