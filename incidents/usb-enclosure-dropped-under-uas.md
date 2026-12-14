---
date: 2026-12-13
status: Resolved
tags:
  - incident
  - "#backup-drive"
---

# USB enclosure dropped under UAS during a reboot test

## What Happened
After setting up the [backup drive](../services/backup-drive.md) to unlock itself at boot with a keyfile, the first reboot test of the host looked fine at first: the volume unlocked and mounted within a few seconds. About a minute later, the drive dropped off the bus entirely. The kernel log showed abort-handler timeouts starting roughly 40 seconds after the drive attached, followed by a USB reset, a failure to restore the device configuration, and then a full disconnect. Filesystem errors followed, the backup storage was marked inactive, and the device reappeared under a new device name.

## Investigation
- The drive had attached under the `uas` (USB Attached SCSI) driver, which is the faster of the two protocols a USB 3 enclosure like this can use.
- The abort-handler timeouts and reset, immediately followed by disconnect, pointed at a driver-level problem rather than a cabling or power issue, since the drive had been working under load moments earlier.
- Switched the enclosure's USB quirks setting to force the plain `usb-storage` driver instead of `uas` and applied it live; the symptom disappeared under load, but the very next reboot failed the same way, 40 seconds after attach, with `uas` active again.
- The quirks setting lives in a kernel module parameter. A `modprobe.d` config file alone wasn't enough, because the driver had already been loaded from the initramfs by the time that config file would normally apply, and the initramfs carries its own frozen copy of the module configuration. Rebuilding the initramfs so it embedded the new setting is what made it stick across a reboot.

## Root Cause
The specific combination of this USB enclosure's bridge chip and the `uas` driver is unstable under sustained load: it reliably drops the device about 40 seconds after it attaches. The fix (forcing the `usb-storage` driver instead) has to be baked into the initramfs, not just a runtime module parameter or a `modprobe.d` drop-in, because `uas` is one of the modules loaded before the real root filesystem (and any later configuration) is in play.

## Fix
- Forced the enclosure onto `usb-storage` via a kernel module quirks parameter.
- Rebuilt the initramfs so the setting takes effect before boot, rather than only when applied by hand afterward.
- Verified across three full reboots: the drive unlocked and mounted on its own each time, a filesystem check came back clean, and a full read-verify of the backup repository found no errors.
- Two short read failures on the raw device were logged during one test, with no reset and no disconnect, and SMART attributes stayed clean throughout. The suspected cause is a metadata scan from the host's volume manager colliding with the drive spinning up, but this wasn't confirmed.

## Related Notes
- [backup-drive](../services/backup-drive.md)
- [Back up and restore the workstation home directory with restic](../runbooks/back-up-workstation-home-with-restic.md)

## Tags
#incident
