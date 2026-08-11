# Migrate from Ansible to pyinfra

## Context

`playbook.yml` (157 lines, one host, `ansible.builtin` + `ansible.posix` only) is the entire
Ansible footprint. It does not cover everything: the ClickHouse tuning XMLs and both `secrets.env`
files were installed by hand, and the quadlets in `quadlets/` mount files the playbook never
creates, so the server cannot be rebuilt from this repo today. Backups are not configured at all.

Goal: one `deploy.py` that fully provisions `margherita`, replacing both the playbook and the
manual steps listed under Limitations in `docs/INSTALL.md`. pyinfra v3.10.0 is already installed
(`~/.local/bin/pyinfra`, uv tool). No new dependencies.

## Baseline

The port starts from a clean baseline:

- All 11 files in `quadlets/` and `Caddyfile` match the box **byte-for-byte** (sha256).
- Both local `*.secrets.env` files match `/opt/{plausible,miniflux}/secrets.env` byte-for-byte, so
  there is no stale-secret risk in taking over their deployment.
- Quadlet units report `is-enabled` = `generated`, confirming `enabled=True` is wrong for them.

Two constraints that shape the deploy:

- **`sudo` requires a password** for `kevin` (`(ALL) ALL`, plus one `NOPASSWD` caddy-reload rule).
  So `config.py` sets `SUDO = True` and every run needs `--use-sudo-password`, which prompts.
  There is no `USE_SUDO_PASSWORD` config key — it is a CLI flag only.
- `/opt/caddy/{sites,static}` are written by the blog deploy as `kevin`. The deploy manages their
  *permissions* (`2775 root:kevin`) and must never sync or delete their *contents*.

## Target layout

```
config.py                  SUDO = True, REQUIRE_PYINFRA_VERSION = "~=3.10"
inventory.py               vps = ["margherita"]          # resolves via ~/.ssh/config
deploy.py                  ~200 lines, playbook order, then the newly-automated sections
Caddyfile                  unchanged
quadlets/                  unchanged -> files.sync
files/                     new: everything currently pasted by hand
  dnf-automatic.conf              incl. reboot = when-needed
  fail2ban-sshd.local
  sudoers-caddy-reload
  backup.sh                       authored, see step 0
  backup.service  backup.timer
  clickhouse/{logs,ipv4-only,low-resources}.xml   copied verbatim off the box
plausible.secrets.env      renamed from secrets.env
miniflux.secrets.env       unchanged
restic.secrets.env         new, does not exist on the box yet
```

`.gitignore` becomes `*.secrets.env` (one line, covers all three).

Run with `pyinfra inventory.py deploy.py --use-sudo-password`; `config.py` is picked up
automatically. `playbook.yml` and `inventory.yml` are deleted only after verification passes.

## Step 0 — gather what only exists on the box

Copy the three ClickHouse XMLs **verbatim** — they are the one piece of live config not in git:

```
scp margherita:/opt/plausible/clickhouse/'*.xml' files/clickhouse/
```

Do not tidy their broken indentation or the two malformed `-->` comment lines in the same commit:
`files.put` on them restarts ClickHouse, so any content change should be its own deliberate step.

Everything else that `INSTALL.md` used to describe as installed is simply **absent** —
`/usr/local/sbin` is empty, there are no `backup` units, and no `/root/.restic-env`. So those files
get authored fresh from the recipe in `INSTALL.md`, not copied.

Auto-reboot needs no files at all: `reboot = when-needed` in `/etc/dnf/automatic.conf` covers it
natively, and it is already in `playbook.yml`, so the port just carries the config content across.

The restic credentials do not exist anywhere yet: create the Hetzner bucket + keys, write
`restic.secrets.env`, and run `restic init` by hand once. `restic init` stays out of the deploy —
it errors on an existing repo.

## Step 1 — `deploy.py`

Module mapping (verified against the installed pyinfra 3.10 API):

| Ansible | pyinfra |
| --- | --- |
| `systemd_service` | `systemd.service(name, running=, enabled=, restarted=, daemon_reload=)` |
| `dnf` + `state: latest` | `dnf.packages([...], latest=True)` |
| `copy` (src file) | `files.put(src=, dest=, mode=)` |
| `copy` (inline `content`) | `files.put` from `files/` — no heredocs in the deploy |
| `file: state=directory` | `files.directory(path, group=, mode=)` |
| `command: restorecon` | `server.shell` |
| `ansible.posix.firewalld` | no operation exists → `server.shell` with `firewall-cmd` |
| `loop:` | plain `for` loop, or `files.sync` |

Ported as-is: `fstrim.timer`, `dnf-automatic` + config + timer, firewalld, `/opt/*` dirs,
`Caddyfile`, the `2775 root:kevin` caddy dirs, the caddy-reload sudoers drop-in,
`restorecon -RF /opt`, podman + `podman-auto-update.timer`, quadlets, fail2ban, restic package.

Two behaviours the playbook already has, to preserve exactly:

