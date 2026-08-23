---
name: unifi-network
description: "Inspect and manage UniFi networks via the Site Manager and Network APIs — sites, devices, clients, and cross-site connectivity (Site Magic / VPN)."
version: 1.0.0
author: community
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Smart-Home, UniFi, Ubiquiti, Networking, VPN, IoT]
    homepage: https://developer.ui.com
prerequisites:
  env_vars: [UNIFI_API_KEY]
  commands: [curl, jq]
---

# UniFi Network

Query and manage Ubiquiti UniFi deployments through the official APIs: the
cloud **Site Manager API** (`api.ui.com`, covers every console attached to the
account) and the local **Network Integration API** (served by a gateway or
console on the LAN).

## Prerequisites

Create an API key at [unifi.ui.com](https://unifi.ui.com) → **Settings → API**
(see [developer.ui.com](https://developer.ui.com) for current docs) and export
it as `UNIFI_API_KEY`. The key inherits the permissions of the account that
created it — an account that is only an *invited* admin on a console can read
it, but owner-level actions on that console will fail.

For the local Network Integration API, create a separate key in the UniFi
Network application on that console: **Settings → Control Plane →
Integrations** (Network 9.0+).

## When to Use

- "What devices/clients are on my network?"
- "Is the gateway at the other site online?"
- Checking WAN IPs, ISP metrics, or console firmware state
- Planning or verifying cross-site connectivity (Site Magic, site-to-site VPN)
- Making a service at one site (Plex, NAS, printer) reachable from another site

## Site Manager API (cloud)

Base URL `https://api.ui.com`, auth header `X-API-Key`. Read-only visibility
across every console the account can see.

```bash
# List all consoles/gateways on the account (name, model, WAN IP, online state)
curl -s https://api.ui.com/v1/hosts -H "X-API-Key: $UNIFI_API_KEY" | jq '.data[] | {id, type, ipAddress, name: .reportedState.name}'

# List sites with gateway + subnet info
curl -s https://api.ui.com/v1/sites -H "X-API-Key: $UNIFI_API_KEY" | jq '.data[] | {siteId, hostId, desc: .meta.desc, gatewayMac: .statistics.gatewayMac}'

# List adopted devices per console
curl -s https://api.ui.com/v1/devices -H "X-API-Key: $UNIFI_API_KEY" | jq '.data[] | {hostName, devices: [.devices[].name]}'

# ISP performance metrics (5-minute buckets)
curl -s "https://api.ui.com/ea/isp-metrics/5m" -H "X-API-Key: $UNIFI_API_KEY" | jq .
```

Responses are paginated (`nextToken` query param) — follow it when `data` is
large.

## Network Integration API (local, per console)

Base URL `https://<console-ip>/proxy/network/integration/v1`, auth header
`X-API-KEY`, self-signed TLS (use `curl -k` or pin the cert). Only reachable
from the console's LAN or over VPN.

```bash
UNIFI_LOCAL="https://192.168.1.1/proxy/network/integration/v1"

# Sites on this console
curl -sk "$UNIFI_LOCAL/sites" -H "X-API-KEY: $UNIFI_LOCAL_API_KEY" | jq .

# Devices and active clients for a site
curl -sk "$UNIFI_LOCAL/sites/<siteId>/devices" -H "X-API-KEY: $UNIFI_LOCAL_API_KEY" | jq .
curl -sk "$UNIFI_LOCAL/sites/<siteId>/clients" -H "X-API-KEY: $UNIFI_LOCAL_API_KEY" | jq .
```

## Playbook: expose a service across two UniFi sites

Typical ask: "make the Plex/NAS/printer at home reachable from the TVs at the
other site." Both sites must have UniFi gateways under the same
unifi.ui.com account.

**Preferred: Site Magic (SD-WAN mesh).** Configured at unifi.ui.com → Site
Magic. There is currently **no public API to create a Site Magic mesh** — an
agent can verify prerequisites and confirm results via the APIs, but a human
clicks the actual setup. Checklist to verify first:

1. Both gateways online with Remote Access enabled (`/v1/hosts` shows both).
2. The account is **Owner or Super Admin on both consoles** — an "Invited"
   restricted admin cannot enroll a console in Site Magic; ask the site owner
   to upgrade the role or run the setup themselves.
3. **LAN subnets must not overlap** (e.g. both sites on 192.168.1.0/24 will
   not route). Check gateway subnets via the local API or app; renumber one
   side if they collide.

After the mesh is up, devices at site B reach site A's service by its LAN IP
directly at full line rate.

**Fallback: manual site-to-site VPN.** Each Network app supports site-to-site
WireGuard/IPsec (Settings → VPN → Site-to-Site). Works without Site Magic and
without owner rights on the cloud account, but needs config on both ends and
at least one side with a reachable WAN IP.

**Plex-specific notes** (apply after connectivity works):

- On the Plex server: Settings → Network → **LAN Networks** — add the remote
  site's subnet (e.g. `192.168.20.0/24`) so cross-site streams are treated as
  local (full quality, no remote-bitrate caps, no relay).
- TVs discover the server through plex.tv account sign-in, so GDM/mDNS not
  crossing subnets doesn't matter — just sign the TV apps into the same Plex
  account (or a managed/home user).
- Give the Plex server a fixed IP (client fixed-IP in UniFi) so the route and
  LAN Networks entry stay valid.
- If a VPN is overkill: plain Plex **Remote Access** (one WAN port forward on
  the server's gateway) lets remote TVs stream over the internet with zero
  changes at the far site — at the cost of upload-bandwidth limits and
  "remote" quality settings.

## Notes

- Cloud keys and local keys are different credentials — don't mix them up.
- The Site Manager API is read-heavy by design; most *configuration* (SSIDs,
  firewall, VPN, Site Magic) is UI-only or local-API-only. Say so instead of
  inventing endpoints.
- Never disable TLS verification for the cloud API; `-k` is acceptable only
  for a local console with a self-signed cert.
- Rate limits apply per key (HTTP 429) — back off rather than retrying hot.
