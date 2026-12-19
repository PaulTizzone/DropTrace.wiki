DropTrace tells you about events two ways: the desktop app's notifications (`NOTIFY_SEVERITY`), and up to five **alert channels** that reach your phone or inbox. This page covers the channels: what each kind needs, digests, and email providers. The settings themselves are in [Configuration](Configuration#alert-channels).

## How channels work

- **Add one** in Settings → Alerts → **+ Add a channel** (or on the Welcome Wizard's last page). Pick its type, a name, the lowest severity it sends, and when it sends. **Send a test** in the dialog checks it before you save; **Test** beside a saved channel sends through the saved one (the desktop app asks for an administrator, since its secrets are in `secrets.conf`). From a terminal: `sudo droptrace test-alert 2` tests channel 2, `sudo droptrace test-alert` tests them all.
- **Severity.** Each channel sends events of its severity or worse (`high` unless changed). "Critical to my phone, high and up by email" is two channels: ntfy at `critical`, email at `high`. A rule's `alert=always` or `alert=never` overrides every channel.
- **Each, or a digest.** `each` sends every alert as it happens. A digest (`every 30m`, `every 2h`, `daily 08:00`, `weekly mon 08:00`) gathers what happened and sends one message listing it at its time, in the logs' time zone. Nothing happened: nothing is sent. Critical alerts still go straight away, digest or not. A digest lists up to 100 alerts and counts the rest; the events log has them all.
- **During a dropout.** Alerts can't leave while the internet is down: they wait in each channel's queue and are retried (after 10 s, 30 s, 1, 2, then every 5 minutes, for up to 24 hours). An event that ends before its alert got out becomes one "over" alert. Each channel has its own queue, so one that's down or failing holds up no other. For alerts **during** a dropout, use a channel on your own network: a self-hosted ntfy or Gotify, or a mail server on the LAN, with your phone on home Wi-Fi.
- **Secrets.** A webhook's URL (it's usually the secret itself), an ntfy or Gotify token and a mail password are kept in `secrets.conf`, which only administrators and the service can read. Settings never shows them, only whether one is saved, and replaces one when you type a new one. A test of a channel you're editing uses only the secrets typed into it, and from the web page, changing a channel's server needs its saved password or token typed again, so a saved secret only ever goes where it was saved for. Not in the Configurator, Viewer exports or AI exports.
- **The log.** Each alert sent or failed is a line in the day's events log, naming the channel by its number and name, never its address:

  ```text
  [2026-12-19 08:00:02 +1100] ALERT sent (channel 2, Email): digest of 3 alerts since Thu 18 Dec 08:00
  [2026-12-19 10:15:44 +1100] ALERT failed (channel 1, Phone): 🟠 Dropout (...): the webhook answered HTTP 502; trying again at 10:16:14
  ```

- **`droptrace check`** lists each channel and warns about a missing secret, a webhook in plain `http://` to a server off your network, and email without TLS.

## ntfy

