# SSH key layout

## What It Is
The SSH keys I use, one per purpose, and what each one is allowed to do. I wrote this after an audit that replaced one shared key with the set below. It lets me see which key opens which door, and losing one key doesn't mean cleaning up every host it touches.

## How It Works
- Each key has one job. When a single key opened every server and GitHub besides, a leaked key file meant cleaning up everywhere at once, and server logs couldn't tell me which machine or purpose a login came from.
- Keys I use by hand have a passphrase. An SSH agent holds them after the first use for the rest of a session.
- Keys that run unattended have no passphrase, so each one is limited on the server instead: a forced command plus a restriction flag, or a deploy key scoped to one repository. Their SSH calls pass an explicit identity file and an option to disable identity fallback, so SSH never tries a different key if the intended one fails.
- SSH's client config pins each host alias to its own key with that same fallback-disabling option. A host alias only matches the name typed at the command line, not whatever address it resolves to, so a raw IP or username combination that isn't in the config falls back to SSH's defaults.
- The old setup had an SSH default identity in play, which is how one key came to open everything with no explicit configuration at all for most of those hosts. There's no default key in play now; every host needs its own config entry.

## In My Setup

| Key purpose | Passphrase | Trusted by | Limit |
| --- | --- | --- | --- |
| Admin login to the cloud VPS | yes | one account on the VPS | none |
| Admin login to the Proxmox nodes | yes | one account on each node | none |
| Admin login to the SIEM manager | yes | one account on the SIEM, RSA rather than Ed25519 because of a FIPS-mode requirement there | none, but that account has passwordless sudo, so this key is effectively root on the SIEM |
| Git over SSH to GitHub | yes | my GitHub account | none |
| Git over SSH to the self-hosted git server, by hand | yes | one account on the git server | none |
| Login to an isolated sandbox VM | yes | one account on that VM | not fully audited |
| A monitoring timer reading recent alerts | no | a restricted account on the SIEM | forced to one specific read-only command |
| A daily backup pull | no | a restricted account on the service being backed up | forced to one `rsync` operation against one directory |
| A scheduled push for one project | no | a deploy key on the git server, write access to one repository | that one repository only |

Everything else that touches keys:
- **Workstation SSH server:** key-only, root login disabled, an explicit allow-list of one local account. Phone and tablet log in with their own keys, over the tailnet or on the LAN.
- **Proxmox root access:** shared across cluster nodes through Proxmox's own replicated config store, and holds only the cluster's own inter-node keys. I don't SSH directly into containers; I enter them through the hypervisor's own container-enter tooling instead, and the old shared key is gone from every one of them.
- **Git credentials:** no credential helper and no stored plaintext credentials anywhere. Every repository uses an SSH remote instead of HTTPS with a token.
- **Git identity:** a pseudonymous handle with a GitHub-provided no-reply address by default for most repos, with per-repository overrides for the couple of repos that should carry my real name instead.
- **Agentic coding tool permissions:** the tool's own permission file denies it read and write access to the SSH and GPG directories and to anything holding credentials, as a second layer behind the normal approval prompt for shell commands.
- **The agent socket:** anything running as me can use a key that's loaded into the agent without ever reading the key file itself. A passphrase on the key doesn't change that, since the agent already unlocked it.

What I don't know:
- Two unrecognized addresses had used the old shared key to log into a Proxmox node months earlier, and neither answers now. A copy of that key existed somewhere I can't account for.
- I didn't finish reviewing the sandbox VM's key trust in this pass.
- A backup script has a local desktop-notification failure alert that I confirmed fires on a real failure, but it only reaches a screen I'm in front of, and it doesn't catch every failure mode (a silently-stopped upstream source would still report success).

## Related Notes
- [Rotate SSH keys](../runbooks/rotate-ssh-keys.md)
- [Check a VPS for SSH exposure](../runbooks/check-vps-ssh-exposure.md)
- [Set up key-only SSH to a libvirt VM](../runbooks/set-up-key-only-ssh-to-a-libvirt-vm.md)
