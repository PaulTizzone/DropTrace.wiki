The Viewer shows DropTrace logs from another computer in the same dashboard as the desktop app: **Overview**, **Details**, **Logs** and **Export**, read-only. Use it when the logs were recorded somewhere without a dashboard (the CLI, a server with its web page off, Docker) or when you want to look at them on another machine, or hand them to someone who doesn't have DropTrace installed.

Nothing is sent anywhere, and the files you open are never changed. Install it, or run it portable without installing anything.

## Get it

Download it from the [latest release](https://github.com/PaulTizzone/droptrace/releases/latest).

### Installed

| System | File | Install |
|---|---|---|
| Windows 10/11, Server 2016+ | `DropTrace-Viewer-<version>-x64-setup.msi` (or `-arm64-setup.msi`) | Double-click it. It installs for you alone, with no administrator and no UAC prompt, into `%LOCALAPPDATA%\Programs\DropTrace Viewer`. For everyone on the computer (into `C:\Program Files\DropTrace Viewer`), from an administrator's command prompt: `msiexec /i DropTrace-Viewer-<version>-x64-setup.msi ALLUSERS=1`, or `/qn` too for a silent install |
| Debian, Ubuntu | `DropTrace-Viewer-<version>-amd64.deb` (or `-arm64`) | `sudo apt install ./DropTrace-Viewer-<version>-amd64.deb` |
| Fedora, RHEL, openSUSE | `DropTrace-Viewer-<version>-amd64.rpm` (or `-arm64`) | `sudo dnf install ./DropTrace-Viewer-<version>-amd64.rpm` (openSUSE: `sudo zypper install`) |
| Arch, CachyOS, Manjaro | `DropTrace-Viewer-<version>-amd64.pkg.tar.zst` (or `-arm64`) | `sudo pacman -U DropTrace-Viewer-<version>-amd64.pkg.tar.zst` |
| Any Linux with Flatpak | `DropTrace-Viewer-<version>-amd64.flatpak` (or `-arm64`) | `flatpak install --user DropTrace-Viewer-<version>-amd64.flatpak` |

Open it from the Start menu or your desktop's app menu (**DropTrace Viewer**), or right-click a ZIP, `.tar.gz` or `.tgz` → **Open with** → **DropTrace Viewer**. It's only offered there: installing it never makes it the default app for those files, so double-clicking a ZIP still opens whatever opened it before. It doesn't update itself: install a newer release's file over it ([Updating](Updating-and-Uninstalling)).

What each one is:

- **The MSI** holds the Viewer, WebView2's loader, its icon and the licence, with no service and nothing that needs an administrator. It's a separate program from DropTrace's own MSI, and the two can be installed side by side. Its file name ends in `-setup.msi` so that DropTrace v0.7 and older, which update from any file ending in `-x64.msi`, never take it for an update of DropTrace.
- **The .deb, .rpm and Arch packages** (`droptrace-viewer`) hold the same program as the AppImage, with a menu entry, its icon and the metadata software centres show. So they show the dashboard in your browser, and the Open box needs `kdialog` or `zenity`: apt and dnf install them with it (as recommended packages), and on Arch install `zenity` or `kdialog` yourself (they're listed as optional).
- **The Flatpak** shows the dashboard in its own window (WebKitGTK), like the Windows Viewer. It has no network access and no access to your files: its Open and Save boxes are your desktop's own (through the file chooser portal), and a file you open from the file manager is handed to it alone (the document portal). It keeps nothing on disk but the GPU's shader cache. It runs on Flathub's GNOME runtime, which `flatpak install` fetches the first time.

The packages and the Flatpak aren't signed themselves: like every release file, check them against `SHA256SUMS`, which is signed, or with `gh attestation verify FILE --repo PaulTizzone/droptrace` ([signed build provenance](https://github.com/PaulTizzone/droptrace/blob/main/docs/SIGNING.md)).

### Portable

One file, nothing installed, nothing left behind.

| System | File | To open a file |
|---|---|---|
| Windows 10/11, Server 2016+ | `droptrace-viewer-windows-amd64.exe` (or `-arm64`) | Double-click it and pick the file, or drag the file onto it |
| Linux | `DropTrace-Viewer-<version>-amd64.AppImage` (or `-arm64`) | Make it executable (`chmod +x`, or Properties → Allow executing), then double-click it and pick the file, or run `./DropTrace-Viewer-*.AppImage FILE` |

Releases list each file's SHA-256 in `SHA256SUMS`, with [signed build provenance](https://github.com/PaulTizzone/droptrace/blob/main/docs/SIGNING.md). The Viewer isn't code-signed yet, so Windows SmartScreen may warn the first time (More info → Run anyway); see [Known limitations](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md#releases-arent-code-signed).

Every other edition has the Viewer built in too: `droptrace viewer FILE`.

### If it won't install or start

- **The AppImage won't start** (an error about FUSE): run it with `--appimage-extract-and-run`, or install your distribution's `fuse3` (or `fuse`) package.
- **No Open box** (the AppImage and the .deb, .rpm and Arch packages): picking a file needs `kdialog` (KDE) or `zenity` (GNOME and most others); without either, give the file on the command line.
- **Fedora: `rpm -i` says the package "does not verify: no signature"**: RPM 6 refuses unsigned packages. Install it with `sudo dnf install ./DropTrace-Viewer-….rpm`, which says it skipped the OpenPGP check and installs it; check the file against `SHA256SUMS` first.
- **The Flatpak can't find the GNOME runtime**: add Flathub first (`flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`, or [flathub.org/setup](https://flathub.org/setup) for your distribution), then install the file again.

## Make a Viewer export

On the computer that recorded the logs, make a **DropTrace Viewer export**: a ZIP holding exactly what the Viewer needs.

- **Dashboard** (desktop app or web page): **Export → DropTrace Viewer export (ZIP)**, for the period picked.
- **Command line**: `droptrace export viewer` (the last 7 days), or with a period: `droptrace export viewer --days 30` or `--from 2026-11-01 --to 2026-11-30`. Add `--out FILE` to name it. `--all` exports every day on record instead of a period. `--all-profiles` makes one export for each profile that has logs (`droptrace-viewer-<profile>-….zip`, each in its own profile's time zone) in the folder `--out` names, or the current one; profiles with no logs are skipped, and it can't be used with `--config`. Both can be given together: `droptrace export viewer --all --all-profiles --out ~/exports`.

What's in it:

| In the ZIP | What it is |
|---|---|
| `manifest.json` | What made it, the computer's name, the period, the time zone, and every file's size and SHA-256 |
| `config/` | The settings in use (`droptrace.conf`, `events.conf`) and your [service details](Configuration#service-details) (`report.conf`). Never the web page's password or login, the alert channels, or where the logs were kept |
| `logs/` | The raw and events logs for each day in the period, exactly as stored (finished days stay `.gz`), with the connection's [baseline](Configuration#baseline) and saved speed tests |
| `README.txt` | A note for whoever opens it |

From the web page with no login, the service details are left out, as they are from its other exports.

A Viewer export also moves a profile to another computer: `droptrace import` makes a profile from it, with its settings and logs ([Moving to another computer](Configuration#moving-to-another-computer)).

## Open a file

```bash
droptrace viewer droptrace-viewer-2026-11-01-to-2026-11-30.zip
```

The Viewer opens:

| File | What you see |
|---|---|
| **A Viewer export** | Everything: the same dashboard as the app, with the export's own settings. The Viewer checks every file against the manifest's SHA-256 and says if anything was changed, added or is missing since the export was made. |
| **An evidence ZIP** (Export → Evidence pack) | Everything the logs hold. The settings aren't in an evidence ZIP, so only what the logs record (targets, ping timing, traceroutes, when a dropout counts) is shown, and the rest of the report's "How it was tested" says "not recorded"; the computer's name and your service details come from its summary. |
| **A ZIP, `.tar.gz` or folder of logs** | Whatever is in it. Logs in another log format, such as the old scripts' format 2, are refused, saying which. |

Without a file, it asks for one. **Open another file…** in the Overview's banner opens one in a new Viewer.

**Periods** (Today, 24h, 7 days...) count back from the end of the logs, not from now. Days, the PDF and the other exports use the time zone the logs were written in.

From the **Export** tab you can make every export again from what you're viewing: the PDF fault report, the evidence ZIP, the CSV tables, the summary, the logs, and another Viewer export (which keeps the original computer's name).

### Where it shows

On **Windows** the dashboard opens in its own window (Microsoft Edge WebView2, part of Windows 11 and up-to-date Windows 10). Without WebView2 (Windows Server out of the box), it uses your browser instead, like Linux. WebView2's own files go in the Viewer's temporary folder, so they go when it closes.

The **Flatpak** opens it in its own window too (WebKitGTK), with WebKit's storage and cache kept in memory only. Without a graphical session it falls back to the browser, which can't reach into the Flatpak's sandbox, so use another Viewer there.

Everywhere else on **Linux** (and with `--browser` anywhere) it opens in your web browser, served on `127.0.0.1` only (this computer), on a random port, behind a one-time key in the address: other computers can't reach it, and other people on this computer can't open it without that address. It stops a few minutes after you close the page, or with Ctrl+C. `--no-open` just prints the address, e.g. to open it through an SSH tunnel.

The files are unpacked into a private temporary folder (only DropTrace's own files, by name; links are never followed, and there are size limits so a broken file can't fill the disk), which is deleted when the Viewer closes, or the next time it starts if it couldn't be.

## Limits

- The Overview's path and checks show the connection as the logs end, not now. There's no Settings, speed test or Re-measure.
- The page's clock times use the time zone of the computer you're viewing on; the PDF and other exports use the logs' time zone.
- An export made by a newer DropTrace may not open in an older Viewer: it says so and asks for the newer one.


---
_The short version is in the repository: [docs/viewer.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/viewer.md)._
