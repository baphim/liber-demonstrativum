# Back up and restore the workstation home directory with restic

## Purpose
Back up the workstation's home directory to the [backup drive](../services/backup-drive.md) with `restic`, check the backup, and restore from it. The drive is encrypted and lives on a Proxmox node; the workstation reaches it over SFTP and runs the backup by hand.

Two secrets live in a password manager, not on either machine: the disk's own passphrase, and the restic repository password. Without the repository password nothing restores, even with the drive unlocked. A header backup of the encrypted volume is kept alongside them, since that header is itself sensitive, anyone with an old passphrase and the header can still unlock the drive after a passphrase change.

## Steps

### Step 1: Check the drive is mounted
The Proxmox node unlocks the drive at boot with a keyfile, so this is normally already done.
```bash
findmnt /mnt/backup
ls /mnt/backup
```
Do not run `restic` until the mount shows up. An unmounted path is just an empty folder on the node's own system disk.

If it isn't mounted, start the systemd units for it by hand, or fall back to the passphrase:
```bash
systemctl start systemd-cryptsetup@backup.service
systemctl start mnt-backup.mount
# or, with the keyfile unavailable:
cryptsetup open /dev/disk/by-uuid/<uuid> backup
mount /dev/mapper/backup /mnt/backup
```
If the drive dropped while mounted (check `journalctl -k` for resets or offlined devices), the device mapping is left pointing at a device that no longer exists and the `systemctl start` line does nothing. Clear it and reopen by hand, checking the filesystem before remounting:
```bash
cryptsetup close backup || dmsetup remove --force backup
cryptsetup open --key-file <keyfile> /dev/disk/by-uuid/<uuid> backup
fsck.ext4 -f -p /dev/mapper/backup
mount /dev/mapper/backup /mnt/backup
```
A USB enclosure holding a drive like this has to stay on the plain `usb-storage` driver rather than UAS, or it can drop under load. See [the incident](../incidents/usb-enclosure-dropped-under-uas.md).

### Step 2: Back up the home directory
Run on the workstation. Write an exclude file first for caches and anything regenerable (package manager caches, game client caches, downloaded ISOs, `node_modules`, and so on):
```bash
export RESTIC_REPOSITORY=sftp:<user>@<backup-host>:/mnt/backup/restic-home
restic backup --exclude-file ~/.config/restic/excludes.txt --exclude-caches --tag home ~
```
`--exclude-caches` skips any directory carrying a `CACHEDIR.TAG` file, which covers most build-tool output directories automatically. Add `--dry-run` to preview first. If a run is interrupted, running it again picks up where it left off; restic doesn't need a clean start.

### Step 3: Check it
```bash
restic snapshots
restic check
restic check --read-data
```
`--read-data` reads every stored pack and is the only check that would catch silent data corruption, not just a broken index. Also check the drive's own SMART attributes (reallocated, pending, uncorrectable and CRC error counts, which should all read zero).

### Step 4: Restore a file or directory
Always restore into a scratch folder and compare, never straight over the originals:
```bash
restic restore latest --target ~/restore-test --include /home/<user>/Documents
diff -r ~/restore-test/home/<user>/Documents ~/Documents && echo MATCH
rm -r ~/restore-test
```
`restic` restores the full original path under the target folder, which is why the compare path repeats the home directory. For an older snapshot, use its ID from `restic snapshots` in place of `latest`.

### Step 5: Restore everything on a fresh install
```bash
restic restore latest --target ~/restore
```
Then copy out what's needed into the new home directory by hand.

### Step 6: Close the drive
Only needed before physically unplugging it:
```bash
umount /mnt/backup && cryptsetup close backup
```
If the unmount fails because it's already unmounted, close it as a separate step; it won't run after a failed first command.

## Verification
- `restic snapshots` lists the new snapshot and `restic check` reports no errors.
- A restore of one directory ends in a match against the live copy.

## Not set up yet
- Retention (`restic forget`) for the workstation's own snapshots, they currently accumulate indefinitely.
- Limiting the workstation's SSH key to only the backup repository path, or running restic's own REST server in append-only mode instead of plain SFTP.
- A test restore of a full Proxmox guest from a `vzdump` archive, rather than only file-level restic restores.

## Related Notes
- [backup-drive](../services/backup-drive.md)
- [the UAS incident](../incidents/usb-enclosure-dropped-under-uas.md)

## Tags
#runbook
