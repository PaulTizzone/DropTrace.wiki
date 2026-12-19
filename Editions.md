DropTrace's programs are one Go program, and each edition builds on the one before it: the **CLI** is the monitor and the analyser, the **server** is the CLI installed as a service (with alerts, and the web page if you want it), the **desktop app** is the server plus a window, tray icon and notifications, and the **Viewer** is the analyser and window without the monitor. So they all measure, work out verdicts, write logs and make reports with exactly the same code. Every edition writes the same [daily log files](https://github.com/PaulTizzone/droptrace/blob/main/docs/log-format.md) and reads the same settings, so you can move from one to another without losing the history, and a Viewer export moves a profile to another computer (`droptrace import`; [Moving to another computer](Configuration#moving-to-another-computer)).

| Edition | Built from | Packaged as |
|---|---|---|
| [CLI](#cli) | The monitor (engine) and the analyser | One portable file; in every install |
| [Server](#server) | The CLI, installed as a service, with alerts and the web page | A Linux service, a Windows service, [Docker](#docker) |
| [Desktop app](#desktop-app) | The server, plus the window, tray icon and notifications | The Windows MSI, the Linux desktop install; [Flatpak](#flatpak) planned |
| [Viewer](#viewer) | The analyser and the window, without the monitor | An MSI, .deb, .rpm, Arch package or Flatpak, or a portable `.exe` or AppImage; `droptrace viewer` in every edition |

`droptrace version` names the edition that's running, and so does the first line of each day's log: `cli` for a command, `server` for the installed monitor, `gui` for the desktop app (when it runs the monitor itself) and `viewer`. The [features table](#features-by-edition) compares them side by side. What one packaging can't do (the Flatpak can't trace the route) is a limitation of that packaging, not another edition.

## Which one?

| You want | Use |
|---|---|
| Evidence for your ISP from a home PC or laptop, with a window to look at | [Desktop app](#desktop-app) |
| A small always-on box (Pi, VM, container) you check from any browser | [Server](#server), installed or in [Docker](#docker) |
| The monitor on a machine with no desktop, driven by commands | [Server](#server), with its web page off |
| To try it, or make a report, with nothing installed | [CLI](#cli) |
| A quick check, or a machine you can't install a program on | [CLI](#cli) (portable, nothing installed) |
| To look at someone else's logs, installed or portable | [Viewer](#viewer) |
| Config files made in advance, e.g. to copy onto a server over SSH | [Configurator](#configurator) |
| Many managed machines (RMM, EDR, application control) | The Windows MSI or the Linux server, as in [Hardened and managed installs](Hardened-and-Managed-Installs) |

Only one DropTrace runs on a machine.

## CLI

The [`droptrace` command](https://github.com/PaulTizzone/droptrace/blob/main/docs/commands.md): one file with no dependencies, and part of every install. It's how you change settings (`droptrace set`), check them, make reports and run every export from the command line (`droptrace export pdf|zip|csv|txt|log|hits|viewer`).

- **Does:** everything the monitor does (several targets, your router and the ISP's hops, traceroutes, IPv6, DNS, TCP and public IP checks, baseline, event rules, incidents, verdicts, speed test, profiles), while `droptrace run` is open in a window (Ctrl+C stops it).
- **Doesn't:** record when nobody's running it. Install it as the [server](#server) for that.
- **Get it:** `droptrace-linux-<cpu>` or `droptrace-windows-<cpu>.exe` from a release, or any install's `droptrace`.
- **More:** [Commands](https://github.com/PaulTizzone/droptrace/blob/main/docs/commands.md), [Configuration](Configuration).

## Server

The CLI installed as a service (systemd, OpenRC, runit or SysV on Linux; a Windows service), recording from boot. It sends [alerts](Alerts) to your phone or email, and its read-only web page shows the [dashboard](Dashboard-and-Exports) and every download in any browser, over HTTPS (a self-signed certificate, or your own) with a login.

- **Does:** everything the CLI does, all the time, plus alert channels, the dashboard as a web page and optional [Prometheus metrics](Dashboard-and-Exports). Signed in, the page can change the settings too ([Settings from the web page](Server#settings-from-the-web-page); systemd or Windows), or it can be read-only (`WEB_SETTINGS=off`): settings are always changed in the files or with `droptrace set` too.
- **Runs as:** its own `droptrace` user on Linux, with only the two capabilities it needs; the virtual account `NT SERVICE\droptrace` on Windows.
- **Opens:** nothing until the web page is turned on; then port 443 (and 80, which only redirects to HTTPS), or 80 with `--http`. Keep it on a trusted network.
- **Get it:** `install.sh` on Linux (`--server` turns the web page on); the MSI with `TRAY=0` on Windows (`WEB_PORT=443` turns the web page on), or `droptrace install --no-tray`.
- **More:** [Server install](Server), [Windows](Windows).

### Docker

The server in a container (`ghcr.io/paultizzone/droptrace`, amd64, arm64 and armv7), on a Linux host with host networking, with the web page on.

- **Does:** what the server does. Settings come from `DT_` environment variables or a read-only `/config` folder; each container monitors one profile (`DT_PROFILE`).
- **Runs as:** root inside the container by default, with every capability dropped except the two it needs, no-new-privileges, a read-only filesystem and resource limits ([why](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md)); or [as a user of your own](Docker#running-as-another-user), with no capabilities.
- **Doesn't run on:** Docker Desktop (Windows or macOS), which has no real host networking.
- **Get it:** the repository's `docker-compose.yml`, or one made by the [Configurator](#configurator).
- **More:** [Docker](Docker).

## Desktop app

The server, plus a **tray icon** that shows the connection's state and sends notifications, a **dashboard window** (the same page as the server's), a **welcome wizard** on first launch and a **Settings page** that edits the config for you, asking for an administrator to save.

- **Does:** everything the server does, plus notifications, the Settings page and event rule editor, Re-measure, and speed test and profile buttons. No open ports unless you also turn on the web page.
- **Windows:** the MSI (`DropTrace-vX.Y.Z-x64.msi` or `-arm64.msi`), with options for silent installs (`TRAY=0` installs the server without the tray icon). A portable ZIP runs it without installing. Windows 10, 11 and Server 2016 or later; also watches network adapters and Wi-Fi. [Windows](Windows).
- **Linux:** `install.sh --gui`, with GTK 3, WebKitGTK 4.1 and Ayatana AppIndicator. Saving asks for an administrator's password through polkit. [Desktop app (Linux)](Desktop-App-Linux).

### Flatpak

Planned, after v1.0: the Linux app in **user mode**. The monitor runs inside the app as you, with your own folders and no service or admin prompts. It can be tried now with `DT_USER_MODE=1` ([details](Desktop-App-Linux#user-mode-for-the-flatpak)).

## Scripts

> [!NOTE]
> **Planned, not available.** The scripts will be a lighter version of the app, for network stability monitoring only, written from scratch near v1.0. The RMM scripts will be designed last, to work with them ([Scripts](Scripts)).

## Viewer

The analyser and the dashboard's window without the monitor: a read-only copy of the dashboard for logs that came from somewhere else: a Viewer export from any edition, an evidence ZIP, or a folder or archive of logs. Install it or run it portable; no service runs, and it needs no admin rights.

- **Does:** the dashboard's Overview, Details, Logs and Export tabs for the file it opens, including the PDF report, and checks the export's files against its checksums. Settings, profiles and anything live are left out.
- **Windows:** its MSI (`DropTrace-Viewer-vX.Y.Z-x64-setup.msi`, for you alone or everyone) or the portable `droptrace-viewer-windows-amd64.exe` (or `-arm64`), in its own window (in the browser where WebView2 is missing). **Linux:** a `.deb`, `.rpm` or Arch package, or the portable `DropTrace-Viewer-vX.Y.Z-amd64.AppImage` (or `-arm64`), in your browser, served on this computer only while it's open; or the Flatpak, in its own window. Every edition also has `droptrace viewer`.
- **More:** [DropTrace Viewer](Viewer).

## Configurator

Not an edition, but part of the set: a web page at <https://paultizzone.github.io/DropTrace/configurator/> with the desktop app's Settings page. It makes or updates `droptrace.conf`, `events.conf`, `report.conf`, or a Docker Compose file, to copy onto a machine. It runs entirely in your browser (the program built as WebAssembly), and never handles passwords or other secrets.

- **More:** [Configurator](https://github.com/PaulTizzone/droptrace/blob/main/docs/configurator.md).


### Features by edition

Each edition builds on the one before it ([details](Editions)).

| | CLI | Server | Desktop app | Viewer |
|---|:---:|:---:|:---:|:---:|
| Built from | Monitor + analyser | CLI as a service, with alerts and web page | Server + window and tray | Analyser + window, no monitor |
| Packaged as | One portable file, in every install | Linux service, Windows service, Docker | Windows MSI, Linux desktop install | Portable `.exe`, AppImage |
| Records all the time, from boot | While `droptrace run` is open | ✓ | ✓ | |
| Internet targets pinged | Several | Several | Several | |
| Router and ISP hops pinged | ✓ | ✓ | ✓ | |
| Traceroutes (scheduled, and at each dropout and recovery) | ✓ | ✓ | ✓ | |
| IPv6, DNS, TCP and public IP checks; CGNAT check | ✓ | ✓ | ✓ | |
| Network adapter and Wi-Fi monitoring | Windows, Linux | Windows, Linux | Windows, Linux | |
| Baseline of your connection | ✓ | ✓ | ✓ | |
| Event rules, incidents and verdicts (where it broke) | ✓ | ✓ | ✓ | Shows them¹ |
| Alert channels (webhooks, email) | While it runs | ✓ | ✓ | |
| Desktop notifications and tray icon | | | ✓ | |
| Dashboard | | Web page, when it's on | Window | Window or browser |
| Settings page and welcome wizard | | | ✓ | |
| Speed test | ✓ | ✓ | ✓ | |
| Profiles (one set of settings and logs per network) | ✓ | ✓² | ✓ | |
| Shared daily logs | ✓ | ✓ | ✓ | Reads them |
| ISP fault report (PDF), evidence ZIP, AI analysis export, CSV | ✓ | ✓ | ✓ | ✓ |
| Viewer export | ✓ | ✓ | ✓ | ✓ |
| Opens a network port | | Only with the web page on (HTTPS; on in Docker) | Only if you turn on the web page | Linux: this computer only, while open |
| Needs root / administrator to install | Nothing to install | ✓ (Docker: Docker) | ✓ | |
| Linux · Windows · macOS | ✓ · ✓ · | ✓ · ✓ · | ✓ · ✓ · | ✓ · ✓ · |

¹ Read from the logs it opens.
² In Docker, one profile for each container (`DT_PROFILE`).


---
_The short version is in the repository: [docs/editions.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/editions.md)._
