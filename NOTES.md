# Remote nginx (bitvocation)

Prefix `/root`, binary `/usr/local/nginx/sbin/nginx`, config `/root/nginx.conf`.
Pid file: `/root/nginx/logs/nginx.pid`.

## Start

Test config first:

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
```

Foreground (tmux/systemd):

```bash
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

Daemon:

```bash
/usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root
```

Start **fabric-lookupd** on `127.0.0.1:8787` before nginx.

## Screen (foreground)

Named sessions: `-S fabric` then `-S nginx`. Detach with `Ctrl-A d`; reattach with `screen -x fabric` / `screen -x nginx`. `screen -ls` lists sessions.

**1. fabric first**

```bash
screen -S fabric
```

Inside the session (foreground, not `nohup`):

```bash
cd /opt/bitvocation/nginx
set -a && source ./members-stack.env && set +a
export BIND=127.0.0.1:8787
export FABRIC_BIN=/opt/bitvocation/certrelay/target/release/fabric
exec /opt/bitvocation/nginx/fabric-lookupd/target/release/fabric-lookupd
```

Detach (`Ctrl-A d`), then confirm `127.0.0.1:8787` is listening.

**2. nginx second**

```bash
screen -S nginx
```

Inside the session:

```bash
/usr/local/nginx/sbin/nginx -t -c /root/nginx.conf -p /root
exec /usr/local/nginx/sbin/nginx -c /root/nginx.conf -p /root -g 'daemon off;'
```

## Stop (graceful)

```bash
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s quit
```

That sends `SIGQUIT`: workers finish in-flight requests, then the master exits. Works even when nginx was started with `daemon off;` (run it from another shell).

Fast stop (drops connections):

```bash
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s stop
```

Do **not** use `kill -9` or `pkill nginx`.

Confirm:

```bash
ps aux | grep '[n]ginx: master'
test -f /root/nginx/logs/nginx.pid && echo still-running || echo stopped
```

Listening ports (nginx 80/443, fabric-lookupd 8787):

```bash
lsof -n -i -P | grep LISTEN
```

## Reload

```bash
/usr/local/nginx/sbin/nginx -p /root -c /root/nginx.conf -s reload
```
