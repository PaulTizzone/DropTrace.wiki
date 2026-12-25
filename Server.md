The server edition is the CLI installed as a service, with [alerts](Alerts) to your phone or email and, here, its read-only web page turned on (`WEB_PORT`), over HTTPS. It sits on its own small server (a Proxmox container, a VM, a Raspberry Pi or any Linux machine) and runs all the time. Instead of reading log files, you open the server's address in any browser: a dashboard with graphs, every dropout with a verdict on **where** it happened, and one-click downloads of a PDF report, the logs or a ZIP of everything.

It's one program with no dependencies (no `ping`, `traceroute` or libraries), so the same file runs on any distro. It's also a [Docker image](Docker). On Windows, the MSI with `WEB_PORT=443` does the same (see [Windows: installer options](Windows#installer-options)).

## Install

**Prerequisites:** a Linux machine with root, `sh`, `curl` or `wget`, and `openssl` and `sha256sum` (or busybox) to check the download. Most distros have them; if not:

| Distro | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install curl coreutils openssl` |
| Fedora, RHEL | `sudo dnf install curl coreutils openssl` |
| Arch, CachyOS | `sudo pacman -S --needed curl coreutils openssl` |
| Alpine | `apk add curl openssl` (busybox checks the checksums) |

As root, on the server:

```bash
curl -fsSL https://raw.githubusercontent.com/PaulTizzone/droptrace/main/install.sh | sudo sh -s -- --server
```

Near the end it asks for the page's login: a user name, then the password twice without showing it (only its hash is saved; see [Security](#security)). Press Enter at the user name to skip it; the page then stays off until you set one with:

```bash
sudo droptrace web-password --user paul
```

It doesn't ask when a login is already set (a reinstall or update) or when there's no one at a terminal (RMM, cloud-init, Ansible, `ssh` without `-t`; on Windows, also when its input is redirected): set it with `web-password` afterwards. Then open **`https://<server's IP>/`**. The firewall is left alone unless you add `--firewall` (see [Firewall](#firewall)): open the page's ports yourself, or let DropTrace do it in firewalld or ufw. Your browser warns about the certificate the first time, because it's self-signed (made by the server for itself): see [HTTPS](#https). It's running (the monitor records whether or not the page is up), and it starts by itself at boot.

**Plain HTTP instead** (simpler, nothing to accept in the browser, but logins and pages cross your network readable): `--http` in place of `--server`, then open `http://<server's IP>/`.

The installer downloads the right program for the CPU (amd64, arm64, armv7, armv6, 386 or riscv64), checks the release's `SHA256SUMS` is signed with DropTrace's release key and the program matches it (and stops if it can't: the signature check needs `openssl`, which Alpine lacks until `apk add openssl`; `--no-verify` skips both checks, not recommended), copies it to `/usr/local/bin/droptrace` and sets it up as a service. Run it again at any time to update.

**A particular version** instead of the latest: add `--version 0.4.0` (only the X.Y.Z counts, so that finds v0.4.0-beta). An older version than the one installed is installed over it, with a warning ([an earlier version](Updating-and-Uninstalling#an-earlier-version)).

**With your own settings straight away** (anything from [Configuration](Configuration)):

```bash
curl -fsSL https://raw.githubusercontent.com/PaulTizzone/droptrace/main/install.sh | sudo sh -s -- --server WEB_PORT=8443 WEB_REDIRECT_PORT=8080 "TARGETS=1.1.1.1 Cloudflare, 8.8.8.8 Google"
```

**From source** (needs [Go](https://go.dev/dl/) 1.22 or newer, only on the machine you build on):

```bash
git clone https://github.com/PaulTizzone/droptrace.git
cd droptrace && sudo ./install.sh --from-source --server
```

**Without the installer:** download `droptrace-linux-<cpu>` from the [latest release](https://github.com/PaulTizzone/droptrace/releases/latest), then `chmod +x` it and run `sudo ./droptrace-linux-amd64 install --server` (the same thing the installer does).

### Firewall

DropTrace leaves the firewall alone unless asked. With `--firewall` at install (or `WEB_FIREWALL=on`) and the web page on, `install`, `set`, `profile use` and the desktop app's Settings open its ports (`WEB_PORT`, and `WEB_REDIRECT_PORT` with HTTPS) in **firewalld** when it's running, or **ufw** when it's active, and move them when they change; `uninstall` closes them. DropTrace lists the ports it opened in `/etc/droptrace/firewall` and only ever closes those, so a port that was already open stays open. With only **nftables** or **iptables** (no firewalld or ufw), DropTrace changes nothing but prints the exact commands to run: the rule for the input chain it found, and how to keep it after a restart on that system (`/etc/nftables.conf`, `netfilter-persistent save`, `/etc/sysconfig/iptables` and so on).

Without it (or after `set WEB_FIREWALL=off`, which closes what DropTrace opened), open the ports by hand, e.g. `sudo firewall-cmd --permanent --add-service=https --add-service=http && sudo firewall-cmd --reload`, or `sudo ufw allow 443/tcp && sudo ufw allow 80/tcp`.

## What it checks

Every `PING_EVERY` seconds (1 by default) it pings:

- **Several internet targets** (Google, Cloudflare and Quad9 by default). A dropout is only declared when **all** of them stop answering at once, so one provider having a bad moment can't look like your connection failing.
- **Your router**, so a fault in your home network can be told apart from an internet fault.
- **Your LAN addresses**, if you list any in `LAN_ADDRESSES`: devices on your side a traceroute never shows, such as a bridged modem ([Configuration](Configuration#settings)).
- **The first hops of the route**, found automatically by traceroute: by default up to the first ISP hop (the first public or CGNAT address) and one more (`HOP_COUNT="auto"`, at most 6). This is how a dropout is placed between your router and the ISP, or inside the ISP's network.

And on top of that:

- **Traceroutes** every 5 minutes, at the start of every dropout and when it ends. It logs when the route changes.
- **DNS lookups** every 30 seconds, through your normal DNS server and through public ones.
- **TCP connections** every 30 seconds, which show whether real traffic works when pings don't (some networks deprioritise pings).
- **Your public IP** every 5 minutes. A new public IP can mean the connection to the ISP was set up again, even if pings barely blipped (the ISP reassigning it, or a VPN or backup connection, changes it too).
- **IPv6**, automatically, if the machine has a public IPv6 address.
- **Degraded connections**: periods of high packet loss, latency or jitter (the quality [event rules](Configuration#event-rules)), even when the connection never fully drops.
- **CGNAT**: when the public IP is first seen or changes, it traces the route to it. If the public IP answers before any ISP address, it's on your own equipment (no CGNAT); if the trace goes into the ISP first, it appears not to be (CGNAT, a VPN on the machine, or a proxy in front of the public IP service). An ISP router numbered in 100.64.0.0/10 isn't treated as CGNAT by itself: ISPs use that range inside their networks for customers with public IPs too. Needs raw ICMP, so not in user mode.
- **The network adapter carrying the internet** (Windows and Linux), each part with a setting that's on by default:
  - **Its traffic** (`TRAFFIC`): every 10 seconds, the average in and out and the busiest second, from the adapter's own counters. It's all of this computer's traffic through the adapter (DropTrace's own included), never other devices on the network. Each dropout's evidence shows the 10 seconds before it, so "the line dropped while the computer was idle" and "it dropped in the middle of a big upload" are told apart.
  - **Its health** (`ADAPTER_HEALTH`): a wired network card's link speed at the start and when it changes (Linux also says the duplex: a link that fell back to 100 Mbps half duplex is worth knowing about), and its receive and send errors, checked each minute and written when there were any (Linux also counts the CRC errors, frames damaged on the cable). On Linux, the kernel counts every time the link goes down or up; when the count moves by more than the 3-second check saw, the link dropped and came back in between, and that's logged as `link dropped N times between checks`. A dropout during one gets the **Local network** verdict, as when the adapter goes down. Errors and speed changes are shown beside a dropout, as what was measured, and don't change its verdict. Virtual adapters (in a container, a VM's bridge) have no link speed, and Windows doesn't count CRC errors or link changes on their own.
  - **Its addresses** (`ADDRESS_CHANGES`): its IPv4 addresses, and the /64 prefixes of its global IPv6 addresses (the part the ISP hands out; temporary addresses share it, so they aren't logged one by one), at the start and on each change. A change has to hold for two checks in a row, so an adapter coming up with no address for a moment isn't one. A new IPv6 prefix, like a new public IP, can mean the connection to the ISP was set up again.
- **Its own health**: it logs when it starts and stops, so a gap in the data isn't mistaken for uptime, and warns if the clock isn't synced.

The desktop apps check exactly the same things (they're the same program).

### Where did it break?

Each dropout gets a verdict on where the pings stopped, from what was still answering while every internet target was silent:

| Verdict | What it means |
|---|---|
| **Local network** | Your router stopped answering too, or one of your `LAN_ADDRESSES` did while the router answered, or a device past it with a private address before the ISP's first public or CGNAT-range address did (an ISP modem or a second router in a double-NAT setup), or (on Windows and Linux) this computer's Wi-Fi or adapter went down, or (Linux) its link dropped between checks. |
| **Router to ISP** | Everything on your side kept answering, but the ISP's first hop (the first public or CGNAT-range address) didn't. |
| **Inside the ISP or beyond** | Your side and the ISP's first hops kept answering, but nothing further did. Private addresses after the ISP's first hop are the ISP's routers. |
| **Past your network** | Your side kept answering, but no ISP hop was answering pings beforehand (some ISPs' routers ignore pings), none was being pinged yet, or hop monitoring is off, so it can't be narrowed down to the line or inside the ISP. The verdict says which. |
| **Pings only** | Pings failed but most of the TCP connection checks still worked. During a dropout these run every 2 seconds. |

Each verdict comes with its **evidence**, the numbers it's based on: how many pings the router and each hop answered during the dropout (e.g. `router 192.168.1.1 8/8, hop 3 100.66.12.1 0/8, internet targets 0/24, TCP 0/4 worked`). It's in the dashboard, the PDF and the CSVs, so an ISP technician can check it. A verdict says where the pings stopped; a router answering pings shows it's up, not that traffic passes through it.

Each probe's pings are separate packets, and routers answer pings to themselves at low priority, so random packet loss can make one hop look down while traffic still passed it. The verdict says so when it might have: when the hop that placed the dropout answered some of its pings, or a hop further along kept answering while an earlier one didn't. Read those as possible packet loss, not an outage at that hop.

Your `LAN_ADDRESSES` sit on your side, after the router and before any private hops (a traceroute doesn't show where they are). So with a modem listed, "the modem kept answering, but the ISP's first hop didn't" is **Router to ISP**, naming the modem as the last device on your side; the modem going quiet while the router answers is **Local network**. When an ISP hop kept answering while a LAN address didn't, the verdict says it could be packet loss or the device limiting pings rather than an outage there.

Hops that never answer pings (many ISP routers ignore them) are left out of the verdict, so they can't cause a false result. "Answering reliably" means at least 30 pings in the 10 minutes before the dropout, 80% of them answered. That history carries over a restart of the monitor (every settings change and update restarts it), since the network hasn't changed; only pings that really were in those 10 minutes count. When the router or a hop was pinged fewer than 30 times (the monitor had only just started for the first time, or had been off), the evidence says "too few to judge", not that it wasn't answering. A hop whose address changes between traceroutes (load-balanced routers) keeps its history; a new router address starts fresh.

A TCP outage ends at the first TCP check that works, including the checks every 2 seconds during a dropout, at the moment its connection opened (a check that starts just before the connection's back can take a few seconds to connect), and DNS is checked once as soon as a dropout ends, so neither outage (nor the incident it's part of) lasts longer than it was measured to.

## The web page

HTTPS on port 443 unless you chose another (`WEB_PORT`), with plain HTTP on port 80 sending browsers on to it (`WEB_REDIRECT_PORT`, `0` to turn it off), and a login (below). It loads nothing from outside, so it works during a dropout. What's on it, and the downloads: [Dashboard, exports and alerts](Dashboard-and-Exports).

Settings also change in `/etc/droptrace/` (or with `sudo droptrace set KEY=value`), then `sudo droptrace restart`.

## Settings from the web page

Signed in, the page has the desktop app's **Settings** and **Profiles**, and runs the **speed test** and **Re-measure**, while `WEB_SETTINGS` is on (the default). Anyone with the login can then change how DropTrace monitors, so **treat the login like an administrator's password**. `sudo droptrace set WEB_SETTINGS=off` makes the page read-only again (MSI: `WEB_SETTINGS=off`).

**How a save works.** The service never writes the settings itself. It checks the changes as the desktop app does, then leaves a request (which profile, which settings, who and from where; never a file path) in `/var/lib/droptrace/web-settings/in/`. systemd notices it (`droptrace-settings.path`) and starts `droptrace-settings.service`, which runs `droptrace apply-web-settings` as root, checks the request again from scratch, saves it, answers, and restarts the service. The page waits and reloads once the service is back. On Windows the helper is the `droptrace-settings` service, started by the main service when a request arrives.

**What holds the helper in.** It trusts nothing from the service, which is the part facing the network:

- It reads only plain files the service's account made, with no other name, under 64 KiB, under two minutes old, and named for their own random ID.
- It checks `WEB_SETTINGS`, the login and every limit below again, against the files as they are now, and writes only the files it works out itself.
- systemd confines it: it can write only `/etc/droptrace`, `/var/log/droptrace` and `/var/lib/droptrace` (the rest of the system is read-only to it), has no network, can't make setuid or setgid files, and keeps only the capabilities for changing owners and permissions. `systemd-analyze security droptrace-settings.service` rates it 1.5. In an LXC container systemd can't apply `IPAddressDeny`; `PrivateNetwork` still cuts it off.
- On Windows it runs as LocalSystem with a write-restricted token (`SERVICE_SID_TYPE_RESTRICTED`): it can write only where `NT SERVICE\droptrace-settings` is allowed, which is DropTrace's own folders. Windows Firewall refuses that token, so the helper never touches the firewall rule.

**What only the machine itself can change:** `WEB_SETTINGS`; HTTPS, the ports and the firewall rule (`WEB_TLS`, `WEB_PORT`, `WEB_REDIRECT_PORT`, `WEB_FIREWALL`); turning the login off (`WEB_NO_LOGIN`); your own certificate (`WEB_CERT`, `WEB_KEY`); a pasted password hash (type the password instead); and a log folder anywhere but directly inside `/var/log/droptrace` (`C:\ProgramData\DropTrace\logs` on Windows), named with letters, numbers, `-` and `_`. Those show greyed out, with the command to use. Secrets (the password, an alert channel's URL, token or password) are never shown, and change only over HTTPS.

**Profiles:** make one, monitor one, rename one (not the one being monitored, unless it's an automatic one), delete one, turn [switching automatically](Configuration#switching-automatically) on or off, and name a new network's profile or add it to another. Deleting from the page never deletes its logs (they're evidence: `sudo droptrace profile delete NAME --logs` on the machine). The page won't monitor a profile whose own web page is off, has `WEB_SETTINGS` off or has no login: once the service restarted on it, the page would be gone or read-only, with no way back from it (#87). It says so and gives the command for the machine (`sudo droptrace profile use NAME`). So a profile made on the page with **The standard settings, with this web page's** gets the monitored profile's web page settings and login (those not at their defaults: port, HTTPS, redirect port, address, firewall rule, user name and password hash, lockout, trusted proxies, your own certificate), saved as any save from the page is. A profile copied from another keeps that one's settings as they are. The page always shows the profile being monitored; showing another, Import… and Remember (the wrong-network banner) stay in the desktop app.

**Not on the web page:** cleanup, stopping or starting the service, installing updates (the update banner shows the commands), the Welcome wizard, and opening files or folders.

**Requests:** while saving is on, the page takes `POST`s only on its own routes, and only from itself: each needs the `X-DropTrace: 1` header and a JSON body (which another site can't send without asking the browser first, and the page never agrees), a matching `Origin` and `Sec-Fetch-Site` when the browser sends them, and at most 64 KiB.

**Auditing:** each save goes in the service's log (`Settings changed: …`), and the next start's `SETTINGS CHANGED` line in `.system.log` says `saved from the web page by USER from ADDRESS`. A profile change goes in the monitored profile's `.system.log` straight away, as a `PROFILES` line with the same user and address (for Monitor, just before the service restarts on the other profile, whose own log starts with `MONITOR STARTED … profile NAME`). A `LOG_DIR` change is in both the old and the new folder's `.system.log`.

**Where it can't save:** in Docker (settings come from `docker-compose.yml`), with OpenRC, runit or SysV (no systemd to confine the helper), or without a login. The page then stays read-only, and its footer says why.

## HTTPS

With `WEB_TLS="on"` (the default) the page is served over HTTPS. Unless you give your own certificate, the server makes a **self-signed** one when it's installed: for its hostname (and `.local` / `.lan`) and the addresses it has then, valid for 10 years, kept in `/etc/droptrace/` (`web-cert.pem`, and `web-key.pem`, readable only by root and the service). Browsers can't vouch for a self-signed certificate, so they warn once: check the fingerprint matches `droptrace cert show`, then accept it.

- `droptrace cert show` prints the certificate's names, expiry and SHA-256 fingerprint. `sudo droptrace cert renew` makes a new one (after the server's address or name changes), then `sudo droptrace restart`; browsers warn once more. It never renews by itself.
- **Your own certificate** (from your own CA, Let's Encrypt, or your reverse proxy's): set `WEB_CERT` and `WEB_KEY` to its PEM files, readable by the service, and restart.
- **Behind a reverse proxy** (HAProxy, nginx, Caddy): point it at `https://<server>:443` (allowing the self-signed certificate, e.g. HAProxy's `ssl verify none`), or turn `WEB_TLS` off and keep the page on `127.0.0.1` (`WEB_BIND`) with the proxy on the same machine. Set `WEB_TRUSTED_PROXY` to the proxy's address so the login lockout sees each visitor, not the proxy.
- **Plain HTTP**: `sudo droptrace set WEB_TLS=off WEB_PORT=80`, or install with `--http`.
- Prometheus scraping a self-signed page needs `scheme: https` and `tls_config: { insecure_skip_verify: true }`.

## Security

**The page needs a login.** With `WEB_PORT` set but no `WEB_USER` and password, the page doesn't start (the monitor keeps recording, and `droptrace check` and the system log (`.system.log`) say why), because it would show anyone who can reach it your connection history, public IP and network layout, and let them download the logs.

Set both with `sudo droptrace web-password --user paul`: it asks for the password without showing it, so it's never on a command line. Later, `droptrace web-password` alone changes the password. `WEB_USER` can also be set on its own first (`droptrace set WEB_USER=paul`, or at install); the page stays off until the password is set too. In Docker, `DT_WEB_USER` and `DT_WEB_PASSWORD`: see [Docker](Docker#docker-compose-recommended). The page's sign-in page then asks for them, and the reports include your service details (`report.conf`: name, ISP, service number).

To serve it without a login anyway (say, on a network only you use), set `WEB_NO_LOGIN="yes"`. The reports then leave your service details out. Only a salted hash of the password is kept (`WEB_PASSWORD_HASH`, PBKDF2-SHA256), in `secrets.conf`, which only root and the service can read; you can paste in a hash made with `droptrace web-password --print`. Over HTTPS it's encrypted on the way; with `WEB_TLS` off it isn't, so use one you don't use anywhere else. `/healthz` stays open for health checks.

**Sessions.** Signing in starts a session, held in a cookie the page's scripts can't read, sent only to this page (and, over HTTPS, only over HTTPS). The service keeps just a hash of each, in memory. A session ends:

- after `WEB_SESSION_IDLE` (15 minutes; `1m` to `24h`) with nobody using the page. The dashboard refreshing itself doesn't count: once nobody has touched the page for 10 seconds, its refreshes say so, so a tab left open signs out within a refresh or two of 15 minutes after it was last used, and shows the sign-in page with "Signed out: nobody used the page for a while, or the service restarted". `0` never signs out for that, only when the browser closes.
- with **Remember me** ticked, after `WEB_SESSION_REMEMBER` (30 days; up to `365d`), however it's used: for a wall display. `0` takes the tick box off the sign-in page.
- on **Sign out** (at the bottom of the page).
- when the service restarts, which an update does, and so does a save from Settings on the page: sessions aren't saved to disk. The browser that saved shows "Saved. The service restarted with the new settings"; others show the general note above.

**Two-step sign-in** (optional; off until it's set up). After the password, the sign-in page asks for the 6-digit code from an authenticator app on your phone (Google Authenticator, Microsoft Authenticator, Aegis, 1Password, Bitwarden and others: any that takes a time-based code), or one of ten one-time recovery codes for when the phone is lost. To set it up:

- **On the page:** Settings → Web page → **Two-step sign-in** → **Set up…**. It asks for the password again, then shows a QR code to scan and the same secret as text (to type in, or copy; on a phone, a link opens the authenticator app), then asks for the code the app shows, to be sure it went in right. Only then does it make the recovery codes: save them (a password manager, or printed), tick that you have, and **Finish**. Nothing is saved before Finish. The settings helper saves it and the service restarts, which signs everyone out: sign in again with a code. It needs what any save from the page does: HTTPS and `WEB_SETTINGS` on, with systemd or Windows.
- **On the machine:** `sudo droptrace web-mfa setup` (an administrator's PowerShell on Windows) shows the secret as text, asks for a code, then saves it and shows the recovery codes. `sudo droptrace web-mfa` says whether it's on and how many recovery codes are left.
- **Docker:** `docker exec -it droptrace droptrace web-mfa setup --print` prints the two lines for `.env` instead of saving ([Docker](Docker#settings-and-data)).

The code changes every 30 seconds and each works once; one either side of the current one is accepted, for a clock a little out. Both the machine and the phone need the right time (`droptrace status` shows whether the machine's clock is synchronised). Each recovery code works once too: the page shows how many are left, and warns when two or fewer are. **New recovery codes…** (password and a code) replaces them all. **Turn off…** needs the password and a code; without the phone or a recovery code, turn it off on the machine with `sudo droptrace web-mfa off` (Docker: take the two lines out and `docker compose up -d`): whoever can run that could turn the login off anyway.

Wrong codes count towards the lockout like wrong passwords, and the right password alone never clears the count, so the password can't be used to keep guessing codes. A sign-in waiting for its code lasts 5 minutes and takes 5 wrong codes before the password has to be typed again. **Remember me** covers both steps: the code isn't asked for again until it runs out (`WEB_SESSION_REMEMBER`) or the service restarts. The secret is kept in `secrets.conf` (`WEB_TOTP_SECRET`), the recovery codes only as salted hashes (`WEB_RECOVERY_CODES`), and which codes were used in `.web-mfa.json` in the logs folder, so a restart doesn't make them work again. Exports and imports never carry them; a profile made from the web page keeps the page's login, two-step sign-in included. It's a code, not a passkey or security key, so a fake page could ask for one and pass it on ([known limitations](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md#the-web-pages-second-step-isnt-phishing-resistant)).

Only `/metrics` still takes HTTP basic authentication, so Prometheus can sign in with its `basic_auth` setting ([metrics](Dashboard-and-Exports#prometheus-metrics)); a wrong one counts towards the lockout. Nothing else on the page takes it.

**Lockout:** an address that gets the login wrong `WEB_LOGIN_ATTEMPTS` times (5) is locked out for `WEB_LOGIN_LOCKOUT` (1 hour), and `EVENT_WEB_LOCKOUT` raises a medium event (and an alert, on each alert channel at medium or lower). Wrong tries are forgotten after the same time, or as soon as that address logs in. A browser with an old saved password, or Prometheus with the wrong one, uses up the tries quickly. Lockouts live in memory: restarting the service clears them. `WEB_LOGIN_ATTEMPTS="0"` turns the lockout off.

**Sign-ins are logged**, for auditing: every wrong login (whether the user name or the password was wrong, but never what was typed), each lockout, every sign-in on the sign-in page, and Prometheus signing in to `/metrics` once per address an hour (it sends the login with every scrape, so each one isn't). With two-step sign-in, each sign-in says how (`with the authenticator app`, or `with a recovery code (9 left)`), and a wrong code says which kind, or that it was already used. They go in DropTrace's system log (`.system.log`: `WEB LOGIN`, `WEB LOGIN FAILED`, `WEB LOGIN LOCKED OUT`) and the system's log: the journal or the service's log on Linux, and the Windows Application log (source `droptrace`, event IDs 10 signed in, 11 failed, 12 locked out), so a SIEM can collect them.

Either way, keep it on your own network:

- **Never forward a port to it** from the internet.
- Set `WEB_BIND` to one IP to limit it to one network, or put it behind a reverse proxy (above) if you need it from elsewhere.
- It only answers `GET` and `HEAD` requests (plus the page's own saves while `WEB_SETTINGS` is on: [above](#settings-from-the-web-page)), makes at most two downloads at once, and sends the usual browser security headers (no framing, no sniffing, a content security policy).

Outgoing connections: the public IP check (api.ipify.org or icanhazip.com; `PUBLIC_IP_CHECK="off"` stops it), your alert channels if you set any (HTTPS to a webhook, SMTP to a mail server), and the speed test (`speed.cloudflare.com`, your `SPEEDTEST_SERVER`, or Ookla's servers through [Ookla's CLI](Dashboard-and-Exports#ookla-speedtest) if you've installed it) only when someone runs one (`droptrace speedtest`, the desktop app asking the service, or the web page).

## Supported systems

The service runs as its own **`droptrace` user**, with only two capabilities: `CAP_NET_RAW` (to send pings and traceroutes) and `CAP_NET_BIND_SERVICE` (the page on ports 443 and 80). Under systemd it's also sandboxed (no new privileges, `/usr` and `/etc` read-only, no devices, kernel settings or namespaces). The other init systems run a copy of the program, `/usr/local/lib/droptrace/droptrace-service`, that carries those two capabilities itself and only root and the `droptrace` group (just the service's user) can run. If the user can't be made (no `useradd` or `adduser`), the service runs as root and the installer says so.

Who can read what: the logs (`/var/log/droptrace/`) belong to the service, and the `droptrace-logs` group can read them, including each new file the service makes (the folders are setgid; add yourself with `sudo droptrace logs-access` to run `droptrace status` without sudo, then log out and back in once; the desktop app's installer adds you). People never go in the `droptrace` group itself, which may run the copy with the capabilities. `secrets.conf` and the web page's key are readable only by the service and root. The rest of the config is root's, readable by everyone. With `LOGS_READABLE_BY="admins"` the `droptrace-logs` group can't read the logs either, and the config becomes `root:droptrace` `0640`: only root and the service read any of it. `sudo droptrace uninstall --purge` removes the user and both groups too.

The installer sets it up with whichever init system the machine uses:

| Init system | Distros |
|---|---|
| systemd | Debian, Ubuntu, Mint, Raspberry Pi OS, Fedora, RHEL, Rocky, AlmaLinux, Arch, Manjaro, EndeavourOS, CachyOS, openSUSE and most others |
| OpenRC | Alpine, Gentoo, Artix (OpenRC) |
| runit | Void, Artix (runit) |
| SysV init | Devuan, Slackware and other `/etc/init.d` systems |

**Tested on** Debian 13, Arch Linux and RHEL 10 (with SELinux enforcing), all systemd, x64. The other distros, init systems and CPUs should work but aren't tested: see [Testing status](https://github.com/PaulTizzone/droptrace/blob/main/docs/testing.md).

Anything else can run `droptrace service` from its own startup scripts, or use [Docker](Docker). **Proxmox LXC containers** (privileged or unprivileged) and **VMs** should work as they are.

## Troubleshooting

**"can't open a raw ICMP socket".** It needs `CAP_NET_RAW` to send pings: the service has it; if you run it by hand, use `sudo`. A service that started this way after an upgrade needs `sudo droptrace install` once more, which sets up the user and capabilities.

**The page doesn't load.** Run `droptrace status` and `droptrace check` (it shows the page's address). If something else already uses port 443 or 80, set `WEB_PORT` (e.g. `8443`) or `WEB_REDIRECT_PORT` to another port and restart. Check the firewall allows them: DropTrace opens them only with `WEB_FIREWALL=on`, and only in firewalld and ufw (see [Firewall](#firewall)). A browser that says the connection isn't private is the self-signed certificate: see [HTTPS](#https).

**"Too many wrong logins from this address."** It's locked out for `WEB_LOGIN_LOCKOUT`. `sudo droptrace restart` clears it straight away.

**The service won't start.** Run `droptrace check` to see what's wrong with the config, then look at the service's output: `journalctl -u droptrace -n 50` (systemd) or `/var/log/droptrace.service.log` (OpenRC and SysV). A custom `LOG_DIR` (or `--config` file) must be writable (readable) by the `droptrace` user.

**`droptrace status` says it can't read the status.** The logs are for root and the `droptrace-logs` group: use `sudo`, or join the group (then log out and back in).

**Every dropout says "Unknown".** Router monitoring is off, or your router doesn't answer pings. Check `GATEWAY` with `droptrace check`.

**A hop shows lots of loss but the internet is fine.** Many ISP routers give pings aimed at themselves a low priority. That's normal when the hops after it are fine, and the verdicts ignore such hops.

**Timestamps are in the wrong time zone.** `sudo droptrace set TIMEZONE=Australia/Sydney` (it restarts the service). See [Time zone](Configuration#time-zone).

**DNS checks always fail.** Your network may block DNS to outside servers. Set `DNS_SERVERS="system"`.


---
_The short version is in the repository: [docs/server.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/server.md)._