- **Restart the container services only when a quadlet changed, and restart `caddy` last.** In
  pyinfra: keep the `files.sync` result and pass `_if=quadlets.did_change` to the restarts, with
  `caddy` after the apps. This is not cosmetic — a Caddy that starts before the containers it
  proxies to 502s on `lookup plausible: i/o timeout` until it is recreated. See Troubleshooting in
  `docs/INSTALL.md`.
- **`reboot = when-needed`** in the `/etc/dnf/automatic.conf` content.

Two deliberate improvements:

1. **`files.sync("quadlets", "/etc/containers/systemd")`** replaces the hardcoded 11-file `loop:`
   (leave `delete=False`). Adding a quadlet becomes "add the file" — the same itch as commit
   `b278a9f` ("don't hardcode external caddy services").
2. **Drop `enabled=True` on the quadlet-generated units** — confirmed `generated` on the box;
   `[Install] WantedBy=multi-user.target` in each `.container` already handles boot.

Newly automated:

4. `files.directory` for `/opt/plausible/{pgdata,chdata,chlogs,clickhouse,plausible-data}`. They
   exist on the box but nothing recreates them, and a missing bind-mount *file* makes podman
   create a directory in its place — exactly how the ClickHouse mounts break on a rebuild.
5. `files.put` the three ClickHouse XMLs (`mode="0644"`), before the quadlet restarts.
6. `files.put` the three secrets files with **`mode="0600"`, `user="root"`, `group="root"`** to
   `/opt/plausible/secrets.env`, `/opt/miniflux/secrets.env`, `/root/.restic-env`. Both live files
   are currently `0644`, and the miniflux one is owned by `kevin`.
7. `files.put` `backup.sh` to `/usr/local/sbin/` (`mode="0755"`) and the two `backup.*` units to
   `/etc/systemd/system/`, then
   `systemd.service("backup.timer", running=True, enabled=True, daemon_reload=True)`. That is a
   real unit file, so `enabled=True` is correct here — unlike the quadlets.

Secrets stay plaintext-gitignored files: the box is the only consumer and `files.put` already does
the job. Add `sops`/`age` when a secret needs to live in git — not now.

## Fixes to carry in the port

1. **firewalld is installed but never enabled or started** by the playbook; only the RPM preset
   makes it work. Add an explicit `systemd.service("firewalld", running=True, enabled=True)` before
   the `firewall-cmd` calls.
2. **`validate: visudo -cf %s` has no pyinfra equivalent.** Do not drop it — a malformed sudoers
   drop-in locks out sudo, and `kevin`'s password sudo is the only path to root. Port as the
   `files.put` followed by
   `server.shell("visudo -cf /etc/sudoers.d/caddy-reload || { rm -f /etc/sudoers.d/caddy-reload; exit 1; }")`.

Note the jail the playbook writes uses `bantime = 1d`, while the one installed by hand on the box
uses `1h`. The first run of either the playbook or `deploy.py` changes that.

Not part of the port: `/opt/caddy/sites/blog.inc` is an unused duplicate of `blog.part` and can be
deleted by hand.

## Verification

1. `pyinfra inventory.py deploy.py --use-sudo-password --dry -v` — read every diff. Expect changes
   to `/etc/dnf/automatic.conf`, `/etc/fail2ban/jail.d/sshd.local`, the secrets file modes, and the
   new `files/`-sourced units. Expect **no** diff for `quadlets/` or the `Caddyfile`, since those
   are already byte-identical; anything else there means the deploy is rewriting content.
2. Real run. Then on the box:
   `systemctl is-active caddy plausible miniflux plausible-postgres plausible-clickhouse miniflux-postgres`,
   `sudo firewall-cmd --list-services`, `sudo fail2ban-client status sshd`,
   `systemctl list-timers | grep -E 'backup|dnf|podman|fstrim'` (the backup timer is new), and
   `sed -n 1,10p /etc/dnf/automatic.conf` showing `[commands]` back in place.
3. `curl -s -o /dev/null -w '%{http_code}' https://{plausible,miniflux}.kevinschweikert.de` → 200
   (not 502), `https://kevinschweikert.de` → 200, `.../wp-login.php` → 403.
4. `sudo -l` as `kevin` still lists the caddy reload rule; `sudo visudo -c` clean.
5. `sudo /usr/local/sbin/backup.sh` by hand, then `restic snapshots` shows a snapshot, then
   `restic restore latest --target /tmp/restore-test` to prove restores work.
6. Second `pyinfra` run — expect no changes except the `server.shell` ops (`firewall-cmd`,
   `restorecon`, the sudoers validate), which always report as changed. **No service restarts**,
   which is what proves improvement 2 works.
7. Only then: `jj` commit deleting `playbook.yml` + `inventory.yml`, and put the run command in
   `README.md`.

## Not doing

- No roles/`@deploy` functions/host-vars split. One host, ~200 lines, one file. Add the abstraction
  when there is a second server.
- No `pyproject.toml`/venv in the repo — pyinfra is a uv tool, `config.py` pins the version.
- No SSH hardening, user creation, or `restic init`: one-shot bootstrap, and locking yourself out
  via a config-management typo is a bad trade. `INSTALL.md` keeps the recipes.
- Not touching the ClickHouse XML contents, and not implementing the Caddy fail2ban jail idea.
