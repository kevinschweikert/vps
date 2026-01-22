# Rocky/RHEL VPS Setup (Podman + Quadlet) - Quick README

Goal: secure, low-maintenance VPS with:

- non-root SSH + sudo
- firewalld
- SELinux-friendly volumes
- automatic OS security updates + optional reboot-if-needed
- podman quadlets + auto-update
- Caddy reverse proxy (basic bot path blocking)
- restic backups to Hetzner Object Storage (S3)
- optional fail2ban (sshd)

Assumptions:

- You start as root on a fresh Rocky/RHEL-style VPS.
- Replace values like USERNAME, DOMAIN, REGION, BUCKET, etc.

---

1. Base updates, time, trim

---

dnf update -y
reboot

# After reboot:

timedatectl set-ntp true

# Optional (recommended for SSD-backed VPS):

systemctl enable --now fstrim.timer

---

2. Create user, sudo, SSH key login

---

# Create user

adduser USERNAME
passwd USERNAME
usermod -aG wheel USERNAME

# Add SSH public key for USERNAME

mkdir -p /home/USERNAME/.ssh
nano /home/USERNAME/.ssh/authorized_keys

# paste your public key on a single line, save

chmod 700 /home/USERNAME/.ssh
chmod 600 /home/USERNAME/.ssh/authorized_keys
chown -R USERNAME:USERNAME /home/USERNAME/.ssh

# Test login from your local machine BEFORE disabling root:

# ssh USERNAME@SERVER_IP

# sudo -i

---

3. Harden SSH (disable root login, disable password auth)

---

nano /etc/ssh/sshd_config

# Ensure these are set (add if missing):

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes

systemctl restart sshd

# Keep your current session open; test in a new terminal:

# ssh root@SERVER_IP (should fail)

# ssh USERNAME@SERVER_IP (should work)

---

4. Firewall (firewalld)

---

systemctl enable --now firewalld

# Minimal typical ports:

firewall-cmd --permanent --add-service=ssh
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload

# Check:

firewall-cmd --list-all

# Optional: avoid exposing cockpit to the internet:

# firewall-cmd --permanent --remove-service=cockpit

# firewall-cmd --reload

---

5. Automatic OS security updates (dnf-automatic)

---

dnf install -y dnf-automatic dnf-plugins-core

nano /etc/dnf/automatic.conf

# Set:

[commands]
upgrade_type = security
apply_updates = yes
random_sleep = 0

systemctl enable --now dnf-automatic.timer

# Check schedule:

systemctl list-timers | grep dnf

---

6. Optional: auto reboot if required (nightly)

---

nano /usr/local/sbin/auto-reboot-if-needed.sh

# Paste:

#!/bin/bash
/usr/bin/needs-restarting -r
if [ $? -ne 0 ]; then
logger "Auto-reboot: rebooting system due to required restart"
/sbin/reboot
fi

chmod +x /usr/local/sbin/auto-reboot-if-needed.sh

nano /etc/systemd/system/auto-reboot-if-needed.service

# Paste:

[Unit]
Description=Reboot system if required after updates

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/auto-reboot-if-needed.sh

nano /etc/systemd/system/auto-reboot-if-needed.timer

# Paste (runs at 04:00):

[Unit]
Description=Check if reboot is needed

[Timer]
OnCalendar=_-_-* 04:00:00
Persistent=true

[Install]
WantedBy=timers.target

systemctl daemon-reload
systemctl enable --now auto-reboot-if-needed.timer

systemctl list-timers | grep reboot

---

7. Podman quadlets (systemd-managed containers)

---

# Quadlet directory:

# /etc/containers/systemd/

# After changes:

systemctl daemon-reload

# Helpful checks:

podman ps
systemctl --failed

---

8. Podman auto-update (containers)

---

systemctl enable --now podman-auto-update.timer

# Confirm:

systemctl list-timers | grep podman

# Manual test:

podman auto-update

# Logs:

journalctl -u podman-auto-update.service --no-pager -n 200

---

9. SELinux volume labels (important for Podman mounts)

---

# In quadlets, use :Z for host bind mounts:

# Volume=/opt/app/data:/data:Z

