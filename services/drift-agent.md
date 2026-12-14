---
status: Running
host: "workstation"
tags: [service]
---

# drift-agent

## Overview
| Field | Value |
|-------|-------|
| **Purpose** | A weekly scan of the home network compared against an approved baseline. Reports new hosts, changed MAC addresses, newly opened ports, and infrastructure hosts that stop answering. |
| **Host** | The workstation |
| **Status** | Running |

The scanner does the scanning and the diffing in plain code. A local model through [Ollama](ollama.md) has exactly one job: when there are three or more findings, it picks which one to look at first, by number. The code prints that finding's own text in the report, so nothing the model generates ever reaches the output.

## Access
Reports are generated locally and pushed to [ntfy](ntfy.md) on their own topic. Runs on a weekly systemd timer with `Persistent=true`, so a run missed while the workstation was off happens at the next boot instead of being skipped.

## Deployment
A small Python project in a local git repository. The run script does the scan, writes a dated report, then pushes that report to ntfy. The notification step is allowed to fail without failing the whole run, which is a known gap, since a broken push currently fails silently.

## Configuration

**How a scan works**
1. An ARP sweep, run twice so one dropped reply can't hide a host.
2. A full TCP port sweep of every other host found, done in small batches with a per-host time limit, since scanning hosts one at a time took far longer overall.
3. Any port the baseline already knows about that the sweep didn't find gets checked directly. A full sweep can miss ports it answered to a targeted check, so a port is never reported closed purely on the full sweep's word.
4. The result is compared against the baseline. Raw scan output is kept for several weeks for later comparison.

**What counts as a finding.** A short list of infrastructure hosts are the ones that should never change without it being noticed, so anything they do is an alert: a new one, a changed MAC, a newly opened port, or no answer at all. A closed port on one of those is only a note, not an alert. Every other host is "other": a new one is an alert if it has open ports, and a note if it uses a randomized MAC address, since that's how personal mobile devices normally show up and their ports are expected to change on their own.

**The workstation itself is only tracked for presence, not scanned.** A host scanning itself goes over the loopback interface and bypasses its own firewall, so a self-scan result would be misleading. I plan to scan it from a separate host instead, eventually a small dedicated device.

**Files**
| File | What it is |
|------|------------|
| Baseline file | The approved state of the network. Only specific commands are allowed to write it. |
| Last-scan file | What the most recent scan saw, which is what an accept operation approves. |
| Dated baseline backups | A copy made before any change to the baseline, pruned to the newest several |
| Lock file | Prevents two runs overlapping; cleared automatically if the process dies |
| Reports | One report per run |

Writes to the baseline and last-scan files go through a temporary file and a rename, so a failure during a write leaves the previous file intact.

**Commands.** Exactly one mode is allowed per run: a normal scan, first-time baseline creation, accepting the last scan as the new baseline, re-scanning specific hosts, or removing a host from the baseline entirely.

**Rules I settled on after reviewing the tool's own code.** Each of these closes a way the baseline could have been silently damaged:
- Anything that changes the baseline backs it up first. If the backup fails, nothing is written. If nothing changed, nothing is written and no backup is made either, so a run of no-op approvals doesn't push useful older backups out of the retained set.
- A host whose sweep didn't finish is held back rather than recorded as changed. The old baseline entry is left as it was, and it's marked unfinished in the last-scan file; that mark never reaches the baseline itself.
- Approving the last scan as the new baseline never silently drops an infrastructure host, or the workstation, just because the most recent scan didn't see it, an infrastructure host that happened to be off during a scan would otherwise look "forgotten" by the tool rather than "not answering."
- A re-scan holds a host back if the scan didn't finish or didn't list it, and also if it found no open ports where the baseline had some, since a host-down scan mode can make an off host look like a finished scan with nothing open, which would otherwise overwrite real ports with nothing.
- A re-scan double-checks ports it didn't find before dropping them from the baseline, rather than trusting a single negative result.
- With no findings at all, the report says so plainly, and separately flags when some hosts didn't finish scanning, rather than reporting a clean result that silently excludes incomplete data.
- Only one run at a time, enforced with a lock file; a normal scheduled scan waits for a manual operation to finish rather than running concurrently and corrupting state.
- Removing a host from the baseline entirely is the only way to stop alerts for a host taken out of service on purpose.

## Dependencies
- [Ollama](ollama.md), only for picking which finding to look at first
- [ntfy](ntfy.md), for the report
- `nmap`, with elevated network capabilities granted directly to the binary rather than running the whole tool as root

## Known Issues
- The workstation itself is never swept, so a new open port on it wouldn't be caught by this tool.
- A missed scheduled run is made up at the next boot, so a report can land on a different day than expected; the report is named for the day it actually ran, not the day it was supposed to.
- A few findings from early scans haven't been followed up on yet.
- The failure-is-silent behavior of the notification push is a known gap: if the push itself breaks, the run still reports as successful.

## Related Notes
- [Ollama](ollama.md)
- [ntfy](ntfy.md)
- [Proxmox](proxmox.md)

## Tags
#service
