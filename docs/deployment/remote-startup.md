# Remote server startup (`ssh nginx`)

Quick reference for **bitvocation.timeintosats.com** on the VPS (prefix **`/root`**, custom **`/usr/local/nginx/sbin/nginx`**), supervised by **systemd**.

Paths assume:

| Path | Purpose |
|------|---------|
| `/root/nginx.conf` | Symlink → `/root/nginx/conf/root-nginx.conf` (`conf/root-nginx.conf` in repo) |
| `/root/nginx/conf/` | Git checkout root; `fabric-gateway.conf`, `members-gated.conf`, `sites/`, `spaces/`, `dev/` |
| `/var/www/members-bitvocation` | Static site |
| `/opt/bitvocation/nginx` | `fabric-lookupd`, `members-stack.env`, `logs/` |
| `/opt/bitvocation/certrelay/target/release/fabric` | Fabric CLI for lookupd |
| `/etc/systemd/system/nginx.service` | Installed from `deploy/systemd/nginx.service` |
| `/etc/systemd/system/fabric-lookupd.service` | Installed from `deploy/systemd/fabric-lookupd.service` |

Binary must include **`--with-http_auth_request_module`** and **`--with-http_ssl_module`**:

```bash
/usr/local/nginx/sbin/nginx -V 2>&1 | grep -E 'auth_request|ssl'
```

Config layout (the checkout is the single source of truth; `/root/nginx.conf` is a symlink):

```
nginx/conf/
  root-nginx.conf          main config: globals, upstream, default servers, includes
  fabric-gateway.conf      sidecar auth_request plumbing (/auth/, /fabric/, /_auth_verify*)
  members-gated.conf       members/founders gated locations for the members site
  sites/*.conf             DNS vhosts (nostrops.space, trustedfilter.net)
  spaces/*.conf            Spaces-handle vhosts (members@bitvocation, extra@space, nostrops@space, retro@space)
  dev/                     local-only configs (not used on the server)
```

The distro unit (`/usr/lib/systemd/system/nginx.service`, `/usr/sbin/nginx`, `/etc/nginx`) is **not** used; our `/etc/systemd/system/nginx.service` overrides it.

---

## Deploy config changes from Mac

```bash
# local
git commit -am "..." && git push

ssh nginx 'cd /root/nginx && git pull --ff-only && \
  /usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root && \
  systemctl reload nginx'
```

Use `--ff-only`; never edit files under `/root/nginx/conf` directly on the server.

Site files: sync **`members-bitvocation`** to `/var/www/members-bitvocation`.

Binaries: see [docker-build-ubuntu-24.04.md](docker-build-ubuntu-24.04.md) → `scp objs/nginx`, `fabric-lookupd`, `fabric`.

---

## 1. Services (systemd, start order: fabric-lookupd → nginx)

```bash
systemctl status fabric-lookupd nginx --no-pager
systemctl start fabric-lookupd nginx
systemctl enable fabric-lookupd nginx
```

`nginx.service` runs:

```bash
/usr/local/nginx/sbin/nginx -t -q -c /root/nginx.conf -p /root     # ExecStartPre
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

and is ordered `After=fabric-lookupd.service`.

Environment for lookupd comes from `/opt/bitvocation/nginx/members-stack.env` (mode 600) plus:

- `BIND=127.0.0.1:8787`
- `FABRIC_BIN=/opt/bitvocation/certrelay/target/release/fabric`

Smoke test:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8787/auth/verify/members
# 401 = OK (not 404/502)
```

---

## 2. Smoke tests

```bash
curl -sI -H 'Host: bitvocation.timeintosats.com' http://127.0.0.1/    # expect 301 → HTTPS
curl -sI --resolve bitvocation.timeintosats.com:443:127.0.0.1 https://bitvocation.timeintosats.com/  # expect 200
curl -s -o /dev/null -w "%{http_code}\n" --resolve bitvocation.timeintosats.com:443:127.0.0.1 https://bitvocation.timeintosats.com/members-only.html  # expect 401
curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: nostrops@space' http://127.0.0.1/       # expect 200

`curl -H 'Host: ...' https://127.0.0.1/` no longer works for the vhost: with SNI
rejection an IP-address SNI/absent SNI is rejected during the handshake, so use
`--resolve` (or `--connect-to`) to send the right SNI.
```

Unknown SNI on 443 is rejected during the handshake (`ssl_reject_handshake on`), and
unknown Host on 80 returns `444`. `@space` / `void@space` test vhosts were removed.

---

## 3. Reload / restart / stop

```bash
systemctl reload nginx                 # graceful config reload (SIGHUP)
systemctl restart nginx                # full restart
systemctl stop nginx                   # graceful stop (KillSignal=SIGQUIT)
systemctl restart fabric-lookupd
```

Equivalent manual commands (same effect):

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s reload
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s quit
```

Do **not** use `kill -9` or `pkill nginx`; do not start an nginx or lookupd outside systemd while the units are active.

---

## 4. Logs

Config routes `error_log` to the `stderr` keyword (journal) and `access_log` via
syslog to `/dev/log` (journald, tag `nginx`), so all output goes to the journal:

```bash
journalctl -u nginx -n 100 --no-pager
journalctl -u fabric-lookupd -n 100 --no-pager
journalctl -u nginx -f
```

Dump effective config (read-only):

```bash
/usr/local/nginx/sbin/nginx -T -c /root/nginx.conf -p /root 2>&1 | less
```

---

## 5. Reinstalling unit files

Unit files are versioned in this repo at `deploy/systemd/`:

```bash
install -m 644 /root/nginx/deploy/systemd/fabric-lookupd.service /etc/systemd/system/
install -m 644 /root/nginx/deploy/systemd/nginx.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now fabric-lookupd nginx
```

---

## 6. Common issues

| Symptom | Fix |
|---------|-----|
| `host not found in upstream "fabric_lookup"` | Start with **`-c /root/nginx.conf`** (or `nginx/conf/root-nginx.conf`); ensure `upstream fabric_lookup` in `http {}` |
| `ssl` parameter requires ssl module | Rebuild nginx with `--with-http_ssl_module` |
| `unknown directive "http2"` | Remove `http2 on;` or rebuild with `--with-http_v2_module` |
| `auth request unexpected status: 404` | Restart lookupd with current binary; check `/auth/verify/members` |
| `nginx.service` restart loop: `bind() to 0.0.0.0:80 failed (98: Address already in use)` | A manually-started nginx (or the distro unit) still holds the port: `ps -o pid,cmd -C nginx`, then `nginx -s quit` or `systemctl stop nginx` |
| Port 8787 in use on `systemctl start fabric-lookupd` | Old `screen` lookupd still running: `screen -S fabric -X quit` |
