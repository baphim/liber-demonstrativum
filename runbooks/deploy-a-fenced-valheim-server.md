# Deploy a fenced Valheim server

## Purpose
Stand up a modded Valheim dedicated server in a VM that's reachable from the internet but can't reach the LAN or the tailnet. Placeholders in angle brackets need filling in.

## Steps

### Step 1
Check for room on the node, and that the address is free.
```bash
free -h; pvesm status; qm list; pct list
ping -c 3 <VM_IP>
```

### Step 2
Make a dedicated key for this VM, rather than reusing an existing one.
```bash
ssh-keygen -t ed25519 -f ~/.ssh/<name>_ed25519 -C "<purpose>"
cat ~/.ssh/<name>_ed25519.pub
```
Put that one public line somewhere the VM build step can read it. Add this to `~/.ssh/config`:
```
Host <name>
    HostName <VM_IP>
    User <user>
    IdentityFile ~/.ssh/<name>_ed25519
    IdentitiesOnly yes
```

### Step 3
Download and verify the cloud image, as root on the node.
```bash
cd /root
wget <cloud-image-url>
wget <checksum-file-url>
sha512sum -c --ignore-missing <checksum-file>
```

### Step 4
Create the VM.
```bash
qm create <VMID> --name valheim --memory 8192 --balloon 0 --cores 4 --cpu host \
  --net0 virtio,bridge=vmbr0,firewall=1 --scsihw virtio-scsi-single \
  --ostype l26 --agent enabled=1 --onboot 1
qm set <VMID> --scsi0 <storage>:0,import-from=<cloud-image-path>,discard=on,ssd=1
qm disk resize <VMID> scsi0 32G
qm set <VMID> --ide2 <storage>:cloudinit --boot order=scsi0 --serial0 socket --vga serial0
qm set <VMID> --ciuser <user> --sshkeys <key-file> \
  --ipconfig0 ip=<VM_IP>/24,gw=<GATEWAY> --nameserver 1.1.1.1
qm start <VMID>
```

### Step 5
In the VM:
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent docker.io docker-cli docker-compose rsync
sudo timedatectl set-timezone <timezone>
sudo systemctl start qemu-guest-agent
sudo reboot
```

### Step 6
Make a project directory with an environment file (mode 600) holding the server name, world name and password, and this compose file. World modifiers have to be set before the world is first generated.
```yaml
services:
  valheim:
    image: ghcr.io/community-valheim-tools/valheim-server
    container_name: valheim
    cap_add:
      - sys_nice
    ports:
      - "2456-2457:2456-2457/udp"
    volumes:
      - ./config:/config
      - ./data:/opt/valheim
    environment:
      SERVER_NAME: "${SERVER_NAME}"
      WORLD_NAME: "${WORLD_NAME}"
      SERVER_PASS: "${SERVER_PASS}"
      SERVER_PUBLIC: "false"
      SERVER_ARGS: "-modifier resources more"
      ADMINLIST_IDS: "V_<STEAMID64>"
      PERMITTEDLIST_IDS: "V_<STEAMID64> V_<STEAMID64>"
      BEPINEX: "true"
      BACKUPS_MAX_AGE: "7"
      TZ: "<timezone>"
    stop_grace_period: 2m
    restart: unless-stopped
```
```bash
sudo docker compose up -d
sudo docker compose logs -f
```

### Step 7
Fence the VM. On the node, write a per-VM firewall file. The datacenter firewall has to be enabled first.
```
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT

[RULES]
IN ACCEPT -p udp -dport 2456:2457
IN ACCEPT -source <ADMIN_HOST_IP> -p tcp -dport 22
OUT DROP -dest <LAN_CIDR>
OUT DROP -dest <TAILNET_CIDR>
OUT DROP -dest 10.0.0.0/8
OUT DROP -dest 172.16.0.0/12
OUT DROP -dest ::/0
```

### Step 8
In the ISP's router app, reserve the VM's and the admin host's addresses, then forward the game's UDP port range to the VM. Forward nothing else.

### Step 9
Snapshot before adding mods.
```bash
qm snapshot <VMID> premods
```

### Step 10
Copy mods from a mod-manager profile on another machine. Exclude player-only mods, since the server doesn't need those. On the VM:
```bash
cd ~/valheim && sudo docker compose stop
rm -rf ~/modstage && mkdir -p ~/modstage
```
From the other machine, over SSH to the VM's alias:
```bash
rsync -av --exclude='<player-only-mod>' --exclude='BepInEx.cfg' \
  "<profile-path>/plugins" "<profile-path>/config" <name>:modstage/
```
Back on the VM:
```bash
sudo mkdir -p config/bepinex/plugins
sudo cp -r ~/modstage/plugins/. config/bepinex/plugins/
sudo cp -r ~/modstage/config/. config/bepinex/
sudo docker compose up -d
```
Export a new profile code for the other players afterward.

### Step 11
Add the VM to the backup job.

### Changing mods later
Take a new snapshot, then repeat Step 10. The copy only adds and overwrites; removing a mod means deleting its files from the plugins folder by hand.

### Rolling back
```bash
qm listsnapshot <VMID>
qm stop <VMID> && qm rollback <VMID> <SNAPSHOT> && qm start <VMID>
```
This throws away any world progress since the snapshot. On copy-on-write storage, rolling back past the newest snapshot means deleting the newer ones first.

## Verification
- From the VM, a ping to a LAN host fails and a connection to the hypervisor's own management port times out.
- A connection out to the general internet still succeeds.
- SSH from the admin host still works.
- A player on the allowlist can join, and the resource modifier takes effect.

## Related Notes
- [Valheim](../services/valheim.md)
- [Proxmox firewall and tailnet traffic](../concepts/proxmox-firewall-and-tailnet-traffic.md)

## Tags
#runbook
