---
status: Running
host: "a dedicated VM"
tags: [service]
---

# Immich

## Overview
| Field | Value |
|-------|-------|
| **Purpose** | Self-hosted photo and video library, replacing Nextcloud for photos |
| **Host** | A dedicated VM, see [Infrastructure](../infrastructure.md) |
| **Status** | Running |

Runs as Docker Compose: the Immich server, a machine-learning container for search and face detection, Postgres, and Valkey. It holds photos imported from a phone and from the workstation.

## Access
Reachable over the tailnet only, proxied by [Caddy](caddy.md) to the VM on its own port. The backend only accepts HTTPS; a phone app pointed at it over plain HTTP fails uploads partway through with a stream error, so the server URL has to be the HTTPS one.

## Deployment
I went with a VM rather than an LXC, since Immich's own docs steer that way and ask for more memory than I wanted to dedicate to a container. Docker comes from the distro's own repo, with the compose file and `.env` from the latest Immich release. The photo library lives on a second disk, separate from the system disk, and is excluded from the regular VM backup job since it gets its own backup (below).

## Configuration
- Immich writes its own database dump nightly, into the same library folder as the photos, so one backup of that folder covers both.
- Backup: restic to the [backup drive](backup-drive.md), nightly, excluding thumbnails and re-encoded video since Immich can regenerate those. See [backup-drive](backup-drive.md) for the retention policy.
- I scoped the API key used for CLI uploads too narrowly the first time and left out the user-read permission, which fails the login with an error that doesn't name which scope is missing.
- After adding a local DNS record for a new service, the DNS resolver's cache needs clearing. A negative answer cached for the IPv6 record alone was enough to make the name fail to resolve in a browser while command-line lookups succeeded, because the resolver treats a cached NXDOMAIN on one record type as covering the whole name.

## Dependencies
- [Proxmox](proxmox.md)
- [Caddy](caddy.md)
- [Pi-hole](pi-hole.md)
- [Tailscale](tailscale.md)
- The [backup drive](backup-drive.md)

## Known Issues
- The backend port is open to the whole LAN. It should only accept connections from Caddy.
- No monitoring agent installed on this guest yet.
- There is no offsite copy of the backup; the drive is plugged into the same host that runs this VM, so it covers a disk failure and not a lost machine.
- The desktop environment got installed by accident during setup and is still on the disk, unused. The VM boots to a text console instead.

## Related Notes
- [Infrastructure](../infrastructure.md)
- [backup-drive](backup-drive.md)
- [Caddy](caddy.md)
- [Pi-hole](pi-hole.md)

## Tags
#service