# If SELinux labels are wrong (after moves/copies/restores):

restorecon -Rv /opt/app

---

10. Quadlet network as code (.network)

---

# Example: /etc/containers/systemd/app.network

# NOTE: key is NetworkName (not Name)

nano /etc/containers/systemd/app.network

[Unit]
Description=App Podman Network

[Network]
NetworkName=app-net
Driver=bridge

# In your containers:

# Network=app.network

# Reload:

systemctl daemon-reload

# If a container fails to start due to network issues:

# systemctl restart <container>.service

---

11. Caddy reverse proxy (basic path blocking)

---

# Minimal, no plugins. Rate limiting is NOT available in default Caddy image.

# Example site:

# /opt/plausible/Caddyfile

DOMAIN {
encode zstd gzip

    @badpaths {
        path /wp-admin* /wp-login* /wp-content* /wp-includes* /xmlrpc.php /.env /.git/* /phpmyadmin* /pma* /admin* /config* /setup*
    }
    respond @badpaths 403

    reverse_proxy plausible:8000

}

# Restart Caddy (quadlet service name example):

systemctl restart caddy.service

# Check logs:

podman logs --tail 200 caddy

---

12. Optional: fail2ban for SSH brute force

---

# fail2ban is in EPEL on Rocky/RHEL.

dnf install -y epel-release
dnf install -y fail2ban

mkdir -p /etc/fail2ban/jail.d
nano /etc/fail2ban/jail.d/sshd.local

[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h

systemctl enable --now fail2ban
systemctl restart fail2ban

# Check:

fail2ban-client status
fail2ban-client status sshd

---

13. Backups to Hetzner Object Storage (S3) with restic

---

dnf install -y restic

# Create env file:

nano /root/.restic-env

# Paste and replace values:

export AWS_ACCESS_KEY_ID=HETZNER_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=HETZNER_SECRET_KEY
export RESTIC_REPOSITORY=s3:https://REGION.your-objectstorage.com/BUCKET_NAME
export RESTIC_PASSWORD=VERY_STRONG_LONG_PASSWORD

chmod 600 /root/.restic-env
source /root/.restic-env

# One-time init:

restic init

# Backup script:

nano /usr/local/sbin/backup.sh

#!/bin/bash
set -e
source /root/.restic-env

restic backup\
/opt\
/etc/containers/systemd

restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

chmod +x /usr/local/sbin/backup.sh

# Test:

/usr/local/sbin/backup.sh
restic snapshots

# Systemd timer (daily 03:00):

nano /etc/systemd/system/backup.service

[Unit]
Description=Daily restic backup to Hetzner S3

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/backup.sh

nano /etc/systemd/system/backup.timer

[Unit]
Description=Run daily backup

[Timer]
OnCalendar=_-_-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target

systemctl daemon-reload
systemctl enable --now backup.timer

systemctl list-timers | grep backup

# Test restore (important):

restic restore latest --target /tmp/restore-test
ls -la /tmp/restore-test

---

14. What to keep in backups / version control

---

Back up:

- /opt (app data, configs, secrets.env)
- /etc/containers/systemd (quadlets)

Also keep off-box copies of:

- Caddyfile
- secrets.env (secure storage)

---

15. Quick health commands

---

systemctl --failed
journalctl -p 3 -xb --no-pager
firewall-cmd --list-all
podman ps
podman auto-update
journalctl -u podman-auto-update.service --no-pager -n 200
restic snapshots

---

16. Disaster recovery outline

---

1. Provision new VPS
2. Install restic
3. Restore /opt and /etc/containers/systemd from S3
4. systemctl daemon-reload
5. enable timers/services as needed
6. reboot

Notes:

- Treat the server as disposable.
- Treat data and configuration as precious and reproducible.

---

caddy f2b

(badpaths) {
@badpaths {
path /wp-admin* /wp-login* /wp-content* /wp-includes* /xmlrpc.php /.env /.git* /phpmyadmin* /pma* /admin* /config* /setup*
}

    log {
        output file /var/log/caddy/badpaths.log
        format single_field common_log
    }

    respond @badpaths 403

}

filter:

failregex = ^<HOST> - .* 403
