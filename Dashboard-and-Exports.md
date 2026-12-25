The web page (on when `WEB_PORT` is set, as a server install does) and the desktop apps' window are **the same dashboard**. The desktop apps show it in their own window, reading this computer's logs directly with nothing listening on the network, with a **Settings** tab. The server serves it over HTTPS, with Settings, Profiles, the speed test and Re-measure too while `WEB_SETTINGS` is on ([Settings from the web page](Server#settings-from-the-web-page)); otherwise read-only. It loads nothing from outside, so it works during a dropout. Light and dark themes follow your system, with a switch in the corner.

| Tab | What's on it |
|---|---|
| **Overview** | Whether the internet is up right now, today's dropouts, the last 24 hours at a glance (uptime, dropouts, time down, latency, loss, jitter), a live view of the path from this machine through your router and the ISP's hops to each target, the measured [baseline](Configuration#baseline) under it (with **Re-measure**), any open incident of medium or worse in the banner, the [speed test](#speed-test) card, latency and loss charts, recent events, the latest DNS / TCP checks, your public IP, and the monitor's own health (service, clock, disk, alerts, Wi-Fi on Windows and Linux). |
| **Details** | Any period from an hour to 90 days, or your own (**Custom**: a day and, if you like, a time at each end, such as 14:00 to 16:30 on one day, or 22:00 one night to 06:00 the next; in the logs' time zone, which the page names beside them; with no time, the whole day). Every number for that period, where the pings stopped, charts of latency, loss, jitter, downtime, DNS and TCP times, each probe on its own (with its pings sent, received and lost), a day-by-day table, **Insights** (incidents by severity, a day × hour map of when downtime and incidents happen, the worst hours, and **Patterns**, once there are 3 or more dropouts: the busy hours of 7–11 pm against the rest of the day (their share of the monitored time, of the dropouts and of the time down, and the loss and latency in each), dropouts that began within 15 minutes of the same clock time on 3 or more different days, and the shortest, middle and longest time from one dropout's end to the next one's start; numbers only, never a cause), **What was measured** (each dropout and event with its times and the replies counted, and no verdicts or causes), every **incident** with its severity, steps, verdict and traceroute (filter by severity), past **speed tests**, the full event log, and any time with no data, with the reason (monitor not running, computer asleep, or the log is in another format). Logs in another [log format](https://github.com/PaulTizzone/droptrace/blob/main/docs/log-format.md#log-format-versions) (such as the scripts' format 2) are left out, with a note saying from when to when (on the Overview too). |
| **Diagnostics** | Your own record of what you tried and what was going on, as a history: [below](#diagnostics). |
| **Logs** | The raw, events and system logs together for any period (Custom as on Details), filtered by kind and searchable, with a button to download exactly what's shown. What happened: events, dropouts, missed pings, failures (what the earlier hits log held), alerts sent. Measurements: every ping round, traceroutes, DNS, TCP, public IP, router and route, speed tests, adapters, Wi-Fi and sleep. DropTrace itself (not in the [Viewer](Viewer), whose exports leave the system log behind): all its own lines, settings changes, updates and update checks, web page sign-ins. |
| **Export** | Every download below, for any period (Custom as on Details). A period that isn't whole days is in the file names to the minute, e.g. `droptrace-report-2026-12-10-1400-to-1630.pdf`. |
| **Settings** | Desktop apps only: see [Windows: Settings](Windows#settings). |

**Profiles** (desktop apps): the button at the top right names the [profile](Configuration#profiles) the window is showing and lists them all, to show, monitor, make, rename or delete one, or **Import…** a [Viewer export](Configuration#moving-to-another-computer) from another computer as a new profile. Showing another profile changes nothing that's monitored: every tab, export and Settings then belong to it, a banner says it isn't being monitored, and **Monitor** switches the service to it (with an administrator prompt). A new profile can go straight into the welcome wizard to fill in its service details. The tray icon always follows the profile being monitored, and names it once there's more than the default; its **Profiles** menu switches too. When the router isn't one of the monitored profile's networks, the banner says so (the [wrong-network warning](Configuration#profiles)), with **Switch to** and **Remember for** buttons. The list also has the switch for [switching automatically](Configuration#switching-automatically); on a new network the banner then offers **Name it** and **Add to a profile**.

## Graphs

Every graph in Details, and the Overview's 24-hour latency and packet loss, opens full screen: click it, or the button at the right of its heading. It's the same in the desktop apps, the web page and the [Viewer](Viewer).

| To | Do |
|---|---|
| Zoom in and out | Drag across the part you want, scroll the mouse wheel, pinch, or **+** and **−** (buttons or keys) |
| Move earlier or later | **←** and **→** (buttons or keys), scroll sideways or with Shift, or drag with two fingers |
| Go back to the period it opened with | **Reset**, or the **0** key |
| Hide or show a line | Click its name. The scale fits the lines left, and at least one stays |
| Close it | **Close**, Escape, or a click outside |

- **How fine it gets:** a graph has up to 720 points, so a 90-day one has a point every 3 hours. Each zoom fetches the shorter period again with finer points, down to one a minute (from about 12 hours). The shortest period is 10 minutes, and it says how far apart the points are. If the finer points can't be fetched, it says why and keeps the ones it has.
- **Zooming stays within the period the graph opened with.** For anything earlier, pick a longer period in Details first.
- **Dots along the top** are dropouts, and incidents of medium severity or worse (a dropout that's part of one is marked once). Point at one for its time and verdict, and click it to see it in Details. Ones too close together are joined, with a count: click to zoom in on them. Incidents caused by DropTrace's own speed test aren't marked.
- **Show this period in Details** sets Details to the zoomed period, so every graph, the incidents and the PDF follow it.
- **Save as image** saves a PNG of what's shown, with its title, period, time zone and line names, always in light colours so it reads well in an email or on paper. The desktop apps ask where to save it; a browser downloads it.
- **Time down each day** opens bigger but doesn't zoom, as it's one bar a day. Downtime has no dots: its bars are the dropouts.
- While it isn't zoomed, an open graph keeps up with new data; zoomed, it stays still.

## Diagnostics

The help desk's first questions, and what you noticed, kept beside what DropTrace measured. The tab has a form at the top and the history below it, newest first by when it happened, each entry with **Edit** and **Delete** (which asks first).

**An entry** (everything but the date optional; an entry shows only what's filled in):

| Part | What it takes |
|---|---|
| When | A date and time (now, to start with), and **Over a period** for an end time too |
| Steps tried | Restarted the modem and router; tried another cable; plugged a computer straight into the router; checked the lights on the NTD, NTU or modem; turned off the other devices on the network; and anything else in your words |
| Conditions | Rain, storm, wind, heat, a power cut, work nearby, a technician's visit, and anything else |
| What was affected | Every device, Wi-Fi only, cabled devices only, or one device |
| The ISP | Reported it to the ISP, with its reference or ticket number; the ISP ran a line test, with what it found in your words |
| What the lights showed | On the NTD, NTU or modem, as you saw them |
| Notes | Up to 2,000 characters, line breaks kept |
| Photos | Up to 4, each with an optional caption (200 characters): of the lights, a damaged cable, the pit outside |

Times are in the logs' time zone, like Details' Custom period. A date in the future, an unknown choice or an empty entry is refused, naming what's wrong. At most 500 entries are kept. An entry can be just a photo.

**Photos:**

- **What's taken:** JPEG and PNG, checked by what's in the file, not its name; up to 10 MB each as sent, 4 an entry, and 500 MB for the profile's photos. An iPhone saves HEIC: share the photo as a JPEG (or set Settings > Camera > Formats to **Most Compatible**). A photo over about 50 megapixels is refused before it's opened.
- **What's kept:** DropTrace's own copy, made by the monitor: decoded and saved again as a JPEG, so none of the EXIF a phone adds goes with it (the GPS location, the camera's make and serial number, the time it was taken), turned the right way up, and at most 2048 pixels on its long edge. The photo you picked isn't kept or changed.
- **Where:** the `diagnostics` folder beside the logs, each named by its SHA-256 (`<sha256>.jpg`). The raw log's `DIAGNOSTICS` line lists the SHA-256 of each photo the entry has after the change (`…; photos sha256 9f86…, 6030…`), so anyone can check a photo in an export against the evidence log (`sha256sum`, or `Get-FileHash` in PowerShell).
- **Changing them:** **Edit** an entry to change a caption or take a photo off. Taking one off, or deleting the entry, deletes DropTrace's copy (the raw log keeps its line).
- **Sending them:** each photo is sent on its own after the entry, so a slow connection shows "Sending photo 2 of 3…". If one is refused (too big, not a JPEG or PNG), the entry and the other photos are still saved, and a message says which wasn't.

**In the reports:** the fault report's first section shows the latest entry (by when it happened) in full under the service details, its photos small, side by side, with each caption under it (the caption is also the photo's description for screen readers; one with no caption is described as "Photo 1 of 2 on your Diagnostics entry of …"), then each earlier one as a dated line ending "(2 photos, in the evidence ZIP)" when it has any (up to 30; all of them are in the evidence pack), headed as the customer's own account. The text report lists the latest entry's captions and where each photo is in the ZIP. An entry whose time overlaps an incident is shown beside it, as "You noted (14 Dec 14:05): Rain; …", in the PDF, the text report and Details. Nothing says an entry caused anything: it's what you noted.

**In the exports:** every entry, whole, as `diagnostics.json`: in the evidence ZIP and the Viewer export (`logs/`; the Viewer shows the tab read-only) and the AI export (`data/`, where README-AI.md marks it as the customer's account, apart from the measurements). The photos go in the evidence ZIP and the Viewer export as `logs/diagnostics/<sha256>.jpg`; the Viewer reads them back and leaves out one whose SHA-256 doesn't match its name, saying so. The AI export leaves the photos out: its `diagnostics.json` lists each entry's photos by SHA-256 and caption, and README-AI.md tells the AI it hasn't seen them. The web page with no login leaves them all out, like the service details.

**Who saves them:** the monitor, always, so each change is a `DIAGNOSTICS added|edited|deleted entry N (from the desktop app | the web page | the command line)` line in the raw log (with its photos' SHA-256), without the entry's text or captions: the evidence shows that your record changed, and when, while what you wrote stays out of the evidence log.

- **Desktop app:** saves straight away. On a system install it hands the change to the service through the requests folder ([Hardened installs](Hardened-and-Managed-Installs#the-requests-folder)), with no prompt; with `LOGS_READABLE_BY=admins` a standard user can't read the logs, so the tab doesn't show the entries, but a new one can still be added: saving asks for an administrator (to see, change or delete them, run `droptrace diagnostics` as an administrator). Photos can't go through the administrator prompt, so there they're added with `droptrace diagnostics photo` as an administrator, or on the web page. The service must be running, and the window showing the profile being monitored.
- **Web page:** saves while it's on, `WEB_SETTINGS` is on and you're signed in (the same as its settings, but without the settings helper, so it works in Docker and with OpenRC, runit or SysV too). Otherwise the tab is read-only, with the reason.
- **Command line:** `droptrace diagnostics list` (or `--json`), `add`, `edit N` and `delete N`, with `--when "YYYY-MM-DD HH:MM"`, `--until`, `--step ID` and `--condition ID` (again for more; `none` clears them in an edit), `--steps-other`, `--conditions-other`, `--affected ID`, `--isp-reported`, `--isp-ref`, `--line-test`, `--line-test-notes`, `--lights` and `--notes`, and `--photo FILE` with `--caption TEXT` for a new entry's first photo. `edit` changes only what's given, with `--remove-photo K` and `--photo-caption K TEXT` (K is the photo's number in `list`, which also shows where each is kept). `photo N FILE [--caption TEXT]` adds a photo to entry N; FILE `-` reads it from what's piped in (`docker exec -i droptrace droptrace diagnostics photo 1 - < lights.jpg`). It goes through the requests folder like the app (root, an administrator, or the `droptrace-logs` group on Linux), so the service must be running. In Docker: `docker exec droptrace droptrace diagnostics …`. In user mode, or with `droptrace run` in a terminal, use the window or the web page.

## Downloads

| File | What's in it |
|---|---|
| **Fault report (PDF)** | A technical fault report for your ISP, in eight sections: 1 your [service details](Configuration#service-details), with the [steps you've already taken](Configuration#steps-already-taken) in your own words; 2 how it was tested (targets, interval, timeout, wired or Wi-Fi, time zone, clock sync, time monitored); 3 the baseline against what was seen, per target, router and ISP hop, coloured against their limits; 4 the fault summary (incidents by severity and by where the pings stopped, total downtime, longest outage, time of day, patterns); 5 what was measured (each dropout and event with its times, the replies counted and the public IP before and after: facts only, no verdicts or causes); 6 every incident with its start, end, severity, verdict, failing probes and traceroute; 7 supporting evidence (public IP and route changes, DNS / TCP failures, speed tests); 8 an appendix of per-hop numbers (pings sent, received and lost too) and per-day numbers. Page 1 lists the sections with their pages, and each line, the bookmarks in the PDF viewer's sidebar and the counts in the fault summary jump to their place. It's tagged for screen readers: headings, tables with their headers, links, and each chart described in numbers (not PDF/UA: see [known limitations](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md#the-fault-report-isnt-pdfua)). The one to send. |
| **Evidence pack (ZIP)** | The PDF, a text summary, the tables as CSV (`tables/`: incidents, events, per-minute numbers, speed tests), and each day's raw log and events log (not the system log, which has sign-ins and the router's MAC address). |
| **AI analysis export (ZIP)** | For a second opinion from an AI assistant: the data and logs, with a guide written for the AI. See [AI analysis export](#ai-analysis-export). |
| **DropTrace Viewer export (ZIP)** | Just the files the [DropTrace Viewer](Viewer) needs to show this dashboard on another computer: the logs, the settings (no passwords) and service details, the baseline and speed tests, with a SHA-256 for each. |
| **Summary (TXT)** | The report as plain text, easy to paste into an email or a support chat. |
| **Incidents (CSV)** | Every incident with its severity, where the pings stopped and the verdict, for a spreadsheet. (In every CSV, a text cell starting with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet can't run it as a formula.) |
| **Full log (.log)** | Every line logged in the period. |
| **Events log (.txt)** | Just the dropouts, verdicts and other events. |

Without the dashboard (CLI, Server Core, RMM), [`droptrace export`](https://github.com/PaulTizzone/droptrace/blob/main/docs/commands.md#exports) makes every one of these.

### AI analysis export

A ZIP to give an AI assistant (Claude, ChatGPT, Copilot, Gemini, Grok, DeepSeek and others) for a second opinion on the connection. Its guide, `README-AI.md`, tells the AI how DropTrace measures, what's in each file, and which parts are **measurements**, which are **calculated** from them, and which are **DropTrace's own conclusions** (dropouts, where the pings stopped, events and incidents) with the **assumptions** behind them, so it can check DropTrace's findings against the measurements and keep what was measured apart from what it infers. It also says how to line DropTrace's times up with other data you add, such as router or modem logs, SIEM events or an outage notice.

In it: the guide; `PROMPT.txt`, a request to paste in with the ZIP; `report.json` (every figure the report uses) and the text summary; the CSV tables; each day's raw and events logs, as stored; the settings in use, with their explanations; the baseline and speed tests; DropTrace's descriptions of its logs; and `manifest.json` with each file's SHA-256.

Left out: your name and service number (the ISP's name and connection type stay), passwords and the alert channels, the web page's settings, and the system log. The raw logs are as measured, so they hold your **public IP**, your router's and the route's addresses, and this computer's name: the AI service gets those. Check its terms for what it keeps.

It's about 1–2 MB a day, and the raw logs inside are about 13 MB a day unpacked. Some AIs take less, and some can't open a ZIP at all: pick a shorter period, or unpack it and upload `README-AI.md`, `report.json`, `summary.txt` and the `tables/` first. An AI that can run code reads the raw logs best that way, and the guide tells it so. What it says is its own reading, not DropTrace's: check it against the report.

The report's numbers are worked out from the raw logs by the analyser that writes the events log ([how](https://github.com/PaulTizzone/droptrace/blob/main/docs/logs.md#the-log-files)).

## Update banner

With update checks on (`UPDATE_CHECK=on`), the Overview shows a banner while a newer release is out, until DropTrace is updated. **More info** says how to update this install and links to the release notes; the desktop app adds **Install update**. The web page's banner comes from the service's own check. Details: [Updating](Updating-and-Uninstalling#updating).

## Welcome wizard

The desktop apps open a short wizard over the dashboard the first time each administrator starts them (on Windows an account in Administrators, elevated or not; on Linux root or a member of `wheel`, `sudo` or `admin`; anyone at all with a user-mode install). A standard account couldn't save it without an administrator's password, so it sees the dashboard straight away and can still open the wizard from Settings. The wizard: **Welcome**, **Your service** (the details printed on the report), **Measure** (measure the connection for about 5 minutes to set the [baseline](Configuration#baseline), or use standard limits of 150 / 400 ms), and **Alerts** (which severities make desktop notifications, and a first [alert channel](Alerts) with **Send a test**; with channels already set up, it points to Settings). Everything is saved once, at **Finish**, with one administrator prompt, into the profile the window is showing. **Skip setup** keeps the defaults. Reopen it any time from the top of the Settings tab.

**Re-measure**, on the Overview's baseline strip (**Measure now** when there's no baseline yet), measures again and shows the old and new numbers side by side, highlighting big changes, before you save.

## Speed test

On demand only: nothing runs by itself. The Overview's speed test card has two buttons (one for [Ookla](#ookla-speedtest)), and `droptrace speedtest` does the same from a terminal.

| | Uses at most | For |
|---|---|---|
| **Quick** (`--quick`) | 50 MB | 4G/5G or capped plans |
| **Full** | 250 MB | Accurate up to gigabit |

It uses Cloudflare's speed test servers (no account), or a [LibreSpeed](https://github.com/librespeed/speedtest) server you name (your own, perhaps on your network to test the local network alone): download, then upload, over six connections, stopping when the speed settles, after 8 seconds each, or at the cap. A result that stopped at the cap before settling keeps what it measured and is marked "capped: real speed may be higher". A test the server cut short (it answered 403 or 429: Cloudflare limits how much one address can test in a while, so it happens after several tests in a row) isn't saved at all: what it measured was the server's limit, not your line. Try again later, or with another provider. A test that fails says which one and how far it got. Each result shows latency idle and under load ("?" when the test was too quick to measure it under load, as on a LibreSpeed server on your own network), the provider and server (Cloudflare's location, or the LibreSpeed server's name), and whether this machine is wired or on Wi-Fi. The three providers:

| Provider | Set up | Tests to |
|---|---|---|
| **Cloudflare** | Nothing: always there | Cloudflare's nearest server |
| **LibreSpeed** | Your own server, or one you trust (`SPEEDTEST_SERVER`) | That server, on a network you pick |
| **Ookla** | You install Ookla's CLI and accept its licence (personal use only) | speedtest.net's servers; many ISPs know its results |

**Speed tests in the evidence.** A speed test fills the line on purpose, so latency rises while it runs. The reports note every incident and degraded spell that overlaps one: "Measured during a DropTrace speed test (14:02:10 to 14:02:35)". One made only of what happened during the test (every event in it within the test or up to 90 seconds after, and no dropout) is still listed but isn't counted: not in the incidents by severity, the busiest hours or the degraded totals. A dropout during a speed test always counts. The raw log keeps everything as measured: the marking is done when a report is made, from the `SPEEDTEST` lines, which say when each test started and how long it took. A speed test while the [baseline](Configuration#baseline) is being measured would make the line look slower than normal, so it's measured again from the start: the first baseline ("BASELINE measuring again" in the system log), Re-measure (its progress says so) and `droptrace setup` alike.

Each tests to its own servers over its own route, so their results can differ. In Settings, Speed test, LibreSpeed and [Ookla](#ookla-speedtest) each have an on/off switch (`SPEEDTEST_LIBRESPEED`, `SPEEDTEST_OOKLA`; off by default), and each shows its own settings only while it's on: LibreSpeed its server (`SPEEDTEST_SERVER`), Ookla whether its CLI was found, its terms and its server. With one on, the card has a **Cloudflare | LibreSpeed | Ookla** choice above its buttons, of the ones that are on (**Default provider**, `SPEEDTEST_PROVIDER`, picks the first choice; `droptrace speedtest --provider librespeed` in a terminal). A provider that's off isn't offered, and a test asking for it is refused, from the card or a terminal; turning one off keeps its settings for when it's back on. A result from a second provider, on another network, helps tell whether a slowdown is on the line or with one provider. Results are saved to the logs and appear in the Details tab and the report.

From the desktop app, the monitor runs the test and saves it itself, so there's no administrator prompt: the app only asks it to. Anyone who may read the logs may ask (everyone on Windows, the `droptrace-logs` group on Linux; nobody but administrators with `LOGS_READABLE_BY=admins`), and only for Quick, Full or Stop, with Cloudflare, LibreSpeed or Ookla: never a different server or program (LibreSpeed's server and Ookla's come from the settings). One test runs at a time. Another within 5 minutes of the last asks you first, since it uses the data again. **Stop** ends it unsaved. The server's web page runs it in the service while `WEB_SETTINGS` is on; a read-only page shows past results but can't run one.

### Ookla Speedtest

Many ISPs know speedtest.net results, so DropTrace can run Ookla's official **Speedtest CLI** as a third provider: turn on **Ookla** in Settings, Speed test (`SPEEDTEST_OOKLA=on`). DropTrace never includes, downloads or installs it (Ookla's licence doesn't allow passing it on): you install it, and accept Ookla's terms, yourself. Ookla's licence is for **personal, non-commercial use on a personal computer**, so this provider isn't for businesses, MSPs or RMM deployments; on a server install, check you're covered. Cloudflare and LibreSpeed suit those.

Its test has no data limit and no Quick: Ookla decides how much to use (over a gigabyte on an 800 Mbps line). Each result also records jitter and packet loss (when the network lets the CLI measure it), and goes to Ookla, which gives it a result page: DropTrace saves the link, and shows it on the card, in Details, the PDF, the text summary and `speedtests.csv`, so your ISP can check the result. Ookla picks the nearest server unless you name one in Settings, Speed test (`SPEEDTEST_OOKLA_SERVER`; `speedtest --servers` lists nearby ones). A test that hasn't finished after 3 minutes is stopped.

**To install it**, follow [Installing Ookla Speedtest CLI](Installing-Ookla-Speedtest-CLI): DropTrace's own steps for each system, tested and dated, with Ookla's pages as the reference. DropTrace runs it only from `/usr/bin/speedtest` or `/usr/local/bin/speedtest` (Linux), or `C:\Program Files\Ookla\Speedtest CLI\speedtest.exe` (Windows; not winget's copy), and only when nobody but administrators can change it or the folders above it. It refuses the unofficial `speedtest-cli` and other programs named `speedtest`, and reads only version 1 of Ookla's CLI. `droptrace check`, and Settings, Speed test, say whether it was found and its version; installed while the app was open, press **Check again** there.

Then accept Ookla's [EULA](https://www.speedtest.net/about/eula), [Terms of Use](https://www.speedtest.net/about/terms) and [Privacy Policy](https://www.speedtest.net/about/privacy):

- For tests you run in a terminal (`droptrace speedtest --provider ookla`), run `speedtest` once and answer its question. It remembers, for your account.
- The desktop app's tests run as the service's account, which nobody can answer for. If you accept the terms, turn on **I've read and accept Ookla's terms** in Settings, Speed test (`SPEEDTEST_OOKLA_ACCEPT=on`; off unless you turn it on), and DropTrace passes your acceptance to the CLI with each test. Without it, a test stops and says what to accept and where.

Not in the [Docker image](Docker) or the Flatpak: DropTrace can't include the CLI there.

## Alerts

Alerts come from the [event rules](Configuration#event-rules). The desktop app shows notifications for events at `NOTIFY_SEVERITY` (`medium`) or worse (Windows, and Linux with `notify-send`; a burst of more than three at once becomes one summary). Up to five **alert channels** reach your phone or inbox: ntfy, Discord, Slack, Gotify, a JSON webhook or email, each with its own severity, sending each alert or a digest. Setting them up, each provider, and email: [Alerts](Alerts).

A rule with `alert=always` alerts whatever its severity, and `alert=never` never does. A repeat inside the rule's cooldown doesn't alert again. When an event that alerted ends, you get an "over" alert with how long it lasted (for a dropout, also where it broke). DNS, TCP and public IP problems during a dropout are side effects of it: they're logged and shown, but don't alert.

## Prometheus metrics

Wherever the web page is on. With `METRICS="on"`, `https://<server>/metrics` serves the live numbers for [Prometheus](https://prometheus.io/) (and so Grafana): whether the internet is up (`droptrace_up`), each probe's latency and up/down state, ping and loss counters, dropout count and total seconds, degraded state, DNS and TCP results, clock sync, and disk use.

```yaml
scrape_configs:
  - job_name: droptrace
    scheme: https
    tls_config: { insecure_skip_verify: true }   # the self-signed certificate; not needed with your own
    basic_auth: { username: paul, password: "..." }  # with a login; a wrong one counts towards the lockout
    static_configs:
      - targets: ["192.168.1.50:443"]
```


---
_The short version is in the repository: [docs/dashboard.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/dashboard.md)._
