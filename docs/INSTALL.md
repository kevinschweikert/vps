# margherita — server documentation

This server is a Hetzner virtual private server (VPS). It runs three web services behind one
reverse proxy:

| Address | Service |
| --- | --- |
| `kevinschweikert.de` | static blog, files in `/opt/caddy/static/blog` |
| `plausible.kevinschweikert.de` | Plausible analytics |
| `miniflux.kevinschweikert.de` | Miniflux feed reader |

## System data

| Item | Value |
| --- | --- |
| Host name | `margherita` |
| Address | `195.201.117.229` |
| Operating system | Rocky Linux 10 |
| Disk | 38 GB |
| Memory | 3.5 GB |
| Time zone | UTC, with network time protocol (NTP) active |
| Container engine | Podman, with systemd quadlets |
| Access | SSH to the user `kevin`, with the key `~/.ssh/id_ed25519` |

Memory is the limit on this server. ClickHouse, two PostgreSQL databases and Plausible use
approximately 2.2 GB together.

## Architecture

Podman starts all containers. Systemd controls them with quadlet files in
`/etc/containers/systemd`. Each container is a systemd service, for example `caddy.service`.

Three container networks isolate the services:

| Network | Members |
| --- | --- |
| `proxy` | `caddy`, `plausible`, `miniflux` |
| `plausible` | `plausible`, `plausible-postgres`, `plausible-clickhouse` |
| `miniflux` | `miniflux`, `miniflux-postgres` |

Caddy is the only container with published ports (80 and 443). It finds the application containers
by their names on the `proxy` network. Podman gives this name service with `aardvark-dns`.

Caddy reads `/opt/caddy/Caddyfile`. This file also includes all files that agree with
`sites/*.Caddyfile`. A separate deployment writes the blog files and the blog site configuration.
Therefore you can add a site without a change to this repository.

The `badpaths` snippet in the `Caddyfile` gives the response 403 to requests for known attack
paths. The standard Caddy image does not include rate limits.

## Configuration management

Do all recurrent configuration with the playbook. Do not make changes on the server.

```bash
ansible-playbook -i inventory.yml playbook.yml -K
```

The playbook controls these files:

| Location on the server | Source in this repository |
| --- | --- |
| `/etc/containers/systemd/` | `quadlets/` |
| `/opt/caddy/Caddyfile` | `Caddyfile` |
| `/etc/dnf/automatic.conf` | contents in the playbook |
| `/etc/fail2ban/jail.d/sshd.local` | contents in the playbook |
| `/etc/sudoers.d/caddy-reload` | contents in the playbook |

The playbook also installs the packages, starts the timers, makes the directories in `/opt`, and
corrects the SELinux labels.

