# Enforcement

> Covers **2.x** (current) and **1.x** (previous). Sensor flags live on the main
> [Configuration](Configuration) page; this page covers enforcement tiers,
> protected hosts, the whitelist, and shared or NAT addresses.

## Enforcement Tuning

These live in `stage2/enforcement_config.json` and are editable from the
dashboard's firewall page. Anything not present in the file falls back to
its default, so an older file keeps working after an update.

| Setting | Default | Meaning |
|---|---|---|
| `dominant_ip_ratio_block_threshold` | 0.40 | How concentrated traffic must be on one source before that source alone justifies a block |
| `dominant_ip_ratio_extreme_threshold` | 0.75 | Above this, the window is classified as an attack regardless of entropy |
| `block_rate_floor_pps` | 300.0 | A source must exceed this to be blocked, whatever the learned baseline says |
| `ratelimit_rate_floor_pps` | 50.0 | The same floor for the softer rate limit tier |
| `block_sigma_multiplier` | 10.0 | How far above baseline a single source must sit to be blocked |
| `block_rate_ceiling_multiplier` | 20.0 | The most the block bar may rise to, as a multiple of the victim's calm rate (the smoothed rate of its Normal windows). 0 uses only the fixed ceiling below. |
| `block_bar_max_rise_ratio` | 1.0 | The most the block bar may rise in one window while the sensor has the target flagged (1.0 holds it; it falls at once and follows freely when calm). Stops a baseline that accepted a long flood from lifting the bar above every source. |
| `calm_rate_weight` | 0.02 | How fast the calm rate follows Normal windows. |
| `calm_rate_update_ratio` | 2.0 | A window above this multiple of the calm rate is not counted as calm. |
| `block_rate_ceiling_pps` | 1000.0 | The fixed ceiling, used until a victim has a calm rate.  The bar is the larger of the floor and the learned baseline plus the multiplier, never above this, so a baseline that has followed an attack upward cannot lift the bar above every attacker |
| `block_hysteresis_windows` | 2 | Consecutive attack windows required before a hard block |
| `block_duration_seconds` | 3600 | How long a block lasts |
| `ratelimit_duration_seconds` | 3600 | How long a rate limit lasts |
| `ratelimit_hashlimit_pps` | 50 | The packets per second cap enforced on rate limited sources |

The two floors exist to stop a near idle host producing an absurdly low
bar. If a protected host normally receives two packets per second, its
learned baseline would otherwise let ten packets per second look like a
flood.

`block_hysteresis_windows` applies only to hard blocks. Rate limiting
skips that gate: throttling a legitimate source is recoverable, while
blocking one is not. The softer tier does not need the same delay.

Changing `ratelimit_hashlimit_pps` rewrites the live iptables rule, since
the cap is part of the rule itself and cannot be edited in place.

## Enforcement Tiers

Understanding what fires when makes the settings above easier to reason
about.

**Tier 1, dominant source.** One source is carrying most of the traffic and
is sending far above baseline. Blocked outright.

**Tier 2, per source escalation.** Individual sources above their own
threshold are blocked, after the hysteresis window count.

**Tier 3, soft rate limit.** Sources over the rate limit floor are
throttled, a step short of a block.

**Tier 4, aggregate fallback.** The window is clearly an attack but no
individual source stands out. Everything contributing is rate limited;
nothing is blocked.

The progression is deliberate. Blocking is only used where attribution is
confident.

## Protected Hosts

Managed from the dashboard's targets page, stored in `stage2/victims.json`.

Adding a host here tells Stage 2 which addresses to track and report on. It
does **not** change the sensor's capture filter, which comes from the
service unit. If you add a target the sensor is not filtering for, traffic
to it goes unseen; keep the two in step.

## Whitelist

Addresses on the whitelist are excluded from enforcement at every tier, no
blocks and no rate limits. Stored in `stage2/whitelist.json`, managed from
the firewall page. Entries can be single addresses or CIDR ranges, IPv4 or
IPv6.

Since 1.14.2 enforcement also refuses to block or rate limit any protected host,
any address configured on the gateway, and loopback, unspecified, multicast and
link local addresses, so a forged source address cannot turn it against them.

Put your own management address here before you do anything else. Blocking
yourself out of the gateway is the most common self inflicted problem, and
recovering means console access to flush the ipset by hand.

## Shared and NAT Addresses

Stored in `stage2/shared_ips.json`.

An address marked as shared fronts many hosts, so dropping it entirely
would cut off every legitimate user behind it. When enforcement decides to
block an address on this list, it rate limits there as a substitute. The
attacker's share is capped and everyone else keeps working.

Mark your NAT and CGNAT egress points here. FLOD cannot detect them on its
own, because from the outside a NAT gateway and a single busy host look
identical.
