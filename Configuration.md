The programs (CLI, server, Docker and the desktop apps) keep their settings in four files side by side, one `KEY="value"` per line, read as data and never run:

| File | What's in it |
|---|---|
| [`droptrace.conf`](https://github.com/PaulTizzone/droptrace/blob/main/droptrace.conf) | The core: what to test, timing and thresholds, checks, the web page, logs |
| [`events.conf`](https://github.com/PaulTizzone/droptrace/blob/main/events.conf) | The [event rules](#event-rules) and where alerts go |
| [`report.conf`](https://github.com/PaulTizzone/droptrace/blob/main/report.conf) | Optional service details, printed on the ISP report |
| [`secrets.conf`](https://github.com/PaulTizzone/droptrace/blob/main/secrets.conf) | The alert channels' URLs, tokens and passwords, and `WEB_PASSWORD_HASH` (the web page's password, hashed). Only root / administrators and the service can read it, so other people using the computer can't see them |

Commented copies with every default are in the repo, and every edition writes exactly those files when it creates them. Each setting has a home file; one found in another still counts, except that a secret found in a file anyone can read is pointed out by `check` and moved to `secrets.conf` by the next save. A setting an edition has no use for (`UPDATE_CHECK` outside the desktop app; the traceroute settings in user mode; `WEB_FIREWALL` and `EVENT_WRONG_NETWORK` in Docker) is skipped there and kept in the file, never an error, so the same files work after a swap. `droptrace check` lists the ones you've changed from their defaults, and points out settings removed in v1.0.

Each file starts with a `CONFIG_VERSION` line, its format: leave it as it is. A DropTrace that finds another format refuses the file and says why: see [Updating](Updating-and-Uninstalling#what-an-update-changes).

**Where settings come from**, last found wins:

1. the built-in default
2. the config files
3. an environment variable named `DT_` plus the setting, e.g. `DT_TARGETS`, `DT_WEB_PORT` or `DT_EVENT_DROPOUT` (the usual way in Docker, handy for a one-off test)

Each [profile](#profiles) has its own four files. `--config FILE` on any command points at a different `droptrace.conf` instead and turns profiles off; the others are read from the same folder. `DT_` variables apply to every profile.

**Changing settings:**

| Edition | How |
|---|---|
| Desktop app | The Settings page (asks for an administrator to save) |
| Any edition, before or after installing | The [Configurator](https://github.com/PaulTizzone/droptrace/blob/main/docs/configurator.md): the same page in your browser, which hands you the files (and a Docker Compose file) to copy on |
| Any program | `sudo droptrace set KEY=value [KEY=value ...]` (Windows: an administrator prompt). Changes only those lines, in whichever file has them, then restarts the service. For secrets, pipe them in: `echo "ALERT_1_URL=..." \| sudo droptrace set --stdin`; for the web page's password, `sudo droptrace web-password`. |
| Anything | Edit the files, then `droptrace check` and `droptrace restart` |
| Docker | `DT_` environment variables in `docker-compose.yml`, then `docker compose up -d` |

Tools that change the files (the Configurator too) only touch the lines for the settings they change: comments, order and line endings are kept (the Configurator's downloads have Linux line endings unless you pick Windows ones, or open a file that has them).

## Settings

**What to test**

| Setting | Default | What it does |
|---|---|---|
| `TARGETS` | `8.8.8.8 Google, 1.1.1.1 Cloudflare, 9.9.9.9 Quad9` | Internet targets, comma-separated, each an IPv4 address with an optional label. A dropout needs **all** of them to fail (`EVENT_DROPOUT` says for how many pings). Use IPs, not hostnames, so a DNS fault can't look like a dropout. Up to 20. |
| `IPV6` | `auto` | `auto` tests IPv6 if this machine has a public IPv6 address. `on` or `off`. |
| `TARGETS6` | `2001:4860:4860::8888 Google, 2606:4700:4700::1111 Cloudflare` | IPv6 targets. An IPv6 dropout needs all of them to fail. |
| `GATEWAY` | `auto` | Your router: `auto` (the default gateway), an IP, or `off`. |
| `LAN_ADDRESSES` | (none) | Devices on your side that a traceroute never shows, to ping every round as well: comma-separated, each a private or link-local IPv4 address (10.x, 172.16–31.x, 192.168.x, 169.254.x) with an optional label, at most 5, e.g. `"192.168.1.2 modem"` for a bridged modem with an address of its own. They count as your side in the [verdicts](Server#where-did-it-break). One that's also your router or a watched hop is pinged once, as that. Not every router passes traffic to a modem's own address: `droptrace check` pings each 3 times and says when one doesn't answer ([Troubleshooting](Troubleshooting#a-lan-address-never-answers)). |
| `HOP_COUNT` | `auto` | How many route hops to ping, found by traceroute. `auto` watches up to the first ISP hop (the first public or CGNAT address, past any modem or second router) and one more, at most 6. A number from 1 to 10 watches that many; `0` turns it off. |
| `INTERFACE` | *(empty)* | Interface to test from: `eth0` (Linux), or the adapter's name in Network Connections, like `Ethernet` (Windows). Empty uses the default route. The pings, traceroutes, path MTU test, and DNS, TCP, TLS and public IP checks all use it; the speed test always uses the default route. |
| `TRAFFIC` | `on` | Windows and Linux: this computer's own traffic through the adapter every 10 seconds (the average in and out, and the busiest second), from the adapter's counters. Each dropout's evidence shows the 10 seconds before it. Not other devices on the network: for those, look at the router. |
| `ADAPTER_HEALTH` | `on` | Windows and Linux: a wired network card's link speed at the start and when it changes (Linux also the duplex), the adapter's receive and send errors each minute there are any (Linux also the CRC errors), and on Linux its link dropping and coming back between the 3-second checks. A short drop counts in a dropout's verdict like the adapter going down; errors and speed changes are shown beside the dropout. [More](Server#what-it-checks). |
| `ADDRESS_CHANGES` | `on` | Windows and Linux: this computer's IPv4 addresses and the /64 prefix of its IPv6 addresses, at the start and on each change (DHCP, a new prefix from the ISP), shown beside a dropout near it. |

**Timing and thresholds**

| Setting | Default | What it does |
|---|---|---|
| `PING_EVERY` | `1` | Seconds between pings to each target, the router and each hop, from `0.5` to `60`. Rules that count pings count these. |
| `PING_TIMEOUT` | `2` | Seconds to wait for a reply before it counts as lost, `0.1` to `10`. It can be longer than `PING_EVERY` (pings overlap), so slow replies on a busy link aren't counted as lost. |
| `LATENCY_HIGH` | `auto` | Latency in ms that counts as high, for rules that say `LATENCY_HIGH`. `auto` works it out per target from the baseline, or uses 150 ms until there is one. A number always wins. |
| `LATENCY_SEVERE` | `auto` | The same for `LATENCY_SEVERE`; 400 ms until there's a baseline. |
| `JITTER_HIGH` | `auto` | Jitter in ms that counts as high, for rules that say `JITTER_HIGH`. `auto` works it out per target from the baseline, or uses 30 ms until there is one. A number always wins. |
| `DYNAMIC_SETUP` | `on` | Measure the connection for 5 minutes on first start (only while it's healthy) and save a [baseline](#baseline) for the `auto` thresholds. It never re-runs by itself: `droptrace setup` (or Re-measure in the app) does that. |

**Traceroute**

| Setting | Default | What it does |
|---|---|---|
| `TRACE_EVERY` | `300` | Seconds between scheduled traceroutes. One also runs at the start and end of every dropout. |
| `TRACE_MAX_HOPS` | `20` | Maximum hops per traceroute. |

**DNS, TCP and TLS checks**

| Setting | Default | What it does |
|---|---|---|
| `DNS_CHECK_NAMES` | `google.com, cloudflare.com` | Names to look up. A DNS outage needs **all** lookups to fail. |
| `DNS_SERVERS` | `system, 1.1.1.1, 8.8.8.8` | DNS servers to ask. `system` is this machine's own DNS servers. |
| `DNS_EVERY` | `30` | Seconds between DNS checks. `0` turns them off. |
| `TCP_CHECKS` | `1.1.1.1:443, 8.8.8.8:443` | `host:port` pairs to connect to. |
| `TCP_EVERY` | `30` | Seconds between TCP checks. `0` turns them off. |
| `TLS_CHECKS` | `1.1.1.1:443, 8.8.8.8:443` | `host:port` pairs to open a TLS (HTTPS) connection to. Each check times the TCP connection, then the TLS handshake on it, and checks the certificate as a browser does (against the system's trusted certificates, for the name or address given). A connection that opens but whose handshake stalls, is reset, or presents a certificate this computer doesn't trust is how "some sites won't load" shows up, while pings and the TCP checks look fine. No request is sent after the handshake. |
| `TLS_EVERY` | `30` | Seconds between TLS checks (at least 5). `0` turns them off. They don't run every 2 seconds during a dropout, as the TCP checks do. |

**Path MTU**

| Setting | Default | What it does |
|---|---|---|
| `MTU_EVERY` | `3600` | Seconds between path MTU tests (at least 60). `0` turns it off. |

The path MTU test sends IPv4 pings with don't-fragment set to the first target and finds the largest that gets through, from 576 bytes (what every IPv4 path must carry) to 1500 (Ethernet's MTU). Sizes are the whole packet, as an MTU is counted: the ping's data plus 28 bytes of headers, so `ping -f -l 1472` on Windows or `ping -M do -s 1472` on Linux is a 1500-byte packet. It tries 1500 first (most paths carry it: one ping), then 576, then halves the gap, about a dozen pings in all; a size that gets no reply is tried twice, so one lost ping doesn't count as too big. When a router answers "fragmentation needed" with the size its next hop takes, that size is tried next and recorded. The test runs about 20 seconds after the start, then every `MTU_EVERY`, and waits while a dropout lasts. The `MTU` line in the raw log says the largest size that got through and what happened to the next size up: refused by a router (its address, and its next-hop MTU on Linux), too big for this computer's own adapter, or no reply. A change from the last test is a **Path MTU changed** event. IPv6 isn't tested: routers never fragment IPv6. On Windows a router's next-hop MTU isn't passed on, so only its address is recorded.

**Public IP**

| Setting | Default | What it does |
|---|---|---|
| `PUBLIC_IP_CHECK` | `on` | Ask an outside service for your public IP, log every change, and trace the route to it to see whether it's on your own equipment (CGNAT). `off` if you'd rather nothing contacts a third party (the CGNAT check is off too). |
| `PUBLIC_IP_URLS` | `https://api.ipify.org, https://icanhazip.com` | Services to ask, in order, over HTTPS (`https://` only). Each must reply with just the IP. |
| `PUBLIC_IP_EVERY` | `300` | Seconds between checks. It's also checked as soon as a dropout ends, so the dropout shows the public IP before and after it. |

**Speed test** *(only when someone runs one)*

| Setting | Default | What it does |
|---|---|---|
| `SPEEDTEST_LIBRESPEED` | `off` | `on` offers a [LibreSpeed](https://github.com/librespeed/speedtest) server for speed tests, beside Cloudflare's. |
| `SPEEDTEST_SERVER` | empty | The LibreSpeed server, your own or one you trust: the address of the folder holding `garbage.php` and `empty.php`, e.g. `https://speed.example.com/backend/`. Needed, and checked, while `SPEEDTEST_LIBRESPEED` is on. `http://` works, but `check` warns that anything on the way could change the result. |
| `SPEEDTEST_OOKLA` | `off` | `on` offers [Ookla's Speedtest CLI](Dashboard-and-Exports#ookla-speedtest), which you install yourself, for speed tests. |
| `SPEEDTEST_OOKLA_ACCEPT` | `off` | `on` says you've read and accept Ookla's EULA, Terms of Use and Privacy Policy, so DropTrace passes your acceptance to the CLI with each test. The service's tests need it: nobody can answer the CLI's question as the service's account. Ookla's licence is for personal, non-commercial use on a personal computer. |
| `SPEEDTEST_OOKLA_SERVER` | empty | An Ookla server's ID to test against (`speedtest --servers` lists nearby ones). Empty lets Ookla pick the nearest. Checked while `SPEEDTEST_OOKLA` is on. |
| `SPEEDTEST_PROVIDER` | `cloudflare` | Whose servers a test uses unless another is picked: `cloudflare`, or `librespeed` or `ookla` while it's turned on. |

**Web page** *(every edition; off unless installed as a server)*

| Setting | Default | What it does |
|---|---|---|
| `WEB_PORT` | `0` | Port for the web page, e.g. `443`. `0` turns it off. Installing with `--server` (or the MSI's `WEB_PORT=443`) sets 443; `--http` sets 80 with `WEB_TLS` off. |
| `WEB_TLS` | `on` | HTTPS, with a [self-signed certificate](Server#https) unless `WEB_CERT` and `WEB_KEY` name your own. `off` is plain HTTP. |
| `WEB_CERT`, `WEB_KEY` | empty | Your own certificate and key (PEM files the service can read), instead of the self-signed one. Set both. |
| `WEB_REDIRECT_PORT` | `80` | With HTTPS, a plain HTTP port that only sends browsers on to the HTTPS page. `0` turns it off. |
| `WEB_FIREWALL` | `off` | `off` leaves the firewall to you. `on` (`install --firewall`, MSI `WEB_FIREWALL=on`) opens the page's ports in the firewall (Windows Firewall on private and domain networks; firewalld, or ufw when active, on Linux; with only nftables or iptables it prints the commands to run), moves them when they change, and closes them when turned off or on uninstall. |
| `WEB_BIND` | `0.0.0.0` | Address to listen on. Set one IP to limit it to one network. |
| `WEB_USER`, `WEB_PASSWORD_HASH` | empty | The web page's login. The page needs both: without them it doesn't start, unless `WEB_NO_LOGIN` is `yes`. `WEB_USER` may be set first on its own (the page stays off until the password comes). The password is kept only as a salted hash, in `secrets.conf`: set both with `droptrace web-password --user NAME` (or `set WEB_PASSWORD=...`, which saves its hash), or paste in a hash it made. Docker's `DT_WEB_PASSWORD` may be the password itself; it's hashed in memory, never saved. See [Security](Server#security). |
| `WEB_NO_LOGIN` | `no` | `yes` serves the web page without a login, to anyone who can reach it. Its reports then leave out your service details. |
| `WEB_SETTINGS` | `on` | Someone signed in to the web page can change the settings and profiles, run a speed test and re-measure, through a helper the system confines ([Settings from the web page](Server#settings-from-the-web-page)). Never with `WEB_NO_LOGIN=yes`; needs systemd or Windows (not Docker). A few settings change only on the machine: this one, `WEB_TLS`, `WEB_PORT`, `WEB_REDIRECT_PORT`, `WEB_FIREWALL`, `WEB_NO_LOGIN`, `WEB_CERT`, `WEB_KEY`, a `LOG_DIR` outside the standard logs folder. `off`: the page is read-only. |
| `WEB_LOGIN_ATTEMPTS` | `5` | Wrong logins from one address before it's locked out. `0` turns the lockout off. |
| `WEB_LOGIN_LOCKOUT` | `1h` | How long it's locked out, and how long wrong logins are remembered (`15m`, `1h`, `1d`...). A right login clears them; restarting the service clears every lockout. |
| `WEB_SESSION_IDLE` | `15m` | Signs the page out after this long with nobody using it (its own refreshes don't count), from `1m` to `24h`. `0` never does, until the browser closes. Restarting the service (an update, or a save from Settings) signs everyone out ([sessions](Server#security)). |
| `WEB_TOTP_SECRET`, `WEB_RECOVERY_CODES` | empty | Two-step sign-in for the web page, in `secrets.conf`: the authenticator app's secret (base32), and the one-time recovery codes' salted hashes. Set up from the web page's Settings or with `droptrace web-mfa setup` (Docker: `--print`, for `.env`), not typed in; the web page can't change them as ordinary settings. `droptrace web-mfa off` empties both. See [Security](Server#security). |
| `WEB_SESSION_REMEMBER` | `30d` | How long **Remember me** on the sign-in page keeps a browser signed in, used or not, up to `365d`; with two-step sign-in, it isn't asked for a code again until then. `0` takes Remember me off the sign-in page. |
| `WEB_TRUSTED_PROXY` | empty | Reverse proxies in front of the page (IPs or ranges like `192.168.1.0/24`). From them, the visitor's address comes from `X-Forwarded-For`, so the lockout locks out the visitor, not the proxy. |
| `METRICS` | `off` | `on` serves [Prometheus metrics](Dashboard-and-Exports#prometheus-metrics) at `/metrics`, behind the login if there is one. |

**Logs and cleanup**

| Setting | Default | What it does |
|---|---|---|
| `LOG_DIR` | *(empty)* | Where logs and report data go. Empty uses the standard place (below). On Windows, `%VARIABLES%` work, and a folder of your own must be empty or hold only DropTrace's files: it's given the same locked-down permissions as the standard one (`check` says if it can't be). |
| `KEEP_DAYS` | `90` | Delete days older than this. `0` keeps them forever. |
| `DISK_MIN_FREE` | `10%` | Delete the oldest days when the disk's free space drops below this: a percentage (`10%`) or a size (`500M`, `2G`). `0` turns it off. |
| `MAX_LOG_SIZE` | `0` | The most space the logs may use, e.g. `1G`. `0` means no limit. |
| `TIMEZONE` | *(empty)* | Time zone for timestamps, e.g. `Australia/Sydney`. Empty uses the system's. See [Time zone](#time-zone). |
| `LOGS_READABLE_BY` | `users` | Who can read the logs, the live status and the settings (they hold your public IP, router, route and Wi-Fi name). `users`: on Windows every local user, on Linux the `droptrace-logs` group (desktop app users are added to it). `admins`: only administrators (root) and the service, for shared or managed machines. The tray app and dashboard window then only say that administrators can read the logs, so pair it with `TRAY=0`; `check` warns when the tray app still starts at sign-in. The scripts have it too (`droptrace-scripts.conf`). |

**Updates** *(desktop apps only)*

| Setting | Default | What it does |
|---|---|---|
| `UPDATE_CHECK` | `off` | `on`: the desktop app asks GitHub every six hours for a new release and offers it; with the web page on, the service asks too (the latest version only), for the dashboard's update banner. See [Updating](Updating-and-Uninstalling). |

## Time zone

Every time in the logs and reports carries its UTC offset, in the zone the service uses: `TIMEZONE`, or the system's when it's empty (`TZ` in Docker). Reports go to your ISP, so use the time zone where the service is. When the zone is UTC only because nothing chose one, `droptrace check`, `status`, the install and the container's start warn, and the Settings page says so beside **Time zone for logs**. Containers and cloud servers are often UTC.

- Linux: `sudo droptrace set TIMEZONE=Australia/Sydney` (it restarts the service).
- Windows: `droptrace set TIMEZONE=Australia/Sydney` in a terminal run as administrator, or the Settings page.
- Docker: `TZ: "Australia/Sydney"` in `docker-compose.yml`, then `docker compose up -d` ([Docker](Docker)).

Lines already written keep their times and offsets: logs are never rewritten. Reports and the dashboard read across the change, since each line says its offset.

## Baseline

With `DYNAMIC_SETUP="on"` (the default), the monitor measures the connection from its own pings for its first 5 minutes (long enough for 250 pings to each target, up to 30 minutes if `PING_EVERY` is slow), but only while it's healthy: every target answering, under 2% loss, no wild swings. It saves the result as `baseline.json` beside the logs. If the connection isn't healthy then, it logs `BASELINE postponed` and tries again an hour later (and at every start) until it succeeds once. Then it **locks in**: it never measures again by itself. `droptrace setup` (or Re-measure in the app) measures again, shows the old and new numbers, and asks before saving.

For each target, your router, the watched hops and the internet as a whole it records the median, 95th percentile and jitter, and works out:

| | |
|---|---|
| High latency | the largest of 1.5 × the 95th percentile, the median + 30 ms, or 40 ms |
| Severe latency | the larger of 2.5 × high, or 100 ms |
| High jitter | the larger of 3 × the jitter, or 10 ms |

The floors stop a baseline taken on a quiet afternoon from turning ordinary evening congestion into high latency. The number of pings measured is shown with the baseline, in `check` and in the PDF.

`LATENCY_HIGH="auto"`, `LATENCY_SEVERE="auto"` and `JITTER_HIGH="auto"` use these per target, so a rule like `1 reply over LATENCY_HIGH` means "slow for this target". A number set in any of them always wins. The baseline also records DNS lookup and TCP connect times, whether IPv6 works, CGNAT, the first hop past your network, and whether the connection is wired or Wi-Fi. `droptrace check` shows it. Turn it off with `DYNAMIC_SETUP="off"`, `install --no-dynamic-setup`, the MSI's `DYNAMIC_SETUP=off`, or `DT_DYNAMIC_SETUP=off` in Docker.

## Alerts

In `events.conf`. Every event is logged whatever its severity; these decide which ones tell you. How channels work, each provider, and email: [Alerts](Alerts).

| Setting | Default | What it does |
|---|---|---|
| `NOTIFY_SEVERITY` | `medium` | *Desktop apps:* notifications for events of this severity or worse: `info`, `low`, `medium`, `high`, `critical`, or `off`. A burst of more than three at once becomes one summary. |

### Alert channels

Up to five, numbered 1 to 5. Settings → Alerts writes them at the end of `events.conf` (like your own rules, a channel's lines are only there while it's set up), and their secrets in `secrets.conf`. Setting `ALERT_n_TYPE` empty turns channel *n* off; **Remove** in Settings takes every line out.

| Setting | Default | What it does |
|---|---|---|
| `ALERT_n_TYPE` | *(empty: off)* | `ntfy`, `discord`, `slack`, `gotify`, `json` or `email`. |
| `ALERT_n_NAME` | *(the type)* | A label, 40 characters at most, for the logs and Settings: they name the channel by it, never by its address. |
| `ALERT_n_SEVERITY` | `high` | Alerts of this severity or worse: `info`, `low`, `medium`, `high`, `critical`, or `off` (kept, sends nothing). |
| `ALERT_n_SEND` | `each` | `each` as it happens; or a digest: `every 30m`, `every 2h` (whole minutes, 5 minutes to 168 hours), `daily 08:00`, or `weekly mon 08:00` (`mon` to `sun`, or the whole day's name), in the logs' time zone. A digest with nothing in it isn't sent; critical alerts still go straight away. |
| `ALERT_n_URL` | | *Secret.* A webhook's address: `http://` or `https://` (`check` warns about `http://` to a server off your network). |
| `ALERT_n_TOKEN` | | *Secret, optional.* ntfy: an access token (`Authorization: Bearer`). Gotify: the app's token (`X-Gotify-Key`). |
| `ALERT_n_SMTP_HOST` | | *Email:* the mail server's name or address. |
| `ALERT_n_SMTP_TLS` | `starttls` | *Email:* `starttls`, `tls` (TLS from the start), or `none`. `none` is refused unless the server is on your own network: a private address, or a name with no dot or ending in `.lan`, `.local`, `.home.arpa`, `.internal` or `.localdomain`, and the address it connects to is checked again. With `none` there's no sign-in. |
| `ALERT_n_SMTP_PORT` | 587, 465 or 25 | *Email:* the port, when it isn't the usual one for `ALERT_n_SMTP_TLS`. |
| `ALERT_n_SMTP_USER` | | *Email:* the sign-in, usually your address. Empty: no sign-in. Signs in with AUTH PLAIN, or LOGIN when that's all the server offers, only over TLS. |
| `ALERT_n_PASSWORD` | | *Secret. Email:* the mail server's password (Gmail: an app password). |
| `ALERT_n_FROM` | | *Email:* the From address, like `DropTrace <you@example.com>`. |
| `ALERT_n_TO` | | *Email:* up to 10 addresses, comma-separated. |

From the web page, changing a channel's type, mail server, port, security or user name needs its saved password typed again, and changing its type or URL needs its saved token typed again, so a saved secret only ever goes where it was saved for. The MSI doesn't take the channels: set them after installing ([Windows](Windows)).

## Event rules

Also in `events.conf`, one rule per line:

```
EVENT_<NAME>="severity | watch | condition [| options]"
```

The name becomes the title (`EVENT_CONSECUTIVE_LOSS` is "Consecutive loss"), so you can add your own with any name. Set a rule's severity to `off` to turn it off; to remove one of your own, delete its line (or `set EVENT_NAME=`).

| Part | Choices |
|---|---|
| severity | `info`, `low`, `medium`, `high`, `critical`, `off` |
| watch | `any target`, `all targets`, `target <ip>`, `router`, `lan <ip>` (one of `LAN_ADDRESSES`), `any lan`, `hop <n>`, `any hop`, `internet`, `ipv6`, `dns`, `tcp`, `tls`, `public ip`, `mtu`, `route`, `adapter` (Windows and Linux), `system` |
| condition | `N lost [in a row \| within T]`, `N replies over <ms \| LATENCY_HIGH \| LATENCY_SEVERE> [in a row \| within T]`, `loss over X% for T`, `latency over <ms \| LATENCY_HIGH \| LATENCY_SEVERE> for T`, `jitter over <ms \| JITTER_HIGH> for T`, `down for T`, `N dropouts within T`, `fails`, `all lookups fail`, `system fails`, `any check fails`, `changes`, `goes down`, `clock not synced`, `disk below DISK_MIN_FREE`, `monitor starts or stops`, `web login locked out`, `not this profile's network` (router only) |
| options | `alert=always` or `alert=never` (ignore the severity settings), `cooldown=T` (quiet time before it shows or alerts again) |

Times look like `30s`, `5m`, `1h`. Counted conditions count pings, one every `PING_EVERY`. The shipped rules:

| Rule | Default |
|---|---|
| `EVENT_PACKET_LOST` | `low \| any target \| 1 lost` |
| `EVENT_CONSECUTIVE_LOSS` | `medium \| any target \| 4 lost in a row` |
| `EVENT_LATENCY_SPIKE` | `low \| any target \| 1 reply over LATENCY_HIGH` |
| `EVENT_REPEATED_LATENCY_SPIKES` | `medium \| any target \| 4 replies over LATENCY_HIGH within 60s` |
| `EVENT_SEVERE_LATENCY` | `high \| internet \| latency over LATENCY_SEVERE for 2m` |
| `EVENT_HEAVY_PACKET_LOSS` | `high \| internet \| loss over 10% for 5m` |
| `EVENT_HIGH_JITTER` | `low \| internet \| jitter over JITTER_HIGH for 1m` |
| `EVENT_DROPOUT` | `high \| all targets \| 2 lost in a row` |
| `EVENT_EXTENDED_OUTAGE` | `critical \| all targets \| down for 60s` |
| `EVENT_REPEATED_DROPOUTS` | `critical \| internet \| 3 dropouts within 1h` |
| `EVENT_ROUTER_UNREACHABLE` | `high \| router \| 3 lost in a row` |
| `EVENT_LAN_UNREACHABLE` | `high \| any lan \| 3 lost in a row` (nothing while `LAN_ADDRESSES` is empty) |
| `EVENT_IPV6_DOWN` | `medium \| ipv6 \| 3 lost in a row` |
| `EVENT_DNS_OUTAGE` | `high \| dns \| all lookups fail` |
| `EVENT_DNS_SERVER_FAILING` | `medium \| dns \| system fails` |
| `EVENT_TCP_FAILING` | `medium \| tcp \| any check fails` |
| `EVENT_TLS_FAILING` | `medium \| tls \| any check fails` (`tls \| fails` instead: only while connections open but no handshake completes, the **TLS failing** outage) |
| `EVENT_MTU_CHANGED` | `low \| mtu \| changes` |
| `EVENT_PUBLIC_IP_CHANGED` | `medium \| public ip \| changes` |
| `EVENT_ROUTE_CHANGED` | `info \| route \| changes` |
| `EVENT_ADAPTER_DOWN` | `medium \| adapter \| goes down` |
| `EVENT_CLOCK_NOT_SYNCED` | `low \| system \| clock not synced` |
| `EVENT_LOW_DISK_SPACE` | `medium \| system \| disk below DISK_MIN_FREE` |
| `EVENT_MONITOR` | `info \| system \| monitor starts or stops` |
| `EVENT_WEB_LOCKOUT` | `medium \| system \| web login locked out` |
| `EVENT_WRONG_NETWORK` | `medium \| router \| not this profile's network` |

`EVENT_DROPOUT` is special: it decides when the internet counts as down (uptime, the report's dropout list, the verdicts), so it can't be turned off and must be `all targets | N lost in a row`.

## Service details

In `report.conf`, all optional, printed at the top of the ISP report: `CUSTOMER_NAME`, `ISP_NAME`, `SERVICE_ID` (service or account number) and `CONNECTION_TYPE` (any text: FTTP / FTTH, VDSL, HFC / Cable, 5G home internet...). The desktop apps ask for them in the [welcome wizard](Dashboard-and-Exports#welcome-wizard) and under Settings → **Your service**, where Connection type suggests common types as you type and takes anything else too.

The steps you've already tried (restarting the modem and router, another cable and so on) aren't settings any more: they're in the dashboard's [Diagnostics tab](Dashboard-and-Exports#diagnostics), with when you tried them. The `STEP_*` and `STEPS_OTHER` settings of v0.7.0-beta were removed in v0.7.1-beta; one left in `report.conf` gets an "unknown setting, ignored" warning, and its date isn't moved, so add it as an entry.

## Removed in v1.0

`DROP_AFTER` (now `EVENT_DROPOUT`), `DEGRADED_LOSS`, `DEGRADED_LATENCY`, `DEGRADED_JITTER` (now the quality rules, `LATENCY_HIGH` and `JITTER_HIGH`), `WEBHOOK_URL`, `WEBHOOK_SEVERITY`, `WEBHOOK_FORMAT` and `WEBHOOK_EVENTS` (now the [alert channels](#alert-channels): [moving a webhook over](Alerts#upgrading-from-webhook_url)), `TARGET` (use `TARGETS`), and `TRACE_PROTOCOL`. They're ignored, and `check` and Settings say so.

**Taking them out of the files:** the note at the top of Settings has a **Remove …** button naming them, or run `sudo droptrace set --clear-removed` (Windows, in an administrator terminal: `droptrace.exe set --clear-removed`). It's a save like any other: it needs an administrator (from the web page, `WEB_SETTINGS` on), restarts the service, and the raw log's `SETTINGS CHANGED` line names the settings taken out. Only those lines go, in every config file they're in; the rest of each file is left as it was. A name DropTrace doesn't know at all (perhaps a typo of a real setting) is kept, with its own note, so you can fix it rather than lose it. With none left, the command says there was nothing to clear. In Docker the settings come from `docker-compose.yml` and the environment: remove them there.

## Profiles

For a device used on more than one network, such as a laptop at home, at work and on a phone hotspot. Each profile has its own settings and logs, so its baseline, its service details on the ISP report, its speed tests and its exports are its own, and one network's dropouts never land in another's evidence.

- One profile is **active** at a time, and the service monitors that one. `default` always exists, can't be renamed or deleted, and is used when nothing else is chosen.
- Names use letters, numbers, `-` and `_` only (at most 32, not starting with `-`), so they're safe folder names everywhere. They're compared ignoring case.
- A new profile copies the active one's settings (or another's, or the standard ones), except `LOG_DIR`, so it always gets its own logs.
- Switching restarts the service. Unless [switching automatically](#switching-automatically) is on, switch when the device moves to another network (the tray icon's **Profiles** menu, the profile button, or `profile use`).
- **Wrong-network warning:** each profile remembers the networks it's used on, by the router's MAC (hardware) address: the first one by itself, and up to 32 in all. None is forgotten to make room: a full profile refuses another until you clear them (`profile network forget`). With two or more profiles, when the router isn't one of the monitored profile's networks, it records the `EVENT_WRONG_NETWORK` event (medium) and the dashboard says so, with **Switch to** a profile that has been used on it, or **Remember for** this profile (a new router, or a second one at the same place). Recording carries on either way. Only the MAC address counts; on Wi-Fi the network's name is shown beside it (Windows and Linux). No check through a VPN or PPP link with no MAC address, or in Docker.
- Another profile's settings can be edited at any time; they're used once it's active.
- Cleanup covers every profile's logs: each keeps to its own `KEEP_DAYS`, and the active profile's `MAX_LOG_SIZE` and `DISK_MIN_FREE` cover them all together, oldest day first.
- Deleting a profile keeps its logs unless you ask for them to go too; a new profile with the same name picks them up again.

In the desktop app, the profile button at the top right shows which profile the window is showing, and lists them all. The window can show any profile's history, settings and exports while another is being monitored. From the command line:

```bash
droptrace profile list                        # * marks the active one
sudo droptrace profile new Work               # copies the active profile's settings (--blank: the standard ones)
sudo droptrace --profile Work set "ISP_NAME=Office ISP"
sudo droptrace profile use Work               # monitor Work from now on (restarts the service)
droptrace --profile default export pdf --days 30
sudo droptrace profile rename Work Office
sudo droptrace profile delete Office          # --logs also deletes its logs
droptrace profile network list                # the networks a profile remembers
sudo droptrace profile network add            # remember the network the service sees now (for the active profile, or NAME)
sudo droptrace profile network forget Work    # forget them: it learns the next one it's used on
sudo droptrace profile auto on                # switch when the network changes
sudo droptrace profile merge Work             # add the new network's automatic profile to Work
sudo droptrace profile delete Cafe Hotel      # several at once
```

### Switching automatically

For a laptop that moves between networks. It's off by default, and one switch for the whole computer: **Switch automatically when the network changes** in the Profiles dialog, or `sudo droptrace profile auto on`. It needs systemd or Windows (DropTrace's settings helper does the switching, as the service can't change its own settings), or the desktop app in user mode. Not in Docker, with `--config`, or with OpenRC, runit or SysV.

**When the network may have changed** (the adapter or Wi-Fi went down, the computer woke, the router or the Wi-Fi's name changed, or DropTrace wasn't running for a while), results are held apart until the router's MAC address is read, usually within seconds of being connected. Recording, the live view and alerts carry on; the history and reports get those results once the hold ends, and Diagnostics entries can't be changed until then. Then:

- **The same network:** they go on the end of the profile's logs, as if nothing had happened.
- **A network another profile knows:** that profile is monitored from now on, and they go in its logs, from the moment the last network was lost. If several know it, the one monitored most recently is used. Changing profile leaves a gap of a second or two while the service restarts.
- **A network no profile knows:** a new, **automatic** profile is made and monitored. It's named after the Wi-Fi, or `Network-` and the date, with characters a name can't have swapped for `-`. It copies the last profile's settings but not its service details for the ISP report, and measures its own baseline.

**What to do with an automatic profile.** A banner, a desktop notification and `droptrace profile` ask:

- **Name it** (or keep the name it has): it's then a profile like any other.
- **Add it to another profile:** its logs, speed tests, Diagnostics entries and network go in that profile, which is monitored from now on, and it's removed. This can't be undone. It's only possible until the computer leaves the network: logs are never rewritten, only added to at the end, so everything added has to be newer than what's there.
- **Nothing:** it stays a profile of its own, and is used again when you return. The Profiles dialog lists such profiles under **Automatic**, with **Delete…** to remove the ones you pick.

**No router to identify** (some VPNs, a PPP link, a router that has hung): after 10 minutes connected without one, the results go in an automatic profile too. With no router to recognise it by, each such session makes another. If the router is then identified and the network hasn't changed in between, the results go in the profile that knows it, so an outage at home with a hung router ends up in home's logs.

**Picking a profile by hand** always wins: it stays while the computer is on that network, even if the profile doesn't know it. Switching takes over again when the network changes.

**Good to know:**

- Only the router's MAC address decides. A phone hotspot that changes its MAC looks like a new network each time; when its Wi-Fi name is one a profile knows, the prompt suggests adding it there.
- Time with no Wi-Fi between two networks counts towards the one you arrive on, as a local network dropout (never the ISP's).
- If the two profiles' web pages use different ports and `WEB_FIREWALL` is on, the switch still happens but the firewall isn't changed: the banner says so, and `sudo droptrace profile use NAME` puts it right.
- The system log has a `NETWORK` line for each hold, switch and merge. The raw log only shows the runs (`START`, `STOP`): it never holds the router's MAC address or the Wi-Fi's name.
- Results that can't be added in time order (the clock was put back) are kept apart in a `held-` folder in the logs folder, and the system log says where.

### Moving to another computer

Every edition uses the same settings files and folders, so a profile moves to another computer, or another edition, with its history. On the old computer, make a [Viewer export](Viewer#make-a-viewer-export) covering the days to keep (`droptrace export viewer --days 90`). On the new one:

```bash
sudo droptrace import droptrace-viewer.zip    # a new profile named after the old computer (--name NAME for another)
droptrace --profile office-pc check           # its settings, and any this edition doesn't use
sudo droptrace profile use office-pc          # carry on monitoring it here
```

In the desktop app, **Profiles** (top right), then **Import…**, does the same: pick the ZIP, check the name, and approve the administrator prompt.

- Its logs are copied byte for byte, and every file must match the export's manifest (SHA-256), or nothing is imported. The manifest is kept beside them as `imported.json`, and the system log notes the import.
- Its settings come too, except what a Viewer export never holds: the web page's settings and login, the alert channels and `LOG_DIR`. Set those again on the new computer. If the old computer was in another time zone, `TIMEZONE` is set to it, so the times show as they were recorded.
- Settings this edition can't use are kept, and `check` lists them.
- Its own `KEEP_DAYS` applies from now, as it did on the old computer.
- Reports name each computer that recorded the period, from the logs: "office-pc until 4 Dec 2026 09:12, then laptop".
- In Docker, unzip the export on the host instead ([Docker profiles](Docker#profiles)).

## Where files go



| | Linux | Windows |
|---|---|---|
| Config | `/etc/droptrace/profiles/<profile>/` | `C:\ProgramData\DropTrace\profiles\<profile>\` |
| Active profile's name | `/etc/droptrace/profile` | `C:\ProgramData\DropTrace\profile` |
| Web page certificate (self-signed) | `/etc/droptrace/web-cert.pem`, `web-key.pem` | `C:\ProgramData\DropTrace\web-cert.pem`, `web-key.pem` |
| Logs and data (the service's; readable by the `droptrace-logs` group) | `/var/log/droptrace/<profile>/` | `C:\ProgramData\DropTrace\logs\<profile>\` |
| Program | `/usr/local/bin/droptrace` (and `droptrace-gui`; OpenRC, runit and SysV services run `/usr/local/lib/droptrace/droptrace-service`) | `C:\Program Files\DropTrace\` (`droptrace.exe`, `droptrace-gui.exe`, `WebView2Loader.dll`) |
| Service | `/etc/systemd/system/droptrace.service`, `/etc/init.d/droptrace` or `/etc/sv/droptrace/` | Windows service `droptrace` |
| Service output (OpenRC, SysV) | `/var/log/droptrace.service.log` | Event log: Application, source `droptrace` |
| Docker | `/config/profiles/<profile>/` (optional, read-only), logs in `/data/<profile>/`, the web page's certificate in `/data`; `DT_PROFILE` picks the profile ([Docker](Docker#profiles)) | |
| Desktop app in user mode (Flatpak) | `~/.config/droptrace/profiles/<profile>/`, logs in `~/.local/state/droptrace/<profile>/` | |

`<profile>` is `default` unless you've made others ([Profiles](#profiles)). The log folder also holds `.status.json` (the service's live state, which the desktop apps and `droptrace status` read; never holding secrets), `.speedtest.json` (a speed test the service is running, or its last), `baseline.json` (the [baseline](#baseline)) `speedtests.json` (the last 200 [speed tests](Dashboard-and-Exports#speed-test)) `networks.json` (the networks the profile remembers, for the [wrong-network warning](#profiles)) and `.settings.json` (the settings and version the monitor last started with, to log what changed: never a secret's value). The config folder also holds `.changes.json`: how and by whom settings were last saved or DropTrace installed (the names of the settings only), which the monitor reads when it starts.

On Windows, Windows itself keeps a few registry entries any installed program has (the service, the Apps & features entry, the event log source, the PATH). Settings are never kept in the registry.


---
_The short version is in the repository: [docs/configuration.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/configuration.md)._