The playbook restarts the container services only after a change to a quadlet file. It restarts
`caddy` last. Refer to [Troubleshooting](#troubleshooting) for the reason.

### Quadlet rules

- Systemd makes the units from the quadlet files. Therefore `systemctl is-enabled` shows
  `generated`, and you cannot use `systemctl enable` on them. `WantedBy=multi-user.target` in the
  `[Install]` section of each `.container` file starts the container at boot.
- Add `:Z` to each bind mount of a host directory. SELinux prevents access without this option.
- Use the key `NetworkName` in a `.network` file. Do not use `Name`.
- Run `systemctl daemon-reload` after a manual change to a quadlet file.

## Security

### Access

Password authentication is off. SSH permits only key authentication.

The user `kevin` has full `sudo` permissions, but must give a password. One exception exists in
`/etc/sudoers.d/caddy-reload`. It permits the blog deployment to load a new Caddy configuration
without a password:

```
kevin ALL=(root) NOPASSWD: /usr/bin/podman exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Warning: An incorrect file in `/etc/sudoers.d` can remove all access to root permissions. Validate
each change with `visudo -cf FILE` before you install it.

### Firewall

`firewalld` permits three services: `ssh`, `http` and `https`.

```bash
sudo firewall-cmd --list-all
```

### Protection against brute-force attacks

`fail2ban` reads the systemd journal and bans an address after 5 failed SSH logins. The jail is
`/etc/fail2ban/jail.d/sshd.local`. The `fail2ban-firewalld` package makes `firewalld` apply the
bans.

```bash
sudo fail2ban-client status sshd
```

### Automatic updates

`dnf-automatic.timer` applies security updates one time each day, between 06:00 and 07:00 UTC.
The configuration is `/etc/dnf/automatic.conf`:

```ini
[commands]
upgrade_type = security
apply_updates = yes
random_sleep = 0
reboot = when-needed
```

A security update becomes effective only after the old code stops. A new kernel does nothing before
a restart of the server. New `glibc` or `openssl` files do not change `sshd`, `podman`, `firewalld`
or `systemd` while these programs continue to run. Therefore `reboot = when-needed` is necessary.
It restarts the server after an update of the kernel, `systemd` or `glibc`. The default reboot
command gives a delay of 5 minutes and a message to all users.

To change the time of the update, add a drop-in file for `dnf-automatic.timer`.

`podman-auto-update.timer` is a separate function. It gets new container images each day. The
containers do not use the packages of the host operating system.

## Backups

Warning: Backups are not configured. This server has no copy of the Plausible data or the Miniflux
data. The steps that follow configure the backups.

The `restic` package is installed. Make a bucket and access keys at Hetzner Object Storage, then
write `/root/.restic-env` with mode `0600`:

```bash
export AWS_ACCESS_KEY_ID=ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=SECRET_KEY
export RESTIC_REPOSITORY=s3:https://REGION.your-objectstorage.com/BUCKET
export RESTIC_PASSWORD=LONG_PASSWORD
```

Make the repository one time. The command fails if the repository exists:

```bash
source /root/.restic-env
restic init
```

Write `/usr/local/sbin/backup.sh` with mode `0755`:

```bash
#!/bin/bash
set -e
source /root/.restic-env
restic backup /opt /etc/containers/systemd
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

Write `/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Daily restic backup to Hetzner S3

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/backup.sh
```

Write `/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Run daily backup

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

Start the timer, then do a test of the backup and the restoration:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
sudo /usr/local/sbin/backup.sh
restic snapshots
restic restore latest --target /tmp/restore-test
```

This backup copies the database files while the databases run. The result is correct only if the
databases can recover from an interruption. For better data, write a dump with `pg_dump` into
`/opt` before the backup runs.

## Application data and secrets

| Path | Content |
| --- | --- |
| `/opt/caddy/Caddyfile` | proxy configuration |
| `/opt/caddy/sites/` | site configurations from other deployments |
| `/opt/caddy/static/` | static files, includes the blog |
| `/opt/plausible/pgdata`, `/opt/plausible/chdata` | Plausible databases |
| `/opt/plausible/clickhouse/*.xml` | ClickHouse tuning, mounted read-only |
| `/opt/plausible/secrets.env` | `SECRET_KEY_BASE`, database passwords |
| `/opt/miniflux/pgdata` | Miniflux database |
| `/opt/miniflux/secrets.env` | database password, administrator password, YouTube key |

The directories `/opt/caddy/sites` and `/opt/caddy/static` have mode `2775` and the group `kevin`.
The blog deployment writes them as the user `kevin`.

The three ClickHouse files limit the resources that ClickHouse uses:

| File | Function |
| --- | --- |
| `low-resources.xml` | applies the ClickHouse instructions for less than 16 GB of memory |
| `logs.xml` | removes the unnecessary log tables, keeps `query_log` for 30 days |
| `ipv4-only.xml` | sets `listen_host` to `0.0.0.0` |

Warning: Podman makes a directory if a file for a bind mount does not exist. If one of these three
files is absent, ClickHouse starts without its limits and uses too much memory.

Keep a copy of the two `secrets.env` files in a safe location. This repository does not include
them. The pattern `*.secrets.env` in `.gitignore` prevents this.

Warning: The PostgreSQL data directories keep the password from their first start. A change to
`POSTGRES_PASSWORD` in a `secrets.env` file does not change the database. The application then
fails at its next restart.

## Operation

Status of the server:

```bash
systemctl --failed
systemctl list-timers --all
sudo podman ps
journalctl -p 3 -xb --no-pager
```

Status of one service:

```bash
journalctl -u caddy -u plausible -u miniflux --no-pager -n 50
```

Number of packages that are not current. The value must be approximately 0:

```bash
dnf -q check-update | wc -l
```

Status of the web services from a different computer:

```bash
for u in kevinschweikert.de plausible.kevinschweikert.de miniflux.kevinschweikert.de; do
  curl -s -o /dev/null -w "%{http_code} $u\n" https://$u
done
```

Make sure that the protection against attack paths is in operation. The result must be 403:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://miniflux.kevinschweikert.de/wp-login.php
```

## Troubleshooting

### Plausible or Miniflux gives the response 502

Look in the Caddy log for a message like `dial tcp: lookup plausible: i/o timeout`:

```bash
journalctl -u caddy --no-pager -n 50
```

This message shows that Caddy cannot find the address of the application container. The
applications are in operation, but the name service for Caddy is not correct. This condition occurs
if Podman makes the application containers again while Caddy continues to run. The new containers
get new addresses, and `aardvark-dns` does not answer for the network namespace of Caddy.

To correct the condition, make the Caddy container again:

```bash
sudo systemctl restart caddy
```

To prevent the condition, restart `caddy` after the applications, and only after a change to a
quadlet file. The playbook does this.

### A container cannot use a file or directory in `/opt`

The SELinux labels are not correct. This occurs after a move, a copy or a restoration of files:

```bash
sudo restorecon -RF /opt
```

### A container does not start after a change to a network

```bash
sudo systemctl daemon-reload
sudo systemctl restart CONTAINER.service
```

## Installation of a new server

Do these steps one time, as the user `root`, on a new server. Do not put these steps in the
playbook. An error in the SSH configuration or the `sudo` configuration removes your access to the
server.

1. Install the current packages, then restart the server:

   ```bash
   dnf update -y
   reboot
   ```

2. Set the time and the periodic disk operation:

   ```bash
   timedatectl set-ntp true
   systemctl enable --now fstrim.timer
   ```

3. Make the user, and give the user `sudo` permissions:

   ```bash
   adduser USERNAME
   passwd USERNAME
   usermod -aG wheel USERNAME
   ```

4. Install the public key of the user:

   ```bash
   install -d -m 700 -o USERNAME -g USERNAME /home/USERNAME/.ssh
   vi /home/USERNAME/.ssh/authorized_keys
   chmod 600 /home/USERNAME/.ssh/authorized_keys
   chown -R USERNAME:USERNAME /home/USERNAME/.ssh
   ```

5. Make sure that `ssh USERNAME@HOST` and `sudo -i` operate correctly. Use a second terminal. Keep
   the first terminal open.

6. Set these values in `/etc/ssh/sshd_config`:

   ```
   PermitRootLogin no
   PasswordAuthentication no
   PubkeyAuthentication yes
   ```

7. Restart SSH, then make sure that a login as `root` fails and a login with a key is successful:

   ```bash
   systemctl restart sshd
   ```

8. Start the firewall and permit the three services:

   ```bash
   systemctl enable --now firewalld
   firewall-cmd --permanent --add-service=ssh --add-service=http --add-service=https
   firewall-cmd --reload
   ```

9. Install the packages that the playbook needs:

   ```bash
   dnf install -y epel-release
   dnf install -y podman fail2ban restic dnf-automatic dnf-plugins-core
   ```

10. Run the playbook from your computer. Refer to
    [Configuration management](#configuration-management).

11. Configure the backups. Refer to [Backups](#backups).

## Recovery after a failure

The server is replaceable. The data is not.

1. Make a new VPS.
2. Do the steps in [Installation of a new server](#installation-of-a-new-server).
3. Install `restic` and write `/root/.restic-env`.
4. Restore the data:

   ```bash
   source /root/.restic-env
   restic restore latest --target /
   ```

5. Correct the SELinux labels, then start the containers:

   ```bash
   restorecon -RF /opt
   systemctl daemon-reload
   ```

6. Run the playbook. It makes all other configuration again.
7. Restart the server, then do the steps in [Operation](#operation).

Keep these items in a different location: this repository, the two `secrets.env` files, and the
`restic` repository password.

## Limitations

These functions are not automatic. Do them by hand, or add them to the configuration management:

- The backups. Refer to [Backups](#backups).
- The three ClickHouse files in `/opt/plausible/clickhouse`.
- The two `secrets.env` files. Their mode is `0644`. The correct mode is `0600`.

The `Caddyfile` has no log for the `badpaths` snippet. Therefore `fail2ban` cannot ban the
addresses that request the attack paths. To add this function, write a log file in the snippet,
mount `/var/log/caddy` in the Caddy container, and make a filter with
`failregex = ^<HOST> - .* 403`.
