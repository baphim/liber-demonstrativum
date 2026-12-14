# Infrastructure

Everything in the homelab runs on a two-node Proxmox cluster, hypervisor on bare metal, LXCs and VMs for each service. The exception is the workstation, which hosts a VM and a local model server, listed below the main table.

| Name | Type | OS | Role |
|---|---|---|---|
| Proxmox node 1 | Bare metal | Proxmox VE | Hypervisor, first cluster node, hosts most guests |
| Proxmox node 2 | Bare metal | Proxmox VE | Second cluster node, added October 2026 on a used desktop, boots from an Optane module |
| pihole | LXC | Ubuntu 22.04 | DNS / ad-blocking, local DNS records |
| pihole2 | LXC | Debian 13 | Second DNS / ad-blocking instance on node 2, so DNS survives losing node 1 |
| caddy | LXC | Ubuntu 22.04 | Reverse proxy, TLS termination |
| vaultwarden | LXC | Ubuntu 22.04 | Password manager |
| gitea | LXC | Debian 12 | Git hosting |
| prometheus | LXC | Debian 13 | Metrics collection |
| grafana | LXC | Debian 13 | Dashboards |
| vikunja | LXC | Debian 12 | [Vikunja](services/vikunja.md), task manager, tailnet access only |
| rss | LXC | Debian 13 | [FreshRSS](services/freshrss.md), security news reader, tailnet access only |
| ntfy | LXC | Debian | Self-hosted push notifications, tailnet access only |
| gitea-runner | LXC | Debian 13 | [Gitea Actions runner](services/gitea-actions-runner.md), CI for one of my own projects |
| spyderbox | LXC | Debian 13 | [spyderbox](services/spyderbox.md), remote Spyder desktop for coursework, tailnet access only |
| wazuh-server | VM | Amazon Linux 2023 | SIEM / security monitoring |
| immich | VM | Debian 13 | [Immich](services/immich.md), photo and video library |
| valheim | VM | Debian 13 | [Valheim](services/valheim.md), a fenced-off public game server for friends and family |
| VPS | Cloud VPS | Debian 12 | Public edge: a Caddy that forwards the one public route to the internal Caddy over the tailnet. Also the [QDevice](services/qdevice.md), the cluster's third vote. |
| kali | VM | Kali Linux | Pentesting, on-demand |
| metasploitable | VM | Metasploitable | Deliberately vulnerable pentest target, isolated segment |

Kali and Metasploitable sit on a separate virtual bridge from everything else, routed so Metasploitable is reachable only from Kali, never from the rest of the LAN.

The two nodes form one cluster with a third vote from a QDevice on the VPS, so either node can be down without freezing the other. See [Quorum](concepts/quorum.md). Guests do not move between the nodes by themselves, since there is no shared storage.

A [backup drive](services/backup-drive.md) is plugged into Proxmox node 1: an encrypted 4TB drive holding restic backups of the workstation and of Immich's photo library, plus the nightly Proxmox backup archives for both nodes.

Most services are reachable only over a Tailscale tailnet. The two Proxmox nodes are on it too, but only to reach the QDevice. They are tagged, shielded, and allowed to reach that one port on the VPS and nothing else, see [Tailscale tags and grants](concepts/tailscale-tags-and-grants.md). They come off the tailnet again when a Raspberry Pi takes over as the QDevice.

See the [index](index.md) for every page, and the individual service pages for what runs on each host and how they're configured.

## Workstation
My daily workstation runs an Arch-based distro and hosts a Kali Purple VM through KVM/libvirt.

| Name | Type | OS | Role |
|---|---|---|---|
| Kali Purple VM | KVM VM | Kali Linux Purple | Defensive-tools sandbox for [Suricata](services/suricata.md) and [Zeek](services/zeek.md), internet access only |

### Kali Purple VM
A second Kali, separate from the one on Proxmox. The Proxmox Kali already covers the attacker role, so this one is a local sandbox for the defensive tools. 4 vCPU, 8GB RAM, 80GB disk, UEFI, on libvirt's default NAT network with a DHCP reservation. It is deliberately not enrolled in Wazuh and not on the tailnet. [vm-lockdown](services/vm-lockdown.md) keeps it off the LAN and tailnet while leaving internet access, after I found that NAT alone did not (see [the incident](incidents/kali-purple-vm-lan-tailnet-exposure.md)). SSH is off by default and started on demand for `scp`, key login only. Related: [Set up key-only SSH to a libvirt VM](runbooks/set-up-key-only-ssh-to-a-libvirt-vm.md), [Take a baseline of a fresh VM](runbooks/take-a-vm-baseline.md).

### Local models
The workstation also runs [Ollama](services/ollama.md) on an RTX 3060 with 12 GB of VRAM, bound to localhost. It is used to explain [Wazuh](services/wazuh.md) alerts without sending logs off the machine. See [Local models](services/local-models.md) for what fits and how each model performed, and [Run Wazuh alert triage with a local model](runbooks/run-wazuh-alert-triage.md).

### drift-agent
Also on the workstation: [drift-agent](services/drift-agent.md), a weekly network scan compared against an approved baseline, using the same local model to triage findings.
