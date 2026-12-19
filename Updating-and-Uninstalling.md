Every edition is released together, from one tag, with one version number. Updating keeps your settings and never touches your logs. Before v1.0, a new version may store things differently and doesn't convert older files (see [What an update changes](#what-an-update-changes)).

## Updating

**From a test release before v0.4.0-beta** (they were withdrawn), install fresh. Almost every format changed in v0.4.0-beta, and updating an earlier install isn't supported. First copy the log folder somewhere safe if you want to keep the old logs (log format 2, which no release reads), then [uninstall with purge](#uninstalling) and install the latest the usual way.

| Edition | How |
|---|---|
| **Linux CLI, server, desktop app** | `sudo droptrace update`. It downloads the latest release, checks it against the release's signed `SHA256SUMS`, replaces the program (and the desktop app, if it's installed) and restarts the service. `--check` only says whether there's a newer version; `--yes` doesn't ask first (for scripts); `--reinstall` installs the latest release again when you already have it (a repair). Or run the installer again with the same option: `curl -fsSL https://raw.githubusercontent.com/PaulTizzone/droptrace/main/install.sh \| sudo sh -s -- --server` (or `--gui`, or nothing for the CLI). |
| **Docker** | `docker compose pull && docker compose up -d`. To update automatically, run [Watchtower](https://containrrr.dev/watchtower/) or similar, or pin a minor version tag (`:1.0`) to take only bug fixes. |
| **Windows desktop app** | `droptrace update` in PowerShell or Command Prompt run as administrator (the same options as on Linux): it checks the release's MSI and runs it, keeping the tray app's sign-in start (`TRAY`) and the service's account as they were. Or run the newer MSI, or turn on **update checks** (Settings → Updates): the tray app asks GitHub for the latest release when it starts and every six hours, and when there's one, offers **Install update** in its menu. To ask straight away, choose **Check for updates now** in the tray menu or **Check now** in Settings → Updates (turning update checks on also checks straight away). That downloads the MSI and checks it against the release's signed `SHA256SUMS`; then, through UAC, the signature is checked again, the MSI is copied into a folder only administrators can change, checked again there, and run. |
| **Linux desktop app** | `sudo droptrace update`, as above, or from the app: with update checks on, the tray menu shows **Update available**; **Check for updates now** (tray menu) or **Check now** (Settings → Updates) asks straight away. **Install update** asks for an administrator's password (pkexec), runs `droptrace update`, then opens DropTrace again on the new version. |
| **Windows CLI** | `droptrace update` as administrator, as above: it checks and installs the new `droptrace-windows-*.exe` (with the tray app, the portable ZIP's files). Or download the new `.exe` and run its `install` again as administrator. |
| **[Viewer](Viewer)** (portable) | Download the new `droptrace-viewer-windows-*.exe` or AppImage in place of the old one. A newer Viewer opens every older export. |
| **[Viewer](Viewer)** (installed) | Install the new release's MSI or package over it, the same way as the first time ([Get it](Viewer#get-it)). The MSI upgrades in place, for you alone or for everyone, whichever it was installed as. It never checks for updates itself. |
| **Many Windows machines** | Run `droptrace update --yes` from your RMM, or deploy the new MSI with its software deployment (`msiexec /i DropTrace-...-x64.msi /qn TRAY=0`). Either upgrades in place and keeps the settings. |

Update checks are **off by default** (`UPDATE_CHECK`). When it's on, the desktop app checks 20 seconds after it starts and then every six hours, and offers to install a newer release. With the web page on, the service checks too, on the same schedule, for the dashboard's update banner: it only asks GitHub (`api.github.com`) for the latest release's version, downloads nothing and installs nothing (Docker: `DT_UPDATE_CHECK=on`). Otherwise DropTrace asks GitHub only when someone asks: **Check for updates now**, **Check now**, or `droptrace update`.

**The update banner:** while a newer release is out, the dashboard's Overview shows it, in the desktop app and on the web page, until DropTrace is updated (it can't be dismissed). **More info** gives the steps for this install: `sudo droptrace update` on Linux, `droptrace update` in PowerShell as administrator on Windows (or **Install update** in the tray menu), `docker compose pull && docker compose up -d` in Docker, `flatpak update` for the Flatpak; and a link to the release notes. In the desktop app, the banner and More info have **Install update** too, when it can run (not in the Flatpak, or on Windows when the release has no MSI for this computer). The Viewer never checks. Each check is noted in the system log (`UPDATE CHECK`), and so is each update: when it starts (`UPDATE STARTED`), a cancelled administrator prompt (`UPDATE CANCELLED`), a failure and why (`UPDATE FAILED`), and, when the monitor starts again, what was installed (`UPDATED`, or `REINSTALLED` for the same version). The service writes these lines, so an update made while it isn't running (or, on Windows with `LOGS_READABLE_BY=admins`, a step before the installer runs) appears only from the next start: [the system log](https://github.com/PaulTizzone/droptrace/blob/main/docs/logs.md).

`droptrace update` doesn't update Docker or the Flatpak: it says how to (`docker compose pull && docker compose up -d`; `flatpak update`). Run in a copy that isn't installed, it says where to get the new one.

To check what's installed: `droptrace version` shows the version, edition and platform.

### An earlier version

`droptrace update` only moves to the latest release. To install a particular one, give the install script its version: `install.sh --version 0.4.0` on Linux, `install.ps1 -Version 0.4.0` on Windows. Only the X.Y.Z counts, so `0.4.0` finds v0.4.0-beta (give the whole tag if two releases share an X.Y.Z). On Linux an older version is installed over a newer one, with a warning. On Windows it's refused before anything is downloaded, because the MSI won't install over a newer version: uninstall first (the settings and logs are kept), then install. Before v1.0 an older version may refuse files a newer one wrote, and says which ([What an update changes](#what-an-update-changes)).

## What an update changes

Before v1.0, the formats of DropTrace's files can change from one version to the next, and an update doesn't convert them. Each file says which format it's in, so a version that meets a format it doesn't read refuses it and says so, rather than misreading it. The [changelog](https://github.com/PaulTizzone/droptrace/blob/main/CHANGELOG.md) (each release's notes) says when a format changes.

- **Config files** carry a `CONFIG_VERSION` line. A file in another format isn't read or written: the error names the file and what to do (use the version that wrote it, or start again from `droptrace default-config`).
- **State files** beside the logs carry a format number. A `speedtests.json` or `networks.json` in another format isn't read or written over; a `.settings.json` or `.changes.json` in another format isn't compared with (the system log says so) and is replaced; a `baseline.json` in another format isn't used, and the monitor measures the connection again.
- **The install itself** (service account, groups, folder permissions) has a layout number in the config folder (`layout`). The installers refuse an install laid out by another version.
- **Logs are never rewritten**: they're the evidence. Each log file says which [log format](https://github.com/PaulTizzone/droptrace/blob/main/docs/log-format.md#log-format-versions) it uses, and this version reads only its own: days in an older format stay on disk but aren't shown or reported. The dashboard, reports and `status` say which stretch they left out, from when to when, and its format.

From v1.0, updates will upgrade older files themselves, and every version will read the formats before it.

## Uninstalling

| Edition | How |
|---|---|
| **Linux** (any program edition) | `sudo droptrace uninstall` keeps the config and logs; `--purge` deletes them too: everything in `/var/log/droptrace`, including the logs of profiles deleted without `--logs` and a folder a profile used before its `LOG_DIR` changed. A `LOG_DIR` outside `/var/log/droptrace` loses only the files DropTrace wrote there, and only while a profile still points at it: an outside folder no profile uses any more is left for you to delete. Or `curl -fsSL .../install.sh \| sudo sh -s -- --uninstall --purge`. |
| **Linux desktop app only** | `sudo droptrace desktop-uninstall` removes the app and leaves the service. |
| **Docker** | `docker compose down`, then delete the folder (the logs are in `./data`). |
| **Windows** | **Settings → Apps → Installed apps → DropTrace → Uninstall**. The config and logs in `C:\ProgramData\DropTrace` are kept, unless you uninstall with `msiexec /x <msi> PURGE=1`. Each person's dashboard window cache (`%LOCALAPPDATA%\droptrace`) and Welcome Wizard marker are left for them to delete ([why](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md#uninstalling-leaves-whats-in-each-persons-own-folders)). Everything else (the service, programs, shortcuts, PATH entry, event log source) is removed. |
| **[Viewer](Viewer)** (portable) | Delete the file. It keeps nothing else. |
| **[Viewer](Viewer)** (installed) | Windows: **Settings → Apps → Installed apps → DropTrace Viewer → Uninstall** (an install for everyone needs an administrator). It takes its Start menu entry and Open with entries with it. Linux: `sudo apt remove droptrace-viewer`, `sudo dnf remove droptrace-viewer`, `sudo pacman -R droptrace-viewer`, or `flatpak uninstall --delete-data io.github.paultizzone.DropTrace.Viewer` (`--delete-data` also removes the GPU's shader cache, the only thing it keeps). It keeps no settings or logs. |


---
_The short version is in the repository: [docs/updating.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/updating.md)._
