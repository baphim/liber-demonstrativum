---
date: 2026-11-15
status: Open
tags:
  - incident
  - "#wazuh"
---

# Rootcheck hidden-process alert during a clock change

## What Happened
[Wazuh](../services/wazuh.md) raised a rootcheck alert on the workstation for a hidden process, a short-lived process ID that answered syscalls but had no corresponding entry in `/proc`, which is tagged as a possible rootkit indicator. The alert fired once, around the same time the system clock on that host was being corrected (see the NTP rollout that prompted the correction). No specific command has been tied to the exact process ID.

This stays open: the flagged process ID was never identified, and the alert hasn't been confirmed as a one-off.

## Investigation
1. The alert's internal timestamp, converted properly, matched the manager's own clock rather than the workstation's momentarily-wrong one, confirming the alert really did fire when it looked like it did.
2. Rootcheck's hidden-process check works by comparing processes that respond to signals against what's actually listed in `/proc`. A clock change can trigger scheduled jobs or timers to fire unexpectedly, spawning short-lived processes that exit between the two checks and look "hidden" as a side effect, or it could make the rootcheck module think its own scan interval had elapsed early. Neither theory was tested directly.
3. A full rootkit scan with a dedicated tool came back clean (zero rootkits found out of several hundred checks), though one summary line about a prerequisite check failing wasn't investigated further.
4. Several warnings from that scan were reviewed individually and explained as expected noise for this particular Linux distribution (shell-script versions of normally-binary utilities, hidden files that ship with standard system packages), except for one: a stale editor swap file in a sensitive system config directory, left over from an editing session roughly three months earlier, unrelated to the day's events once the timestamps were compared.
5. While reviewing that config directory, a passwordless-sudo grant for the primary user account was found. It predates this incident and isn't believed to be its cause, but is flagged as worth tightening regardless, since it weakens audit logging for anything run as that user.

## Root Cause
Not confirmed. The leading theory is a rootcheck false positive triggered by the clock change itself, based on the alert firing only once, a clean rootkit scan, and the timing lining up. That's circumstantial, not a finding. It would be disproven by the alert recurring with no clock change nearby, or by identifying a real long-lived process behind it.

## Fix
Nothing has been changed on the system yet. Planned:
- Confirm whether the alert recurs on its own, independent of any further clock changes.
- Review the system log around the exact alert time for anything else that started at the same moment.
- Clean up the stale leftover config file found during the review.
- Tighten or scope down the passwordless-sudo grant found along the way.
- Decide whether to tune the detection rule for this specific host going forward, or simply document clock changes as a known noisy trigger.

## Related Notes
- [Sync clocks across the lab with chrony and timesyncd](../runbooks/sync-clocks-with-chrony-and-timesyncd.md)
- [Wazuh](../services/wazuh.md)
- [Run Wazuh alert triage with a local model](../runbooks/run-wazuh-alert-triage.md)
- [Verify a rootcheck trojan alert](../runbooks/verify-a-rootcheck-trojan-alert.md)
- [Wazuh alert review: a local model flagged four alert groups](wazuh-alert-review.md)

## Tags
#incident
