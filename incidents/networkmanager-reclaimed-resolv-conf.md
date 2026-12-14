---
date: 2026-12-04
status: Resolved
tags:
  - incident
  - "#tailscale"
---

# NetworkManager silently took back DNS from Tailscale on the workstation

## What Happened
Twice, weeks apart, the workstation lost the ability to resolve any of the lab's internal DNS names. The first time it showed up as SSH to the Proxmox nodes timing out by hostname. The second time it showed up as a password-manager client failing to reach its server, with the public web version of the same service returning a browser TLS error partway through troubleshooting. Both times, the affected hosts themselves were fine, and the problem was entirely on the workstation's side.

## Investigation
- Basic reachability checks (ping, a raw TCP connection to the open port) succeeded both times, ruling out the target hosts and the network path and pointing at name resolution specifically.
- `/etc/resolv.conf` on the workstation had been rewritten by NetworkManager and pointed only at the home router, with neither of the internal resolvers present.
- Tailscale's own DNS settings looked correct: the internal resolvers were configured as the tailnet's nameservers, and Tailscale reported its DNS handling as active. It just wasn't actually in control of the resolver file.
- Tailscale's health check explained why: it had tried to apply its DNS settings through a resolver-management shim and failed, because the service that shim depends on wasn't running.
- The second time, lookups went a layer deeper and got more confusing. After pointing the workstation at the tailnet's resolvers directly, the right answer still didn't come back for one hostname, even though a direct query against either internal resolver, bypassing the OS resolver entirely, returned the correct answer immediately.

## Root Cause
Two separate problems, discovered on two separate occasions:

1. NetworkManager owns `/etc/resolv.conf` by default and will rewrite it on its own schedule (most likely a network reconnect or a lease renewal), regardless of what Tailscale wants there. Tailscale's attempt to reassert its own settings depends on a particular resolver-management service being active, and when that service isn't running, Tailscale's DNS settings are silently never actually applied to the file the rest of the system reads. The system looked, from Tailscale's own status output, like it was handling DNS correctly the entire time it wasn't.
2. Separately, a wildcard DNS record on the lab's public zone was quietly polluting one lookup type (IPv6) for an internal-only name. The internal resolvers answered the normal record type correctly, but the other type went unanswered internally and fell through to the public record instead, and the local resolver cached that negative/wrong answer and then reported the whole name as unreachable, even with a perfectly good primary answer available. A command-line query tool that only asked for the one record type kept reporting everything as fine throughout, which made the two layers harder to tell apart.

The first incident fixed the immediate symptom (restarting the resolver stack) without addressing why NetworkManager had taken over in the first place, which is almost certainly why the same failure mode reappeared later.

## Fix
- Switched the workstation to a dedicated local DNS resolver service and pointed the system's resolver file at its own local stub, rather than letting NetworkManager manage that file directly.
- Removed the wildcard DNS record from the public zone entirely, since it had no real purpose outside of parking a domain, and it was actively interfering with name resolution for internal-only hostnames that happened to share the parent zone.
- Flushed every layer of DNS cache in the path (the OS resolver, both internal resolvers) once the underlying fixes were in, since a stale cached answer would have outlasted the actual fix otherwise.

## Related Notes
- [Tailnet DNS override](../concepts/tailnet-dns-override.md)
- [DNS outage when the first node went down](dns-outage-when-the-first-node-went-down.md)
- [Proxmox host DNS root cause (tailscale accept-dns)](proxmox-dns-root-cause.md)
- [Vaultwarden](../services/vaultwarden.md)

## Tags
#incident
