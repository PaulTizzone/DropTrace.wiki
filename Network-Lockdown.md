# Network Lockdown

The detail behind [docs/network-lockdown.md](https://github.com/PaulTizzone/droptrace/blob/main/docs/network-lockdown.md): how to let DropTrace reach only what it needs on a dedicated or shared machine. Every connection, with its timing: [Hardened installs: Outbound connections](Hardened-and-Managed-Installs#outbound-connections).

## What each part adds to the evidence

- **Pings to the targets and the router** (required): every dropout, its start and end to the second, loss and latency. Without the router's answers DropTrace can't say which side of the router stopped.
- **Traceroute and hop pings** (`TRACE_EVERY`, `HOP_COUNT`): where along the route a dropout started (your router, the link to the ISP, past the ISP). These are ICMP echo requests with a low TTL to the first target, then echo requests to each hop found. Hops are addresses the route gives, so they can't be listed in advance: allow ICMP echo to any address for the service, or set `HOP_COUNT=0`.
- **DNS checks**: "the internet was up but DNS wasn't". `DNS_SERVERS=system` keeps them to the machine's own resolvers, for networks that allow DNS only to their own or a filtering service.
- **TCP checks**: "pings were blocked but connections worked", which stops a ping-only filter looking like an outage. Each is a TCP connect to port 443 that's closed straight away.
- **TLS checks** (`TLS_EVERY`): "connections opened but handshakes stalled or failed". Each is a TCP connection to port 443 and a TLS handshake on it, closed straight after; no request is sent.
- **Path MTU test** (`MTU_EVERY`): the largest packet that gets through. It's ICMP echo to the first target, as the pings are, but up to 1500 bytes with don't-fragment set, about a dozen an hour; a router's "fragmentation needed" answer (ICMP type 3 code 4) comes back through connection tracking.
- **Public IP check**: a new public address after a dropout (often the sign of a line drop), and the CGNAT check (a traceroute towards the address).

Everything else (alerts, speed tests, updates, the web page) adds nothing to the measurements.

## Linux (nftables)

The service runs as the `droptrace` user, so rules can match it. Replies (echo reply, time exceeded, TCP and DNS answers) come back through connection tracking. An example for the minimum plus DNS to the system's resolvers, where `192.168.1.1` is the router:

```
table inet droptrace {
  chain output {
    type filter hook output priority 0; policy accept;
    meta skuid != "droptrace" accept
    ct state established,related accept
    icmp type echo-request accept          # targets, router, traceroute, hops
    icmpv6 type echo-request accept        # only with TARGETS6
    ip daddr 192.168.1.1 udp dport 53 accept
    ip daddr 192.168.1.1 tcp dport 53 accept
    counter reject
  }
}
```

Save it as `/etc/nftables.d/droptrace.nft` (or your distribution's place) and load it with `sudo nft -f`. To keep ICMP to the targets only, replace the echo-request line with `ip daddr { 8.8.8.8, 1.1.1.1, 9.9.9.9, 192.168.1.1 } icmp type echo-request accept` and set `HOP_COUNT=0`. Rejected connections show in the reports as what they are (a failed DNS or TCP check), so turn off the checks you block (`DNS_EVERY=0`, `TCP_EVERY=0`, `PUBLIC_IP_CHECK=off`) rather than letting them fail.

## Windows Firewall

The service is `droptrace` (`NT SERVICE\droptrace`). Windows Firewall allows outbound by default; on a machine set to block outbound, allow the service's own traffic in an administrator PowerShell:

```powershell
New-NetFirewallRule -DisplayName "DropTrace pings" -Direction Outbound -Service droptrace `
  -Program "$env:ProgramFiles\DropTrace\droptrace.exe" -Protocol ICMPv4 -IcmpType 8 -Action Allow
New-NetFirewallRule -DisplayName "DropTrace traceroute replies" -Direction Inbound `
  -Program "$env:ProgramFiles\DropTrace\droptrace.exe" -Protocol ICMPv4 -IcmpType 11 -Action Allow
```

Echo replies return as replies; "time exceeded" (type 11), which traceroute needs, may not, so the second rule allows it. Add `-RemoteAddress` to keep the first rule to the targets and router (then `HOP_COUNT=0`). For the optional checks add TCP 443 to the `TCP_CHECKS` and `TLS_CHECKS` addresses, UDP/TCP 53 to your resolvers, and HTTPS to the public IP services. The desktop app (`droptrace-gui.exe`) needs no rules of its own: it reads the service's status locally.

## Docker

The container runs on the host's network or its own bridge, as set in `docker-compose.yml`, so the host's firewall (or Docker's `DOCKER-USER` chain) applies rather than a per-user rule. The same rows apply; the web page is the only thing that listens, and only if its port is published.

## Checking it

After applying the rules, `droptrace check` says whether the first target answers a ping (and any `LAN_ADDRESSES`), and the logs show each DNS, TCP, TLS and public IP check that fails. Test with the rules in place before relying on them: a rule that blocks the pings makes every minute look like a dropout.
