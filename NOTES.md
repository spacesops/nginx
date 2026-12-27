# Remote nginx (bitvocation)

Supervised by **systemd**. Prefix `/root`, binary `/usr/local/nginx/sbin/nginx`,
config `/root/nginx.conf` → symlink to `/root/nginx/conf/root-nginx.conf`
(git checkout at `/root/nginx` is the single source of truth).
Pid file: `/root/nginx/logs/nginx.pid`.

Units live in `deploy/systemd/` in the repo and are installed to `/etc/systemd/system/`:

- `fabric-lookupd.service` — sidecar on `127.0.0.1:8787` (env: `/opt/bitvocation/nginx/members-stack.env`)
- `nginx.service` — custom build, `-p /root -c /root/nginx.conf -g 'daemon off;'`

`nginx.service` starts after `fabric-lookupd.service`. The distro unit
(`/usr/lib/systemd/system/nginx.service`, `/usr/sbin/nginx`) is overridden and
must not be used.

## Status

```bash
systemctl status fabric-lookupd nginx --no-pager
systemctl is-active fabric-lookupd nginx
ps -o pid,lstart,cmd -C nginx
ss -ltnp | grep -E ':80 |:443 |:8787'
```

## Logs (journald)

Config sends `error_log` to `stderr` (journal) and `access_log` via syslog to
`/dev/log` (journald, tag `nginx`), so everything lands in the journal:

```bash
journalctl -u nginx -n 50 --no-pager
journalctl -u fabric-lookupd -n 50 --no-pager
journalctl -u nginx -f
```

## Config test / reload / restart

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
systemctl reload nginx            # or: /usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s reload
systemctl restart nginx
systemctl restart fabric-lookupd
```

## Deploy a config change (from Mac)

```bash
# local repo
git commit -am "..." && git push

ssh nginx 'cd /root/nginx && git pull --ff-only && \
  /usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root && \
  systemctl reload nginx'
```

## Install / update unit files

```bash
install -m 644 /root/nginx/deploy/systemd/nginx.service /etc/systemd/system/nginx.service
install -m 644 /root/nginx/deploy/systemd/fabric-lookupd.service /etc/systemd/system/fabric-lookupd.service
systemctl daemon-reload
systemctl enable --now fabric-lookupd nginx
```

## Stop (graceful)

```bash
systemctl stop nginx          # KillSignal=SIGQUIT, workers drain in-flight requests
```

Do **not** use `kill -9` or `pkill nginx`. The unit's `KillMode=mixed` +
`KillSignal=SIGQUIT` gives the graceful path.

## Manual foreground (debugging only)

Stop the units first, then run in the foreground so logs reach the terminal:

```bash
systemctl stop nginx
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

For fabric-lookupd, replicate the unit environment:

```bash
set -a && source /opt/bitvocation/nginx/members-stack.env && set +a
export BIND=127.0.0.1:8787 FABRIC_BIN=/opt/bitvocation/certrelay/target/release/fabric
exec /opt/bitvocation/nginx/fabric-lookupd/target/release/fabric-lookupd
```

The old `screen -S fabric` workflow is retired; do not start a second nginx or
lookupd while the units are running (port bind conflicts / duplicate workers).
