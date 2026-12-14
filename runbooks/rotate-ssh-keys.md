# Rotate SSH keys

## Purpose
Replace an SSH key without locking myself out, and prove the old one is dead everywhere. `<name>` is the new key, `<old>` is the key being retired. The layout this follows is in [SSH key layout](../concepts/ssh-key-layout.md).

## Steps

### Step 1: Find what uses the key
Search for the key name and for the host aliases and IPs it might be used with. A script that runs `ssh <alias>` uses the key without naming it anywhere searchable, and a key with SSH's default identity filename works with no config at all, so a name search alone can miss it. Check scheduled jobs and timers too.
```bash
grep -rIlE '<old>([^_]|$)' <script-and-config-dirs> 2>/dev/null | grep -v -e '/\.venv/' -e node_modules
grep -rIlE '<host alias>|<host IP>' <script-and-config-dirs> 2>/dev/null | grep -v -e '/\.venv/' -e node_modules
systemctl --user list-timers --all
systemctl --user cat <unit>.service
```

### Step 2: Generate the new key
A passphrase for anything used by hand. An empty one only for an unattended key that's limited on the server (Step 8). Use RSA instead of the default key type for a host that requires it (for example, a FIPS-mode SIEM appliance).
```bash
ssh-keygen -t ed25519 -a 100 -C "<purpose>" -f ~/.ssh/<name>
```

### Step 3: Install it while the old key still works
The force flag matters here. Without it, the key-copy tool tries the new key, notices the old one from the config still works, and decides the new key must already be installed.
```bash
ssh-copy-id -f -i ~/.ssh/<name>.pub <alias>
```

### Step 4: Test the new key alone
Skip the local SSH config so the old key can't be used by accident. Keep a second session open in case this fails.
```bash
ssh -F /dev/null -p <port> -l <user> -i ~/.ssh/<name> -o IdentitiesOnly=yes <ip> 'echo new key ok'
```

### Step 5: Point the config at the new key
Replace the `IdentityFile` line instead of adding one, since SSH tries every `IdentityFile` it finds for a matching host block. A `Host` block only matches the name typed at the command line, not the address behind it.
```
Host <alias>
    HostName <ip>
    User <user>
    IdentityFile ~/.ssh/<name>
    IdentitiesOnly yes
    AddKeysToAgent yes
```
```bash
ssh -G <alias> | grep -iE '^(identityfile|identitiesonly) '
ssh <alias> 'echo via config ok'
```

### Step 6: Remove the old key from the server
List first, then back up and remove by key fingerprint, then list again. Redirecting with `>` rather than editing in place keeps the file's existing permissions.
```bash
ssh <alias> 'ssh-keygen -lf ~/.ssh/authorized_keys'
KEY=$(cut -d' ' -f2 ~/.ssh/<old>.pub)
ssh <alias> "cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.bak && grep -vF '$KEY' ~/.ssh/authorized_keys.bak > ~/.ssh/authorized_keys"
ssh <alias> 'ssh-keygen -lf ~/.ssh/authorized_keys'
ssh -F /dev/null -p <port> -l <user> -i ~/.ssh/<old> -o IdentitiesOnly=yes -o BatchMode=yes <ip> true
```
The last command has to fail with a permission denied error. Delete the `.bak` file once everything checks out.

### Step 7: Git hosts
Add the new key in each git host's web UI, test it, then delete the old one there. Then move every repository to an SSH remote, using this to find them.
```bash
ssh -vT git@<git-host> 2>&1 | grep -E "Offering public key|Authenticated|Hi |denied"
find ~ -maxdepth 4 -name .git -type d -not -path '*/.*/*' -not -path '*/node_modules/*' -execdir sh -c 'echo "== $(pwd)"; git remote -v' \;
git -C <repo> remote set-url origin git@<git-host>:<user>/<repo>.git
```
Revoke any stored HTTPS token, unset the credential helper, and delete any stored plaintext git credentials.

### Step 8: Unattended keys
Never without a limit on the server. In `authorized_keys`:
```
command="<the exact command>",restrict ssh-ed25519 <key> <comment>
```
The calling script needs to pass an explicit identity file and disable identity fallback. Without that, SSH also tries every key in the agent and every default key, so if the restricted key failed the job could silently run with a stronger one instead. Test the exact SSH call the script makes. For a scheduled git push, use a deploy key scoped to that one repository, with its own alias in the SSH config.
```bash
ssh -T git@<deploy-alias>
git -C <repo> remote set-url origin git@<deploy-alias>:<user>/<repo>.git
git -C <repo> push --dry-run
```

