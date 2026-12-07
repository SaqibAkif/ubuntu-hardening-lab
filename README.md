# Ubuntu Hardening Lab

Hardened Ubuntu 24.04 VM in VirtualBox (host-only lab).

## What was hardened
- UFW firewall: default deny incoming, allow outgoing, only 22/tcp allowed
- SSH: PasswordAuthentication no, PermitRootLogin no, PubkeyAuthentication yes
- Removed insecure service: CUPS (port 631)
- Created least-privilege user: `ops` (sudo only, no root login)
- Enabled automatic security updates

## How to verify
```bash
sudo ufw status verbose
sudo ss -tlnp
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication'
id ops
