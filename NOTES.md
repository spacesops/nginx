# Remote nginx — operations & site configuration

VPS reached as `ssh nginx`. Everything is supervised by **systemd**; the git
checkout at `/root/nginx` is the single source of truth for config.

| Item | Value |
|------|-------|
| Binary | `/usr/local/nginx/sbin/nginx` — nginx **1.31.12**, built with `--with-http_auth_request_module --with-http_ssl_module` |
| Prefix | `/root` |
| Main config | `/root/nginx.conf` → symlink to `nginx/conf/root-nginx.conf` |
| Pid file | `/root/nginx/logs/nginx.pid` (relative to prefix) |
| Units | `nginx.service`, `fabric-lookupd.service` (sources in `deploy/systemd/`) |
| Sidecar | `fabric-lookupd` on `127.0.0.1:8787`, env `/opt/bitvocation/nginx/members-stack.env` |
| Static roots | `/var/www/<site>` |
| ACME webroot | `/var/www/acme` (served by the members vhost's port-80 ACME location) |
| Certs | `/etc/letsencrypt/live/bitvocation.timeintosats.com/` — webroot authenticator, expires 2027-02-11; see Certificates |

`nginx.service` starts `After=fabric-lookupd.service` and runs:

```bash
/usr/local/nginx/sbin/nginx -t -q -c /root/nginx.conf -p /root     # ExecStartPre
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

The distro nginx packages (`nginx`, `nginx-common`) and the certbot nginx
plugin (`python3-certbot-nginx`) are purged: there is no `/usr/sbin/nginx`,
no `/etc/nginx`, and no distro unit. `nginx` on this box means only
`/usr/local/nginx/sbin/nginx` and `nginx.service`. Never run a second nginx or
lookupd outside systemd, and never `kill -9` / `pkill nginx`.

Binaries kept in `/usr/local/nginx/sbin/`: `nginx` (1.31.12) and
`nginx.bak-1.31.5` (previous working build).

---

## Starting nginx

fabric-lookupd first, nginx second (systemd enforces this ordering anyway):

```bash
# 1. sidecar
systemctl start fabric-lookupd
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8787/auth/verify/members   # 401 = OK

# 2. validate, then start nginx
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
systemctl start nginx

# 3. confirm
systemctl is-active fabric-lookupd nginx
ps -o pid,ppid,lstart,cmd -C nginx
ss -ltnp | grep -E ':80 |:443 |:8787'
```

Both units are `enabled`, so a reboot brings them up automatically.

### First-time / fresh-server bootstrap

```bash
cd /root/nginx
git pull --ff-only
ln -sfn nginx/conf/root-nginx.conf /root/nginx.conf
install -m 644 deploy/systemd/fabric-lookupd.service /etc/systemd/system/
install -m 644 deploy/systemd/nginx.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now fabric-lookupd nginx
```

### Reload / restart / stop

```bash
systemctl reload nginx             # graceful config reload (SIGHUP to master)
systemctl restart nginx            # full restart
systemctl stop nginx               # graceful drain (KillSignal=SIGQUIT)
systemctl restart fabric-lookupd
```

Equivalent manual reload/stop (same pid file):

```bash
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s reload
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s quit
# avoid -s stop / -s quit while the unit is running if you can use systemctl
```

### Foreground debugging (only after stopping the unit)

```bash
systemctl stop nginx
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

---

## Logs (journald)

Config writes `error_log` via the `stderr` keyword and `access_log` via syslog
to `/dev/log` (tag `nginx`), because under systemd `/dev/stderr` and
`/dev/stdout` are journal sockets that nginx cannot reopen by path. Do not put
`/dev/stderr` back into the config.

```bash
journalctl -u nginx -n 100 --no-pager
journalctl -u fabric-lookupd -n 100 --no-pager
journalctl -u nginx -f
journalctl -t nginx -n 20 --no-pager     # access log lines
journalctl --disk-usage                  # journal is capped at 200M
```

Persistent journal size is capped at 200 MB by
`/etc/systemd/journald.conf.d/99-size.conf` (`SystemMaxUse=200M`). If the
disk fills up elsewhere, `journalctl --vacuum-size=100M` is safe.

---

## Configuration layout

```
/root/nginx/conf/
  root-nginx.conf        main config: worker/events/http globals, upstream fabric_lookup,
                         default :80 server (return 444) and default :443 server
                         (ssl_reject_handshake on), then:
                           include nginx/conf/sites/*.conf;
                           include nginx/conf/spaces/*.conf;
  mime.types             (upstream)
  fabric-gateway.conf    generic auth_request plumbing: /_auth_verify* + /auth/ + /fabric/
  members-gated.conf     members/founders-gated locations + @*_forbidden pages (members site)
  sites/*.conf           DNS-only virtual hosts
  spaces/*.conf          Spaces-handle-only virtual hosts
  dev/members-bitvocation.conf   local-only dev config, never loaded on the server
  nginx.conf             stock upstream sample, unused
```

New vhost files are picked up automatically by the two `include` globs; you
never edit `root-nginx.conf` to add a site (unless you need a new global
upstream or default server behaviour).

Two defaults apply to every request:

- Unknown `Host` on port 80 → `return 444` (connection closed, no response).
- Unknown SNI name on port 443 → `ssl_reject_handshake on` (TLS alert during
  handshake). Every HTTPS site must therefore have its own `server` block with
  `listen 443 ssl;` plus a matching `server_name` and certificate.

Spaces hostnames (`something@space`) work because this fork's
`ngx_http_validate_host()` accepts `@` in `Host` (see
`src/http/ngx_http_request.c`). Wildcards like `*.foo@space` are allowed too.

---

## Configuring a DNS-only site

Put a file in **`conf/sites/<dns-name>.conf`**. No changes to
`root-nginx.conf`. Filename is convention only; `server_name` decides routing.

### Static site (HTTP)

```nginx
# conf/sites/example.com.conf
server {
    listen       80;
    server_name  example.com www.example.com;

    root   /var/www/example.com;
    index  index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Create `/var/www/example.com/index.html`, point DNS `A`/`AAAA` at the VPS,
then reload (`nginx -t` + `systemctl reload nginx`). Test:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: example.com' http://127.0.0.1/
```

Wildcard DNS subdomains use the same modifier as the proxy vhost:
`server_name example.com *.example.com;`.

### Reverse proxy to a local app (HTTP)

```nginx
# conf/sites/app.example.com.conf
server {
    listen       80;
    server_name  app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
```

Existing examples: `conf/sites/nostrops.space.conf` (static),
`conf/sites/trustedfilter.net.conf` (proxy + wildcard).

### Adding HTTPS to a DNS site

Do it in this order — the certificate must exist before a `listen 443 ssl`
block can pass `nginx -t`, and certbot's webroot challenge must already be
served over HTTP on port 80.

**1.** Add a port-80 server block that serves the ACME webroot and redirects
everything else (route the DNS record to this server first):

```nginx
server {
    listen       80;
    server_name  example.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/acme;
        default_type "text/plain";
    }
    location / {
        return 301 https://$host$request_uri;
    }
}
```

**2.** Create the webroot, reload nginx if you changed the block, then request
the certificate:

```bash
mkdir -p /var/www/acme
systemctl reload nginx
certbot certonly --webroot -w /var/www/acme -d example.com
```

**3.** Add the TLS server block to the same file (model:
`conf/spaces/members@bitvocation.conf`), test and reload:

```nginx
server {
    listen       443 ssl;
    server_name  example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root   /var/www/example.com;
    index  index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root && systemctl reload nginx
```

HTTPS smoke test on the box must send the real SNI (because of
`ssl_reject_handshake` — `curl -H 'Host: …' https://127.0.0.1/` no longer works):

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  --resolve example.com:443:127.0.0.1 https://example.com/
```

---

## Configuring a Spaces-only site

Put a file in **`conf/spaces/<label>@<space>.conf`**. Handle routing needs no
DNS record and no certificate unless you also want HTTPS (see below).

### Static site

```nginx
# conf/spaces/example@space.conf
server {
    listen       80;
    server_name  example@space;

    root   /var/www/example-space;
    index  index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Create `/var/www/example-space/`, reload, then test:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: example@space' http://127.0.0.1/
```

### Subhandles

To serve `sub.example@space` from the same vhost:

```nginx
server_name  example@space *.example@space;
```

(Existing example: `conf/spaces/extra@space.conf` uses
`extra@space *.extra@space` and reverse-proxies to `127.0.0.1:3000`.)

### Proxy to a local app

Same as the DNS proxy example above, but with a handle in `server_name`:

```nginx
server {
    listen       80;
    server_name  app@space;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
```

Existing static examples: `conf/spaces/nostrops@space.conf`,
`conf/spaces/retro@space.conf`.

**HTTPS and handles:** public CA certificates can only contain DNS names, not
`handle@space` (an `@` is not a valid DNS SAN). Do not put the handle in
`server_name` of a `listen 443 ssl` block expecting a verified certificate —
for TLS either terminate on a DNS name or use the handle over HTTP. The
members site includes the handle in `server_name` on 443 only so requests whose
SNI is the DNS name still route; clients must use the DNS name for verified TLS.

---

## Certificates (ACME)

- Live cert: `/etc/letsencrypt/live/bitvocation.timeintosats.com/`, SAN
  `bitvocation.timeintosats.com`, valid until **2027-02-11**.
- `certbot.timer` runs `certbot renew` twice daily; certbot renews when fewer
  than 30 days remain (from about **2027-01-12**). By default `certbot renew`
  sleeps a random delay of up to ~8 minutes (fine for the timer, but pass
  `--no-random-sleep-on-renew` when testing interactively).
- Renewal profile (`/etc/letsencrypt/renewal/bitvocation.timeintosats.com.conf`):
  `authenticator = webroot`, `webroot_path = /var/www/acme`, and **no
  installer** — the old distro `nginx` plugin has been removed so renewal never
  touches `/etc/nginx` or `/run/nginx.pid`. The plugin package
  (`python3-certbot-nginx`) is purged too, so only `standalone` and `webroot`
  are available.
- Webroot `/var/www/acme` is served on port 80 by the members vhost:
  `location ^~ /.well-known/acme-challenge/ { root /var/www/acme; … }`.
  To re-verify the challenge path, drop a file in
  `/var/www/acme/.well-known/acme-challenge/` and curl it with
  `-H 'Host: bitvocation.timeintosats.com' http://127.0.0.1/…`.
- Deploy hook `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` runs
  `systemctl reload nginx` after a successful renewal (verified from a systemd
  unit context). Note certbot **skips deploy hooks during `--dry-run`**; test
  the hook by running it directly if changed.
- `certbot renew --dry-run --no-random-sleep-on-renew` verified passing on
  2026-12-27 (Authenticator webroot, Installer None). Re-run it after changing
  the vhost or renewal profile:

  ```bash
  certbot renew --dry-run --no-random-sleep-on-renew
  ```

- Pre-migration backup of the old renewal profile (had `authenticator = nginx`
  / `installer = nginx`): `/root/letsencrypt-renewal.conf.bak-2026-12-27`.
  Safe to delete once the first real renewal has succeeded.
- For a **new** DNS name: make sure its port-80 server block serves
  `/.well-known/acme-challenge/` from `/var/www/acme`, reload, then run
  `certbot certonly --webroot -w /var/www/acme -d <name>`. Do **not** use
  `-a nginx` (that plugin is not installed and drove the now-purged distro
  nginx).

---

## Configuring a site that is both DNS and Spaces

Use **one file** with both names in the same `server_name` list — that is the
"both" pattern, and the members site (`conf/spaces/members@bitvocation.conf`)
is the working template:

```nginx
# conf/spaces/mysite@space.conf
# Spaces handle mysite@space + DNS name mysite.example.com
server {
    listen       80;
    server_name  mysite@space mysite.example.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/acme;
        default_type "text/plain";
    }
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen       443 ssl;
    server_name  mysite@space mysite.example.com;

    ssl_certificate     /etc/letsencrypt/live/mysite.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mysite.example.com/privkey.pem;

    root   /var/www/mysite;
    index  index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Notes:

- The file can live in `conf/sites/` or `conf/spaces/` (both are globbed); the
  convention is `conf/spaces/` for "both" sites because the handle is the
  primary identity, and it keeps the file next to the Spaces gateway includes.
- The certificate is issued for the **DNS name** only
  (`certbot certonly --webroot -w /var/www/acme -d mysite.example.com`).
- Testing on the box:

  ```bash
  # handle over HTTP
  curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: mysite@space' http://127.0.0.1/
  # DNS name over HTTPS (real SNI required)
  curl -s -o /dev/null -w "%{http_code}\n" \
    --resolve mysite.example.com:443:127.0.0.1 https://mysite.example.com/
  ```

### Members-only gating (optional, uses fabric-lookupd)

For a site that should require a verified Spaces handle (members/founders
tiers), include the two shared fragments inside the `server { }` block and
declare the 401/403 error page:

```nginx
error_page 401 = @member_forbidden;
error_page 403 = @member_forbidden;

include nginx/conf/fabric-gateway.conf;   # /_auth_verify*, /auth/, /fabric/
include nginx/conf/members-gated.conf;    # gated locations + @*_forbidden pages
```

`fabric-gateway.conf` expects `upstream fabric_lookup { server 127.0.0.1:8787; }`
(defined in `root-nginx.conf`) and the sidecar running. `members-gated.conf`
currently hard-codes the members-bitvocation gated paths (`/js/site.js`,
`/members-only.html`, `/js/members-only.js`, `/founders-only.html`,
`/js/founders-only.js`); for another site add its own locations using the same
`auth_request /_auth_verify` (base), `/_auth_verify_members`, or
`/_auth_verify_founders` pattern.

---

## Current vhosts on the server

| File | Names | Type |
|------|-------|------|
| `conf/spaces/members@bitvocation.conf` | `members@bitvocation`, `bitvocation.timeintosats.com` | both, HTTPS + gated members site |
| `conf/spaces/extra@space.conf` | `extra@space`, `*.extra@space` | Spaces, proxy → :3000 |
| `conf/spaces/nostrops@space.conf` | `nostrops@space` | Spaces, static `/var/www/nostrops-space` |
| `conf/spaces/retro@space.conf` | `retro@space` | Spaces, static `/var/www/retro-space` |
| `conf/sites/nostrops.space.conf` | `nostrops.space` | DNS, static `/var/www/nostrops-space` |
| `conf/sites/trustedfilter.net.conf` | `trustedfilter.net`, `*.trustedfilter.net` | DNS, proxy → :3000 |

The old `@space` and `void@space` test vhosts were removed.

---

## Deploying a change from the Mac

Never edit files under `/root/nginx/conf` directly on the server — edit in the
local repo, commit, push, then pull on the box:

```bash
# local repo
git commit -am "…" && git push

ssh nginx 'cd /root/nginx && git pull --ff-only && \
  /usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root && \
  systemctl reload nginx'
```

If `nginx -t` fails, the reload does not happen and the old config keeps
serving; fix the repo and pull again. Site content (`/var/www/...`) is synced
separately (e.g. `rsync`/`scp` of the site directory).

Rebuild nginx binaries only via `docs/deployment/` instructions; after
replacing `/usr/local/nginx/sbin/nginx`, do `systemctl restart nginx` (a reload
keeps the old binary image).

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `nginx: [emerg] open() "/dev/stderr" failed (6: No such device or address)` | `/dev/stderr` re-added to config. Use `error_log stderr info;`; under systemd `/dev/stderr` is a socket that cannot be reopened. |
| `bind() to 0.0.0.0:80 failed (98: Address already in use)` | A stray nginx (manual start) holds the port. `ps -o pid,cmd -C nginx`; graceful `nginx -s quit`; `systemctl start nginx`. |
| `host not found in upstream "fabric_lookup"` | Started nginx without `-c /root/nginx.conf`; or `upstream fabric_lookup` missing from `root-nginx.conf`. |
| `the "ssl" parameter requires ngx_http_ssl_module` | Binary lacks SSL support: rebuild with `--with-http_ssl_module` (the installed 1.31.12 has it). |
| Port 8787 already in use when starting lookupd | Another lookupd is running: `pgrep -af release/fabric-lookupd`; stop it, then `systemctl restart fabric-lookupd`. |
| `/auth/verify/members` returns 404/502 | lookupd not running or stale binary; `systemctl status fabric-lookupd`, `journalctl -u fabric-lookupd -n 50`. |
| `auth request unexpected status` in nginx log | lookupd unreachable or route missing; verify `127.0.0.1:8787/auth/verify*` returns 401/200. |
| Unknown host returns nothing / TLS handshake aborts | Expected: unknown Host on 80 is `return 444`; unknown SNI on 443 is `ssl_reject_handshake`. Add or fix the vhost's `server_name`. |
| Config test fails after pulling | Check the exact `nginx -t` output; running config is untouched until reload. Common cause: missing cert file for a new `listen 443 ssl` block. |
| HTTPS probe by IP (`curl -k -H 'Host: …' https://127.0.0.1/`) fails | SNI rejection; use `curl --resolve <name>:443:127.0.0.1 https://<name>/`. |

Useful commands:

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
/usr/local/nginx/sbin/nginx -T -c /root/nginx.conf -p /root 2>&1 | less
/usr/local/nginx/sbin/nginx -V 2>&1 | head -2      # version + configure args
systemd-analyze verify /etc/systemd/system/nginx.service /etc/systemd/system/fabric-lookupd.service
journalctl -u nginx -n 100 --no-pager
```
