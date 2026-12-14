---
date: 2026-12-01
status: Resolved
tags:
  - incident
  - "#nextcloud"
---

# A database was listening on the whole LAN despite its config saying otherwise

## What Happened
Nothing broke. This turned up during a routine network sweep: a container running Nextcloud (since decommissioned and replaced with [Immich](../services/immich.md)) had its database port open and reachable from any device on the LAN, not just from localhost as intended.

## Investigation
- Checked what was actually listening: the database process was bound to every address on the port, owned jointly by the database daemon and by `systemd` itself.
- The database's own config file had `bind-address` correctly set to localhost only, and a second, conflicting setting elsewhere in the config was already commented out. So the config said localhost, and the live socket said everywhere.
- The application connected to its database over a local Unix socket, not over TCP at all, which is why restricting the TCP port was safe to do without touching the application's own configuration.
- The presence of `systemd` itself as a co-owner of the socket was the real clue: the distro's packaged database used systemd socket activation, where systemd opens the listening sockets up front and hands them to the database process afterward. The packaged socket unit's own listen directive bound to the port on every address, with no qualification, and the database's `bind-address` setting is only consulted when the database process opens its own socket directly, never when systemd already owns it.

## Root Cause
With socket activation in play, an application-level `bind-address` setting is not proof of anything; whichever layer actually opens the listening socket is the one whose binding address matters, and that can be a completely different layer (the OS's service manager) than the one with the setting that looks authoritative.

## Fix
Added an override that cleared the packaged unit's listen directives and replaced them with a loopback-only TCP binding, keeping the existing Unix-socket entries the application needed. Applying it required stopping the database service fully before restarting the socket unit and the service back up in the correct order; restarting both together failed, because the already-running service had the socket unit's job blocked.

Confirmed afterward that the application still worked, and that a port scan from another host on the LAN now reported the database port as unreachable rather than open.

One finding from the original scan: the scanned port came back as firewalled rather than fully closed after the fix, which wasn't fully explained but didn't change the practical result. Other sibling issues turned up in the same scan (a password manager answering directly on a port it shouldn't need to, and an RPC port open on cluster hosts) and were tracked separately rather than fixed in the same pass.

## Related Notes
- [Immich](../services/immich.md)

## Tags
#incident