### Step 9: Cluster or shared root access
Some platforms share root's `authorized_keys` across every node in a cluster from one replicated location. Editing it in place with a stream editor doesn't work well on that kind of filesystem; write the whole file through instead.
```bash
cp <shared-authorized-keys-path> <backup-path>
grep -v ' <comment>$' <shared-authorized-keys-path> > /tmp/ak.new && cat /tmp/ak.new > <shared-authorized-keys-path> && rm /tmp/ak.new
ssh -o BatchMode=yes root@<other-node> true && echo cluster-ssh-ok
```
Test cluster connectivity by node name, not by IP. A cluster typically records host keys by name, so an IP-based test can fail host-key verification for reasons that have nothing to do with the key rotation.

### Step 10: Find the old key in containers
As root on each node, with the old key's fingerprint in hand. A container can hold a trusted key for months without anyone using it. Scan first, then remove. The removal step keeps a backup file next to each one it edits.
```bash
for id in $(pct list | awk 'NR>1 && $2=="running"{print $1}'); do echo "== CT $id"; pct exec $id -- sh -c 'grep -lF "$1" /root/.ssh/authorized_keys /home/*/.ssh/authorized_keys 2>/dev/null' _ "$KEY"; done
for id in $(pct list | awk 'NR>1 && $2=="running"{print $1}'); do echo "== CT $id"; pct exec $id -- sh -c 'for f in /root/.ssh/authorized_keys /home/*/.ssh/authorized_keys; do [ -f "$f" ] && grep -qF "$1" "$f" && { cp "$f" "$f.oldkey.bak"; grep -vF "$1" "$f.oldkey.bak" > "$f"; echo "removed from $f"; }; done' _ "$KEY"; done
```
For a stopped container, mount its filesystem instead of starting it just to edit a file.
```bash
ID=<id>
pct mount $ID && R=/var/lib/lxc/$ID/rootfs && for f in $R/root/.ssh/authorized_keys $R/home/*/.ssh/authorized_keys; do [ -f "$f" ] && grep -qF "$KEY" "$f" && { cp "$f" "$f.oldkey.bak"; grep -vF "$KEY" "$f.oldkey.bak" > "$f"; echo "removed from $f"; }; done; pct unmount $ID
```

### Step 11: Probe the LAN with the old key
This finds hosts that were forgotten about. It only prints hosts that still accept the old key, which means it generates a burst of failed logins, so expect a monitoring alert for it.
```bash
for ip in $(nmap -p22 --open -oG - <LAN_CIDR> | awk '/22\/open/{print $2}'); do for u in <user1> <user2>; do ssh -o BatchMode=yes -o ConnectTimeout=3 -o IdentitiesOnly=yes -i ~/.ssh/<old> -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o LogLevel=ERROR $u@$ip true 2>/dev/null && echo "OLD KEY ACCEPTED: $u@$ip"; done; done
```

### Step 12: Delete the old key
Only when Steps 10 and 11 print nothing.
```bash
rm ~/.ssh/<old> ~/.ssh/<old>.pub
ls ~/.ssh
```
After a few days, delete the backup files left on the servers and in the containers.

## Verification
- Every key used by hand reports as passphrase-protected. Only the unattended keys may report no passphrase.
```bash
for f in ~/.ssh/<key> ...; do ssh-keygen -y -P "" -f "$f" >/dev/null 2>&1 && echo "NO PASSPHRASE: $f" || echo "protected: $f"; done
```
- Every host accepts the new key through the config and refuses the old one.
- The SSH daemon's own log shows which keys really authenticate, and how often, which is a better source of truth than any config file.
```bash
journalctl -u ssh --no-pager | grep "Accepted publickey" | grep -oE "SHA256:[A-Za-z0-9+/]{8}" | sort | uniq -c
```
- A key that never appears in those logs, and that no timer or script uses, has no remaining owner. Remove it.
- The first run of every affected scheduled job after the change still succeeds.

## Related Notes
- [SSH key layout](../concepts/ssh-key-layout.md)
- [Check a VPS for SSH exposure](../runbooks/check-vps-ssh-exposure.md)
- [Set up key-only SSH to a libvirt VM](../runbooks/set-up-key-only-ssh-to-a-libvirt-vm.md)

## Tags
#runbook
