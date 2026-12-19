# Troubleshooting

Problems seen on installed systems, with what you'll see, why it happens and what to do. The [short version](https://github.com/PaulTizzone/droptrace/blob/main/docs/troubleshooting.md) is in the repository. Edition-specific problems are in [Server](Server#troubleshooting), [Windows](Windows#troubleshooting) and [Viewer](Viewer).

## Docker: the container stops with "permission denied" on `/data`

**You see** the container stop a second or two after `docker compose up -d`. `docker ps -a` shows it as exited, and `docker logs droptrace` says:

```
droptrace: error: can't use LOG_DIR /data/default: mkdir /data/default: permission denied
```

(The profile name in the path is whichever profile the container runs: `default` unless `DT_PROFILE` says otherwise.)

**Why.** The container runs as its own root, with every capability dropped except `NET_RAW` and `NET_BIND_SERVICE` ([Docker: Settings and data](Docker#settings-and-data)). Without `CAP_DAC_OVERRIDE`, that root is treated like any other user for file permissions: it can write only to files and folders it owns, or that the permissions open to everyone. `./data` is mounted into the container as `/data`, so if your own user (say uid 1000, mode 755) owns it, the container can't make the profile's folder inside it.

**When it happens.** Only when the folder was made by someone other than root before the container first ran:

- you ran `mkdir data` (or `mkdir -p data/work`) as yourself before `docker compose up`. Docker's own bind-mount creation makes `./data` as root, so the [quick start](Docker#quick-start) never hits this;
- you made a new profile's `./data/<profile>/` folder as yourself ([Profiles](Docker#profiles));
- you unzipped a [Viewer export](Viewer#make-a-viewer-export) into `./data/<profile>/` as yourself. The same cause applies to the log files: the container can't append to files your user owns unless the permissions allow everyone to write. This case hasn't been tested.

**Fix.** Make the folder root's, then start the container again:

```bash
docker compose down
sudo chown -R root:root ./data
docker compose up -d
```

`docker compose up -d` should show it `healthy` in `docker ps` after about 30 seconds.

**Avoiding it:**

- Let Docker make `./data` on the first start (don't make it yourself). If you already made an empty one, `rmdir ./data` first.
- Make profile folders and bring files in with `sudo`: `sudo mkdir -p data/work`, `sudo cp -r export/logs/. data/work/`. They're root's from the start.
- Don't `chown` the folder to your own user to read the logs. Reading is fine as it is: root's files are readable by everyone unless you changed that. To copy a profile out, `sudo cp -r` it, or use the web page's exports.

**Or run the container as your user.** Uncomment `user:` in `docker-compose.yml` with your IDs and keep the folder yours: see [Running as another user](Docker#running-as-another-user). The page then needs ports of 1024 or above, and the host has to let your group use ping sockets (next section).

## Docker: "can't open an ICMP socket" as another user

**You see**, with `user:` set in `docker-compose.yml`, the container stop straight away, and `docker logs droptrace` says:

```
droptrace: error: can't open an ICMP socket: run as root or with the CAP_NET_RAW capability (in Docker as root, don't drop NET_RAW), or let this user's group use ping sockets (sysctl net.ipv4.ping_group_range; with Docker's host networking, the host's)
```

**Why.** Docker gives a container run as a user other than root no capabilities at all, even those in `cap_add` (they only reach its bounding set). Without `CAP_NET_RAW` DropTrace pings and traces through the kernel's unprivileged ping sockets, which only groups in `net.ipv4.ping_group_range` may open. With host networking that's the host's setting. systemd sets it to every group (`0 2147483647`) on most distros; the kernel's own default (`1 0`) lets no group in, and some containers (LXC, for one) show it as `65534 65534` when it's off.

**Fix.** On the host, allow the group in `user:` (1000 here), then start again:

```bash
sysctl net.ipv4.ping_group_range          # what it is now
echo 'net.ipv4.ping_group_range = 1000 1000' | sudo tee /etc/sysctl.d/90-droptrace.conf
sudo sysctl --system
docker compose up -d
```

Use `0 2147483647` instead to allow every group (what most distros do). Or run the container as root: comment `user:` out again and give `./data` back to root (`sudo chown -R root:root ./data`).

A page on port 443 or 80 fails the same way for a non-root user (`ports below 1024 need root or the NET_BIND_SERVICE capability` in the log; the monitor keeps running): set `DT_WEB_PORT: "8443"` and `DT_WEB_REDIRECT_PORT: "8080"`.

## Every TLS check fails with "certificate not trusted"

**You see** `TLS` lines in the raw log like `1.1.1.1:443 connect 9.8, handshake failed (certificate not trusted)` for every address, and **TLS failing** events (Overview, Details, alerts), while the `TCP` lines show the connections opening.

**What it measured:** the connection opened and the server end answered the handshake, but with a certificate whose issuer this computer doesn't trust. The TLS checks verify certificates as a browser does, against the system's own trusted certificates (Windows' certificate store; on Linux the distribution's bundle, such as `/etc/ssl/certs`; in the Docker image, the bundle built into it).

**Causes:**

- A firewall, proxy or security product that inspects HTTPS (common on work networks, and in some antivirus suites and parental filters) answers in the server's place with a certificate of its own. Browsers on managed computers trust it because the organisation installed its certificate; the Docker image and some services don't use that store.
- `certificate expired or not yet valid` on every check: the computer's clock is wrong. The raw log's `CLOCK` line says whether it's synchronised.
- `certificate for another name`: a `TLS_CHECKS` entry whose certificate doesn't cover the name or address given (an IP address needs a certificate that lists it, as 1.1.1.1's and 8.8.8.8's do).

**Fix:**

- If the inspection is meant to be there, add its issuing certificate to the system's trusted certificates: on Windows, Local Computer → Trusted Root Certification Authorities (`certlm.msc`); on Debian and Ubuntu, copy it to `/usr/local/share/ca-certificates/` and run `sudo update-ca-certificates`; on RHEL and Fedora, `/etc/pki/ca-trust/source/anchors/` and `sudo update-ca-trust`. Restart the service afterwards.
- Or point `TLS_CHECKS` at addresses the inspection leaves alone, or turn the checks off (`TLS_EVERY=0`): the TCP checks still show whether connections open.
- For the clock, see [Windows: Clock says "unknown"](#windows-clock-says-unknown-windows-time-only-runs-while-it-syncs) or turn on NTP (`timedatectl set-ntp true`).

## Linux desktop app: "This account can't read DropTrace's logs yet"

**You see** a grey tray icon and an empty dashboard, with one of these at the top:

| Message | What it means |
|---|---|
| "This account can't read DropTrace's logs yet" | The account isn't in the `droptrace-logs` group, which reads the logs. The install adds only the account that ran it (the one behind `sudo`). |
| "Log out and back in to see DropTrace's logs" | It was added to the group after it logged in. Linux gives a process its groups at login, so the new group only counts from the next login (or a restart). |
| "This account can't read DropTrace's logs" | It's in the group, and the log folder still refuses it: its permissions were changed by hand, or by a tool. |
| "Only administrators can read DropTrace's logs on this machine" | `LOGS_READABLE_BY=admins` is set, on purpose: only root and the service read them. |

**Fix:** for the first, press **Give access** (an administrator's password) or run `sudo droptrace logs-access` from that account, then log out and back in once. For the second, log out and back in. For the third, `sudo droptrace restart` sets the folders' and files' permissions again. For the last, set `LOGS_READABLE_BY=users` if every local account (in the group) should see them, or use `sudo droptrace status`.

## Linux desktop app: Install update says "the downloaded program won't run on this machine"

**You see** this, after typing the administrator's password at Install update (the dashboard's banner, Settings' Updates or the tray menu), and DropTrace stays on the old version:

```
droptrace: nothing was changed: the downloaded program won't run on this machine (exit status 1)
```

The system log has `UPDATE FAILED … the downloaded program won't run on this computer; nothing was changed`.

**Cause:** in v0.5.1-beta and earlier. The update runs through pkexec, which marks the programs it starts (`PKEXEC_UID`). Before installing, the updater runs the downloaded program once to check it starts, and that run kept the mark, so the new program took itself for one the app had started through pkexec and refused (through pkexec it does only the desktop app's own admin commands). The release's signature had been checked, and nothing was changed.

**Fix:** the update is done by the version already installed, so update once in a terminal: `sudo droptrace update`. From the next version, Install update in the app works. `sudo droptrace update` and Windows' Install update were never affected (#86).

## Windows: Clock says "unknown (Windows Time only runs while it syncs)"

**You see** `Clock: unknown (Windows Time only runs while it syncs)` in `droptrace status`, or the same beside **Clock** in the Details tab. Sometimes it's `Windows Time hadn't synchronised yet: checked again in 10 minutes`.

**Cause:** DropTrace asks Windows Time (`w32tm /query /status`, every 10 minutes) whether the clock is synchronised. On most Windows desktops Windows Time is a trigger-start service: it starts when it's time to sync (and when the network changes), syncs within seconds, and stops again. While it's stopped, `w32tm` answers "The service has not been started (0x80070426)", which says nothing about the clock, so DropTrace says it doesn't know rather than guess. Windows logs each sync in the System event log (Time-Service events 35 and 37) if you want to see when it last did.

Just after Windows Time starts, and before its first sync, it says the clock isn't synchronised. In v0.5.1-beta and earlier, a check at that moment logged "clock not synchronised", and the Overview kept saying "clock not synced" until a later check caught Windows Time running and synced. DropTrace now believes "not synchronised" only when two checks in a row, 10 minutes apart, say so (#88).

**Fix:** nothing is wrong. To see Clock say synchronised, sync once: **Settings > Time & language > Date & time > Sync now**, or `w32tm /resync` as an administrator. A clock that really isn't synchronised (time sync turned off, or no time source) shows in red as `NOT synchronised` with Windows Time's reason, and raises the `clock not synced` event (`EVENT_CLOCK_NOT_SYNCED`).

## A LAN address never answers

**You see** `droptrace check` say `LAN address 192.168.1.2 (modem) didn't answer 3 pings`, or that address's box on the dashboard's path stays red with no reply, for an address in `LAN_ADDRESSES`.

**Why.** A modem's management address is often on a network of its own, not your LAN's. Your computer sends traffic for it to the router, and what happens next depends on the router:

- Many routers send it out of their WAN port, where the modem answers.
- Some send it into the ISP's network instead (with PPPoE, or when the WAN side is numbered differently), where nothing answers.
- Some need a setting or a static route to the modem's address before they pass it.
- A modem in bridge mode may not answer pings at all, or only on an address of its own.

**Fix.**

1. From the same computer, open the address in a browser (`http://` and the address). If the modem's status page doesn't load either, the router isn't passing the traffic.
2. Look in the router's settings for access to the modem, or a static route to its address (the router's manual names it); the router's support pages may say whether it can.
3. Otherwise take the address out of `LAN_ADDRESSES` (Settings → Router & route, or `droptrace set LAN_ADDRESSES=`). An address that wasn't answering reliably in the 10 minutes before a dropout (30+ pings, 80% answered) plays no part in its verdict, so leaving it in does no harm, but it adds a red box to the path and an unreliable entry to each dropout's evidence.

## Ookla: Settings or `droptrace check` says it can't use Ookla's Speedtest CLI

**You see** one of these, in Settings, Speed test (with **Ookla** on), on the speed test card, or from `droptrace check`:

- `Ookla's Speedtest CLI from winget isn't used: winget lets the account that installed it change it`
- `Ookla's Speedtest CLI can't be used: … can be changed by <an account>, so DropTrace won't run a program from there`
- `/usr/bin/speedtest isn't Ookla's Speedtest CLI (it says "Unknown option --version")`
- `Ookla's Speedtest CLI isn't installed`, though you've just installed it

**Why.** DropTrace's service runs the CLI with its own rights, so it runs it only from fixed places that only administrators can change ([Hardened installs](Hardened-and-Managed-Installs#outbound-connections)). Each message is one of the ways a copy falls outside that:

- **winget** (`winget install Ookla.Speedtest.CLI --scope machine`) puts `speedtest.exe` under `C:\Program Files\WinGet\Packages\`, where the `CREATOR OWNER` permission inherited from Program Files gives the account that ran winget full control of it. That account's ordinary, non-elevated programs could replace it. An `icacls /reset` fixes the file, but the next `winget upgrade` or reinstall puts the permission back (tested 12 December 2026), so DropTrace doesn't use winget's copy at all.
- **Copied in by hand** into a folder an ordinary account owns or can write to, or with permissions copied from such a folder: the same risk.
- **Another program named `speedtest`**: Fedora's own `speedtest` package (what `dnf install speedtest` gives on Fedora) and the unofficial Python `speedtest-cli`. DropTrace asks the program its version and refuses anything that doesn't answer as Ookla's CLI version 1.
- **Just installed**: Settings looked when it opened, and keeps the answer for up to a minute.

**Fix.**

- winget: `winget uninstall Ookla.Speedtest.CLI`, then install the zip as [Installing Ookla Speedtest CLI](Installing-Ookla-Speedtest-CLI#windows-the-zip-in-powershell) shows.
- Can be changed by someone: remove that copy and install it as the [install page](Installing-Ookla-Speedtest-CLI) shows for your system.
- Another program: `sudo dnf remove speedtest` (Fedora) or remove the `speedtest-cli` package, then [the download](Installing-Ookla-Speedtest-CLI#any-linux-the-download).
- Just installed: press **Check again** beside **Ookla's Speedtest CLI** in Settings, Speed test.

## Email alerts: "the mail server refused the sign-in"

**You see** `✗ the mail server refused the sign-in: 535 …` from **Send a test** in an email channel's dialog, from `droptrace test-alert`, or in an `ALERT failed (channel N, …)` line in the day's events log.

**Why.** Most mail providers no longer accept your normal account password from another program:

- **Gmail** accepts only an **app password**, which needs 2-Step Verification on the account. Your normal password gets `535 5.7.8 Username and Password not accepted`, and an account with 2-Step Verification but no app password often gets `534 5.7.9`.
- **Outlook.com, Hotmail and Live** stopped taking any password for SMTP in September 2024: only OAuth, which DropTrace doesn't do.
- **Microsoft 365** turns password sign-in for SMTP (SMTP AUTH) off by default for existing organisations from the end of December 2026; an admin can still turn it on for now.
- Elsewhere: a mistyped user name (most providers want the full address), or a provider that needs an app password of its own.

**Fix.**

- Gmail: turn on 2-Step Verification, make an app password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), and type it as the channel's password (the spaces don't matter), with your full Gmail address as the user name.
- Outlook.com or Hotmail: send through another provider, your ISP's mail server, a mail relay service or your own server; or use an [ntfy channel](Alerts#ntfy) instead.
- Microsoft 365: ask the admin whether SMTP AUTH is allowed for your mailbox, or use another way above.
- Other providers: make an app password in the account's security settings.

The other email errors, and what each means: [Alerts](Alerts#when-it-fails).

## Web page: two-step sign-in says "Wrong code"

**Causes:**

- **The clocks.** The code depends on the time: the machine running DropTrace and the phone must both be within about 30 seconds of the right time (one code either side is accepted). `droptrace status` shows whether the machine's clock is synchronised (Clock); on Windows see [Clock says "unknown"](#windows-clock-says-unknown-windows-time-only-runs-while-it-syncs). On the phone, turn on automatic date and time. Most authenticator apps can't correct a phone's clock themselves.
- **A code used twice.** Each code works once, and once a code is used, the ones before it stop working too. "That code was already used" means waiting for the next one (up to 30 seconds).
- **The wrong account in the app.** Set up again with a second machine or profile, the app may hold more than one DropTrace entry: the one for this page is named after its user and machine (`DropTrace (paul@nas)`). An entry left from an earlier setup gives codes that never match.
- **A recovery code that was already used**, or typed with a letter mistaken: they use no `i`, `l`, `o`, `0` or `1`. "Couldn't be used (DropTrace's system log says why)" means the record of used codes (`.web-mfa.json` in the logs folder) couldn't be read or written: the system log's `WEB LOGIN FAILED` line names the problem.

**Lost the phone, or the codes never match:** sign in with a recovery code, then **Turn off…** or set it up again. Without one, on the machine: `sudo droptrace web-mfa off` (an administrator's PowerShell on Windows; in Docker, take the `DT_WEB_TOTP_SECRET` and `DT_WEB_RECOVERY_CODES` lines out and `docker compose up -d`). Then set it up again with the new phone.

**Locked out after wrong codes:** wrong codes count towards `WEB_LOGIN_ATTEMPTS` like wrong passwords; `sudo droptrace restart` clears the lockout.
