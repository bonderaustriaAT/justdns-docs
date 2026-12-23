# JustDNS documentation

Every guide for **JustDNS**, the self-hosted DNS filter for your network. Each guide explains what a feature does and how to use it click by click.

New here? Start with [Installation](guides/installation.md), then [First-time setup](guides/setup.md) and [The overview](guides/overview.md).

## Getting started

| Guide | What it covers |
| --- | --- |
| [Installation](guides/installation.md) | Docker, Raspberry Pi, Unraid, Proxmox or NAS: the right path for your setup |
| [JustDNS in Docker](guides/docker.md) | Images, volumes, ports, Compose options and security settings |
| [Raspberry Pi](guides/raspberry-pi.md) | Installing on a Pi with a 64-bit system, and which models fit |
| [LXC without Docker](guides/lxc.md) | As a systemd service in a Debian LXC: paths, updates, port 53 |
| [First-time setup](guides/setup.md) | The setup wizard, your admin account, signing in |
| [The overview](guides/overview.md) | The live dashboard: counters, chart, busiest clients |
| [Devices](guides/devices.md) | Give the clients on your network readable names |
| [Moving over from Pi-hole and AdGuard](guides/uebernahme.md) | Pull lists, rules and devices out of an existing install |

## Seeing what happens

| Guide | What it covers |
| --- | --- |
| [The query log](guides/query-log.md) | What was asked, from which device, how it was answered |
| [Decision trace](guides/decision-trace.md) | Why a query was blocked, with a jump to the rule |
| [Statistics](guides/stats.md) | Queries, cache ratio, blocks and latency over time |
| [Privacy dashboard](guides/privacy-trackers.md) | Which companies each device talks to |
| [Country and network (GeoIP)](guides/geoip.md) | Country and network (ASN) behind every answer, offline |
| [World map](guides/world-map.md) | Where devices phone home, watching countries and networks |
| [Scheduled reports](guides/reports.md) | Daily or weekly summaries as HTML or CSV |
| [Health](guides/health.md) | Per node: memory, disk, DNS, version and updater |
| [System and diagnostics](guides/system-logs.md) | Support bundle, timeline, reproducing errors |
| [Prometheus metrics](guides/metrics.md) | Operational metrics at /metrics for external monitoring |

## Filtering and protection

| Guide | What it covers |
| --- | --- |
| [Block and allow lists](guides/lists.md) | Subscribe to blocklists, block or allow single domains |
| [Extended adblock syntax](guides/extended-syntax.md) | Exceptions with @@ plus $important, $dnstype and $denyallow |
| [Blocked services](guides/blocked-services.md) | Whole services behind one switch, network-wide or per device |
| [Phishing protection](guides/phishing.md) | Spotting lookalike domains and newly registered domains |
| [Policies per device and group](guides/policies.md) | Separate filter rules for a device or a group |
| [Schedules](guides/schedules.md) | Pause or tighten filtering on a weekly schedule |
| [DNS rewrites](guides/rewrites.md) | Answer your own names from fixed addresses |
| [Browser hardening](guides/browser-hardening.md) | The HTTP security headers the dashboard sends |

## DNS

| Guide | What it covers |
| --- | --- |
| [Settings](guides/settings.md) | Resolver, speed, block answer, Safe Search, logging |
| [Encrypted client DNS](guides/encrypted-dns.md) | Devices reach JustDNS over DoT and DoH |
| [DNSSEC validation](guides/dnssec.md) | Check signatures and reject tampered answers |
| [Recursive resolution](guides/recursive-dns.md) | Resolve from the root servers instead of forwarding |
| [Conditional forwarding](guides/conditional-forwarding.md) | Send zones and networks to your own DNS servers |

## Modules

| Guide | What it covers |
| --- | --- |
| [JustHome](guides/justhome.md) | Start pages for your home network under their own address |
| [JustPort](guides/justport.md) | Short names instead of IP and port, redirect or reverse proxy |
| [JustZone](guides/justzone.md) | Your own zones with wildcards, CNAME and per-record TTL |
| [JustConnect](guides/justconnect.md) | SSH to your devices in the browser, rights per user |
| [JustConnect scripts](guides/justconnect-scripts.md) | Run commands on several servers and compare results |
| [JustACME](guides/justacme.md) | Certificates from Let's Encrypt or ZeroSSL over DNS-01 |
| [JustDHCP](guides/dhcp.md) | Built-in DHCPv4 server with several pools and leases |

## Operations

| Guide | What it covers |
| --- | --- |
| [Users, roles and MFA](guides/users-roles-mfa.md) | Accounts, rights, two-factor sign-in and API tokens |
| [Resetting password and MFA](guides/password-reset.md) | Get back in from the command line or an environment variable |
| [Certificates](guides/certificates.md) | The certificate store for DoT, DoH and the modules |
| [Encryption at rest](guides/secrets-at-rest.md) | Accounts and secret settings sit encrypted on disk |
| [Notifications](guides/notifications.md) | Webhook and email on outage, update or expiring certificate |
| [Updating](guides/updates.md) | Check and update with one click, with a backup first |
| [Backup and restore](guides/backup.md) | The whole configuration into one file and back |
| [High availability](guides/high-availability.md) | Up to eight nodes that stay in sync and all answer |

## Integration

| Guide | What it covers |
| --- | --- |
| [Home Assistant](guides/home-assistant.md) | Show and control JustDNS in Home Assistant |
| [MCP connector](guides/mcp.md) | Read-only access for external tools |

## Help

- [Website](https://www.justdns.justfuture.at) with an overview of every feature
- [Changelog](https://github.com/bonderaustriaAT/JustDNS/blob/main/CHANGELOG.md)
- [Report a bug](https://github.com/bonderaustriaAT/JustDNS/issues)
