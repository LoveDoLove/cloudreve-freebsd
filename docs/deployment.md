# FreeBSD Deployment & Service Guide

This guide details how to deploy a pre-compiled Cloudreve FreeBSD release package (`cloudreve-freebsd-amd64.tar.gz`) on a FreeBSD server.

---

## 1. Prerequisites on FreeBSD

Ensure your FreeBSD system has necessary runtime dependencies:
- FreeBSD 14.1 or later (amd64)
- SQLite (or access to external MySQL/PostgreSQL databases)

---

## 2. Installation Steps

1. Download the latest release tarball from [GitHub Releases](https://github.com/LoveDoLove/cloudreve-freebsd/releases).
2. Extract the archive to your target installation directory (e.g., `/usr/local/cloudreve`):
   ```sh
   sudo mkdir -p /usr/local/cloudreve
   sudo tar -xzf cloudreve-freebsd-amd64.tar.gz -C /usr/local/cloudreve
   cd /usr/local/cloudreve
   ```
3. Ensure executable permissions on the binary:
   ```sh
   sudo chmod +x cloudreve
   ```

---

## 3. Running Cloudreve

### Manual Test Run
```sh
./cloudreve
```
Upon first startup, Cloudreve will generate an administrative account username and password. Note these down before closing or daemonizing the service.

---

## 4. Setting up a FreeBSD `rc.d` Service

To manage Cloudreve as a system service using FreeBSD's native `rc.d` framework:

1. Create a service script at `/usr/local/etc/rc.d/cloudreve`:
   ```sh
   sudo nano /usr/local/etc/rc.d/cloudreve
   ```
2. Add the following content:
   ```sh
   #!/bin/sh

   # PROVIDE: cloudreve
   # REQUIRE: LOGIN NETWORKING
   # KEYWORD: shutdown

   . /etc/rc.subr

   name="cloudreve"
   rcvar="cloudreve_enable"

   load_rc_config $name

   : ${cloudreve_enable:="NO"}
   : ${cloudreve_user:="root"}
   : ${cloudreve_dir:="/usr/local/cloudreve"}

   pidfile="/var/run/cloudreve.pid"
   command="/usr/sbin/daemon"
   command_args="-p ${pidfile} -u ${cloudreve_user} -d ${cloudreve_dir} ${cloudreve_dir}/cloudreve"

   run_rc_command "$1"
   ```
3. Make the script executable:
   ```sh
   sudo chmod +x /usr/local/etc/rc.d/cloudreve
   ```
4. Enable and start the service in `/etc/rc.conf`:
   ```sh
   sysrc cloudreve_enable="YES"
   sudo service cloudreve start
   ```
5. Check service status:
   ```sh
   sudo service cloudreve status
   ```

---

## 5. Reverse Proxy & SSL (Nginx / Caddy)

For production environments, place Cloudreve behind a reverse proxy (such as Nginx or Caddy) with TLS enabled to secure file transfers and administrative access.
