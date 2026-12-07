# Ubuntu Hardening Lab

Hardened Ubuntu 24.04 VM in VirtualBox (host-only lab).

## What was hardened
- UFW firewall: default deny incoming, allow outgoing, only 22/tcp allowed
- SSH: PasswordAuthentication no, PermitRootLogin no, PubkeyAuthentication yes
- Removed insecure service: CUPS (port 631)
- Created least-privilege user: `ops` (sudo only, no root login)
- Enabled automatic security updates

## 1. How to Rebuild - Fresh VM
1. VirtualBox: Create new VM, Ubuntu 24.04, 2GB RAM, 20GB Disk
2. Network: Host-only Adapter
3. Install Ubuntu, create user `ops`
4. Take snapshot: Before-Hardening
5. Save starting state:
   ss -tulpn > evidence/before-ss.txt
   sshd -T > evidence/before-sshd.txt
   id > evidence/before-id.txt

## 2. How to Re-run Hardening - Same Order

### Step 1 - Update system
sudo apt update && sudo apt upgrade -y
Check: apt list --upgradable

### Step 2 - Remove CUPS
sudo systemctl stop cups
sudo systemctl disable cups
sudo apt remove --purge cups -y
Check: ss -tlnp | grep 631
It must be empty. Empty means CUPS is closed.

### Step 3 - Firewall, allow only SSH
sudo ufw allow 22/tcp
sudo ufw enable
Check: sudo ufw status

### Step 4 - SSH Key Setup - Do this BEFORE turning off password
ssh-keygen -t ed25519
ssh-copy-id ops@<vm-ip>
Test in a new terminal:
ssh ops@<vm-ip>
If login works without password, then go to Step 5. If not, do not go ahead.

### Step 5 - Turn off password login
sudo nano /etc/ssh/sshd_config
Set:
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
Then reload:
sudo systemctl restart ssh
Check: sshd -T | grep -i password

### Step 6 - Automatic updates
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades

## 3. How to Verify
sudo ufw status verbose
sudo ss -tlnp
nmap -sV <vm-ip>

Evidence files are in:
evidence/firewall-before.txt
evidence/firewall-after.txt
evidence/services-before.txt
evidence/services-after.txt
evidence/ssh-before.txt
evidence/ssh-after.txt
evidence/user-before.txt
evidence/user-after.txt
