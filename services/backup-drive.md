---
status: Running
host: "Proxmox node 1"
tags: [service]
---

# Backup drive

## Overview
| Field | Value |
|-------|-------|
| **Purpose** | A 4TB drive in a single-bay USB enclosure, plugged permanently into the first Proxmox node, holding every backup that matters: the workstation's home directory, the Proxmox guests, and Immich's photo library |
| **Host** | Proxmox node 1, see [Infrastructure](../infrastructure.md) |
| **Status** | Running |

Encrypted LUKS2, ext4 inside. Restic writes two independent repositories to it (the workstation's home directory, and Immich's photo library), and it also backs the node's own Proxmox backup storage.

## Access
Local to the node, no network exposure. A second node reaches one folder on it over NFS, restricted to that node's address only.

## Deployment
- I set the volume to unlock at boot with a root-only keyfile added as a second LUKS key, so the passphrase stays as a manual fallback and the drive doesn't need anyone present at boot. I accepted the obvious tradeoff: whoever has the whole host also gets a drive that unlocks itself, which is fine here since the Proxmox data it protects lives on the same box anyway.
- I keep a header backup of the LUKS volume, since someone with an old passphrase and the header could still unlock the drive after a passphrase change. I store it as an attachment in Vaultwarden rather than anywhere on the network.
- Registered as a Proxmox storage with the "must be a mountpoint" option set, so Proxmox refuses to write a backup there if the drive isn't actually mounted rather than silently filling the system disk instead.

## Configuration
- **Workstation backup**: restic over SFTP to its own repository on the drive, run by hand, with an exclude list for caches and regenerable package/game data. Checked with `restic check --read-data` and a test restore after every meaningful change.
- **Immich backup**: a nightly restic timer, excluding thumbnails and re-encoded video, keeping 7 daily, 4 weekly and 6 monthly snapshots. Uses a dedicated SSH key on the Immich VM, restricted on the Proxmox side to SFTP only with no shell access.
- **Proxmox backup jobs**: a nightly `vzdump` job covering every guest on this node, with its own retention, plus a separate nightly job over NFS for the second node's guests, offset an hour later so the two don't write to the drive at the same time.
- **Stale-backup alert**: a daily check sends a push notification through [ntfy](ntfy.md) if the drive isn't mounted, or if the newest Proxmox archive or the newest restic snapshot is older than the expected interval.
- The enclosure has to stay on the plain USB mass-storage driver rather than UAS. See [the incident](../incidents/usb-enclosure-dropped-under-uas.md).

## Dependencies
- [Proxmox](proxmox.md)
- [Immich](immich.md), as a backup source
- [ntfy](ntfy.md), for the stale-backup alert

## Known Issues
- Single copy, single location. The drive sits in the same room as everything it backs up, so it covers a disk failure, not a fire, theft, or a lost machine. An offsite copy of the smaller, more important data is a later project.
- The workstation's SSH key used for its backup isn't yet limited to only the backup path, so a compromised workstation could reach more of the drive than it needs to.
- Two older backup jobs still write to a different, non-removable storage on the same pool as the guests they're backing up. Those aren't real backups and still need repointing or retiring.
- No test yet of a full guest restore from one of the Proxmox backup archives, only file-level restic restores.

## Related Notes
- [Infrastructure](../infrastructure.md)
- [Immich](immich.md)
- [the UAS incident](../incidents/usb-enclosure-dropped-under-uas.md)
- [ntfy](ntfy.md)

## Tags
#service