1. Pick a topic name nobody will guess (it's the password, on the public server), or use your own ntfy server.
2. Subscribe to it in the ntfy app on your phone.
3. Add a channel of type **ntfy** with the topic's URL, `https://ntfy.sh/your-secret-topic`.
4. A protected topic (your own server, or an ntfy.sh account with access control) needs an **access token**: make one in the server's web app or with `ntfy token add`, and type it in. It's sent as `Authorization: Bearer …`.

Critical events and dropouts go at high priority.

## Discord

In the Discord server: Server Settings → Integrations → Webhooks → New Webhook, pick the channel, **Copy Webhook URL**. Add a channel of type **Discord** with that URL (`https://discord.com/api/webhooks/…`). Long digests are cut at Discord's 2,000-character limit.

## Slack

Make a Slack app with **Incoming Webhooks** turned on, add a webhook to a channel, and copy its URL (`https://hooks.slack.com/services/…`) into a channel of type **Slack**.

## Gotify

In Gotify's web page: Apps → Create Application, then copy its token. Add a channel of type **Gotify** with the server's message address, `https://gotify.example/message`, and the token as the **App token** (sent as `X-Gotify-Key`). An older URL with the token in it (`…/message?token=…`) still works without one. Critical events and dropouts go at priority 8, others at 5.

## JSON webhook

Anything that takes a JSON POST, such as a Home Assistant webhook. It gets:

| Field | What it is |
|---|---|
| `source` | `droptrace` |
| `host` | This computer's name |
| `rule` | The event rule, like `EVENT_DROPOUT` (`digest` for a digest, `test` for a test) |
| `severity` | `info` … `critical` |
| `end` | `true` for an "over" alert |
| `title`, `message` | The alert as a person reads it |
| `detail` | The event's detail |
| `time` | When it happened, Unix seconds |

## Email

DropTrace sends plain-text email over SMTP. The settings:

| Field | What to put |
|---|---|
| Mail server | The provider's SMTP server, like `smtp.gmail.com` |
| Security | **STARTTLS** (usually port 587) or **TLS** (usually port 465). The server's certificate is always checked. **None** is only for a mail server on your own network: it's refused for a server whose address isn't private, and a password is never sent without TLS |
| Port | Empty for the usual one (587, 465 or 25) |
| User name | Usually your full email address. Empty: no sign-in (a relay on your network) |
| Password | The provider's app password, below |
| From | The address alerts come from, like `DropTrace <you@example.com>`. Most providers only accept your own address here |
| To | Up to 10 addresses, comma-separated |

The subject reads `[DropTrace] high: Dropout (computer-name)`, or `[DropTrace] digest: 3 alerts since …`.

### Providers

Most providers no longer take your normal password from another program. Checked on 2026-12-19:

| Provider | Works? | How |
|---|---|---|
| **Gmail** | Yes | Turn on 2-Step Verification, then make an **app password** at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Mail server `smtp.gmail.com`, STARTTLS (587) or TLS (465), user name your full Gmail address, password the app password. Google Workspace: the same, if your admin allows app passwords |
| **Outlook.com, Hotmail, Live** | No | Microsoft stopped taking passwords for SMTP on personal accounts in September 2024: only OAuth, which DropTrace doesn't do |
| **Microsoft 365** (work or school) | Not for long | Microsoft turns password sign-in for SMTP (SMTP AUTH) off by default for existing organisations from the end of December 2026. An admin can still turn it back on for now; Microsoft hasn't yet said when it goes for good |
| **Other providers** | Usually | Most that still offer SMTP give you an **app password** (or app-specific password) in the account's security settings: use that, with the server and port from their help pages |
| **Your ISP's mail server, or a relay service** | Usually | Use the server, port and sign-in they give you |
| **A mail server on your network** | Yes | Security **None** (port 25) if it doesn't do TLS, with no user name |

If email isn't possible, an ntfy channel to your phone is the simplest alternative.

### When it fails

The error says which step: "couldn't reach the mail server" (the name, port or firewall), "TLS with the mail server failed" (a certificate the system doesn't trust, or the wrong Security choice for the port), "the mail server doesn't offer STARTTLS" (try TLS on 465), "the mail server refused the sign-in" (see [Troubleshooting](Troubleshooting#email-alerts-the-mail-server-refused-the-sign-in)), or the server refusing the From or To address. Addresses and passwords are taken out of the error.

## Docker

Set channels with `DT_` variables in `docker-compose.yml`, and their secrets in `.env` beside it:

```yaml
      DT_ALERT_1_TYPE: "ntfy"
      DT_ALERT_1_NAME: "Phone"
      DT_ALERT_1_URL: "${DROPTRACE_ALERT_1_URL}"
```

```sh
printf "DROPTRACE_ALERT_1_URL='%s'\n" 'https://ntfy.sh/your-secret-topic' >> .env
```

## Upgrading from WEBHOOK_URL

Versions before the alert channels had one webhook (`WEBHOOK_URL`, `WEBHOOK_SEVERITY`, `WEBHOOK_FORMAT`). Those settings are gone, so an existing webhook stops sending: add it again as channel 1 in Settings → Alerts, then **Remove WEBHOOK_URL, …** on the note at the top of Settings (or `sudo droptrace set --clear-removed`). From a terminal:

```sh
printf 'ALERT_1_TYPE=ntfy\nALERT_1_URL=https://ntfy.sh/your-topic\n' | sudo droptrace set --stdin
```
