<!-- DropTrace links to this page by name (engine.OoklaGuideURL: Settings, the setup wizard, `droptrace check`). Don't rename it or the app's link breaks. -->
# Installing Ookla Speedtest CLI

DropTrace can run Ookla's **Speedtest CLI** as a speed test provider ([what it does](Dashboard-and-Exports#ookla-speedtest)). DropTrace never includes, downloads or installs it, because Ookla's licence doesn't allow passing it on. You install it yourself, with the steps below.

> **Tested 12 December 2026** with Speedtest CLI **1.2.0.84**, the version Ookla offered then. Ookla's packages change: if a step below no longer works, Ookla's own pages are the reference:
> - [Speedtest CLI downloads and install steps](https://www.speedtest.net/apps/cli)
> - [EULA](https://www.speedtest.net/about/eula), [Terms of Use](https://www.speedtest.net/about/terms), [Privacy Policy](https://www.speedtest.net/about/privacy)

Ookla's licence is for **personal, non-commercial use on a personal computer**. For a business, an MSP or an RMM deployment, use Cloudflare or LibreSpeed instead.

## Where DropTrace looks

DropTrace runs the CLI only from these places, and only if nobody but administrators can change it or the folders above it. It never searches `PATH`.

| System | Where |
|---|---|
| Linux | `/usr/bin/speedtest` (Ookla's packages), `/usr/local/bin/speedtest` (the download) |
| Windows | `C:\Program Files\Ookla\Speedtest CLI\speedtest.exe` |

Not in the [Docker image](Docker) or the Flatpak.

## Which way for your system

| System | Way | Tested |
|---|---|---|
| Debian 12 and 13, Ubuntu 22.04 | [Ookla's apt repository](#debian-and-ubuntu-ooklas-apt-repository) | Works |
| Ubuntu 24.04 and newer | [The download](#any-linux-the-download) | Ookla's repository has no packages for 24.04 |
| RHEL 9, AlmaLinux 9, Rocky 9 | [Ookla's rpm repository](#rhel-9-and-its-kin-ooklas-rpm-repository) | Works |
| RHEL 10 and its kin | [The download](#any-linux-the-download) | Ookla's repository has no packages for 10 |
| Fedora | [The download](#any-linux-the-download) | Ookla's repository has nothing for current Fedora, and `dnf install speedtest` installs **another program** of that name (below) |
| Arch, CachyOS, Manjaro | [The AUR](#arch-the-aur) | Works |
| Any other Linux | [The download](#any-linux-the-download) | Works |
| Windows 10, 11, Server | [The zip, in PowerShell](#windows-the-zip-in-powershell) | Works in PowerShell 7 and Windows PowerShell 5.1 |

Then [accept Ookla's terms](#accept-ooklas-terms) and [check it](#check-it).

## Debian and Ubuntu: Ookla's apt repository

Ookla's script adds its repository and signing key; then apt installs it to `/usr/bin/speedtest`:

```bash
curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash
sudo apt install speedtest
```

If apt says `Unable to locate package speedtest`, or the script says the repository `does not have a Release file`, Ookla has no packages for your release: remove what the script added (`sudo rm /etc/apt/sources.list.d/ookla_speedtest-cli.list`, then `sudo apt update`) and use [the download](#any-linux-the-download).

Don't install `speedtest-cli`: that's an unofficial Python program, and DropTrace refuses it.

## RHEL 9 and its kin: Ookla's rpm repository

```bash
curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.rpm.sh | sudo bash
sudo dnf install speedtest
```

If dnf says `Unable to find a match: speedtest`, Ookla has no packages for your release: remove the repository (`sudo rm /etc/yum.repos.d/ookla_speedtest-cli.repo`) and use [the download](#any-linux-the-download).

**Fedora:** don't run `dnf install speedtest`. Fedora's own `speedtest` package is a different program, installed to the same place. DropTrace refuses it (`droptrace check` says "isn't Ookla's Speedtest CLI"). If you've installed it, remove it with `sudo dnf remove speedtest`, then use the download.

## Arch: the AUR

The AUR package `ookla-speedtest-bin` installs Ookla's download to `/usr/bin/speedtest`, checking it against the same checksums as below. With an AUR helper (`yay -S ookla-speedtest-bin` or `paru -S ookla-speedtest-bin`), or by hand:

```bash
git clone https://aur.archlinux.org/ookla-speedtest-bin.git
cd ookla-speedtest-bin
makepkg -si
```

## Any Linux: the download

Ookla's download, checked against its SHA-256, then installed to `/usr/local/bin`, owned by root. For a 64-bit PC (`uname -m` says `x86_64`):

```bash
cd "$(mktemp -d)"
curl -fsSLO https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-linux-x86_64.tgz
echo "5690596c54ff9bed63fa3732f818a05dbc2db19ad36ed68f21ca5f64d5cfeeb7  ookla-speedtest-1.2.0-linux-x86_64.tgz" | sha256sum -c
tar xzf ookla-speedtest-1.2.0-linux-x86_64.tgz speedtest
sudo install -m 755 -o root -g root speedtest /usr/local/bin/speedtest
```

`sha256sum -c` must say `OK`. If it says `FAILED`, the file isn't the one tested here: don't install it. Check Ookla's page for a newer version.

For other processors, change the file name in all three places and use its checksum:

| `uname -m` | File | SHA-256 |
|---|---|---|
| `x86_64` | `ookla-speedtest-1.2.0-linux-x86_64.tgz` | `5690596c54ff9bed63fa3732f818a05dbc2db19ad36ed68f21ca5f64d5cfeeb7` |
| `aarch64` (64-bit Raspberry Pi OS, ARM servers) | `ookla-speedtest-1.2.0-linux-aarch64.tgz` | `3953d231da3783e2bf8904b6dd72767c5c6e533e163d3742fd0437affa431bd3` |
| `armv7l` (32-bit Raspberry Pi OS) | `ookla-speedtest-1.2.0-linux-armhf.tgz` | `e45fcdebbd8a185553535533dd032d6b10bc8c64eee4139b1147b9c09835d08d` |

To remove it: `sudo rm /usr/local/bin/speedtest`.

## Windows: the zip, in PowerShell

Open PowerShell **as an administrator** (right-click Start, **Terminal (Admin)** or **Windows PowerShell (Admin)**), then paste:

```powershell
$zip = "$env:TEMP\ookla-speedtest-1.2.0-win64.zip"
Invoke-WebRequest https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-win64.zip -OutFile $zip
if ((Get-FileHash $zip -Algorithm SHA256).Hash -ne '13E3D888B845D301A556419E31F14AB9BFF57E3F06089EF2FD3BDC9BA6841EFA') { throw "The download doesn't match: don't use it" }
Expand-Archive $zip -DestinationPath "$env:ProgramFiles\Ookla\Speedtest CLI" -Force
Remove-Item $zip
& "$env:ProgramFiles\Ookla\Speedtest CLI\speedtest.exe" --version
```

The last line should print `Speedtest by Ookla 1.2.0.84`. If it says the download doesn't match, the file isn't the one tested here: check Ookla's page for a newer version.

To remove it: `Remove-Item -Recurse "$env:ProgramFiles\Ookla"` in an administrator's PowerShell.

**Not winget.** `winget install Ookla.Speedtest.CLI --scope machine` gives the account that ran it full control of `speedtest.exe` (through the `CREATOR OWNER` permission on `C:\Program Files`). That account's programs could then replace it, and DropTrace's service would run the replacement, so DropTrace doesn't use winget's copy. Resetting the permissions with `icacls` works only until the next `winget upgrade`, which puts them back. If you installed it with winget, remove it (`winget uninstall Ookla.Speedtest.CLI`) and use the zip.

## Accept Ookla's terms

Ookla's CLI won't test until its terms are accepted, once for each account that runs it.

- **Tests you run in a terminal** (`droptrace speedtest --provider ookla`): run the CLI once yourself, `speedtest` on Linux or `& "$env:ProgramFiles\Ookla\Speedtest CLI\speedtest.exe"` on Windows. It shows the terms' links and asks `Do you accept the license? [type YES to accept]`. Type `YES` (in some countries it also asks about GDPR: answer that too). It says `License acceptance recorded` and starts a test, which uses data: press Ctrl+C to stop it if you like. It remembers your answer for your account (on Linux in `~/.config/ookla/speedtest-cli.json`). It has to be a terminal: piping `YES` into it doesn't count.
- **Tests from the desktop app and the dashboard** run as the DropTrace service's account, which nobody can answer for. If you accept the terms, turn on **I've read and accept Ookla's terms** in Settings, Speed test (`SPEEDTEST_OOKLA_ACCEPT=on`). DropTrace then passes `--accept-license --accept-gdpr` with each test. Without it, a test stops and says what to accept and where.

## Check it

- In the app: Settings, Speed test, turn **Ookla** on. **Ookla's Speedtest CLI** shows its version and where it is. If it was installed while the app was open, press **Check again**.
- In a terminal: `droptrace check` says whether it was found and its version, or why it can't be used.

| `droptrace check` says | What to do |
|---|---|
| isn't installed | Install it to one of the places above. |
| can be changed by *someone*, so DropTrace won't run a program from there | Its file or a folder above it can be changed by someone other than administrators. Reinstall it the way above. |
| from winget isn't used | `winget uninstall Ookla.Speedtest.CLI`, then the zip. |
| is the unofficial speedtest-cli (Python) | Remove the `speedtest-cli` package; install Ookla's. |
| isn't Ookla's Speedtest CLI | Another program has the name (Fedora's `speedtest`): remove it; install Ookla's. |
| reads Ookla's Speedtest CLI version 1, and this is 2.x | Look for a DropTrace update. |
