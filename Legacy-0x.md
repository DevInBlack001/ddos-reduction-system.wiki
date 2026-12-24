# Legacy 0.x

For the **0.x** line (Legacy), which ended at 0.5.5. Capture is libpcap only. Running 1.x
or later? Use [Installation](Installation), [Configuration](Configuration) and
[Troubleshooting](Troubleshooting) instead.

- [Installation](#installation)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

## Installation

### Requirements

**Operating system.** Linux. Stage 1 uses libpcap for raw capture and Stage 2
shells out to `iptables` and `ipset`, so neither works on macOS or Windows. The
installer supports apt and dnf based distributions and installs systemd units.

**Privileges.** Root, for packet capture and firewall control.

**Hardware.** Modest. The sensor is a few threads doing arithmetic. What
matters is that the machine sits on the traffic path.

The installer handles the package dependencies itself, but for reference:

| Component | Needs |
|---|---|
| Stage 1 | Rust toolchain, libpcap headers |
| Stage 2 | Python 3, pip, venv |
| Enforcement | iptables, ipset, the kernel hashlimit module |
| TLS | openssl, optional but recommended |

### Network Placement

This is the part that most often goes wrong, so read it before installing.

FLOD only sees traffic that is routed through it. If the traffic source and the
protected host sit on the same bridge and the same subnet, they talk directly
at Layer 2. The virtual switch forwards frames directly between their
ports. The gateway sees none of that traffic, even if it is
configured as their default gateway.

The working layout puts them in different subnets with the gateway routing
between:

```
[ Traffic source ]            [ FLOD gateway ]           [ Protected host ]
   Subnet A                    routes A to B                 Subnet B
      |                             |                            |
   [bridge 1] <-------------> [ingress iface]                    |
                              [egress iface] <-----------> [bridge 2]
```

Because the two ends are on different subnets, traffic is forced through the
gateway. Capture runs on the ingress interface, where traffic first arrives.

The egress interface is optional. Configuring it lets FLOD compare what arrived
against what was forwarded, which is how it measures the drop rate its own
enforcement is achieving.

### Install

Clone the repository and run the installer:

```bash
git clone https://github.com/DevInBlack001/ddos-reduction-system.git
cd ddos-reduction-system
sudo bash scripts/install.sh --interface ens19 --victim-ips 10.0.0.3,10.0.0.4
```

Replace the interface with your ingress interface and the addresses with the
hosts you are protecting.

To protect a whole subnet with one flag:

```bash
sudo bash scripts/install.sh --interface ens19 --victim-subnet 10.0.0.0/24
```

| Option | Purpose |
|---|---|
| `--interface <IFACE>` | Ingress interface to capture on |
| `--victim-ips <IPs>` | Comma separated list of protected hosts |
| `--victim-subnet <CIDR>` | Protect an entire range instead |
| `--no-service` | Skip systemd unit installation |

The installer builds Stage 1 in release mode, which takes a few minutes on
first run.

#### What It Does

1. Installs system packages
2. Installs the Rust toolchain into `~/.cargo` if absent
3. Compiles Stage 1 and installs it to `/usr/local/bin/ddos_stage1`
4. Creates the Python virtual environment and installs dependencies
5. Generates a self signed TLS certificate in `/etc/ddos_stage2/tls`
6. Writes systemd units for both services

### Create the Administrator Account

There is no default password. The account must be created before the dashboard
will let anyone in:

```bash
cd stage2
sudo venv/bin/python3 setup_admin.py
```

It prompts for a username and password, and will generate a strong password if
you press Enter at the prompt. Write it down; it is stored only as a bcrypt
hash.

### Start the Services

```bash
sudo systemctl enable --now ddos-stage2
sudo systemctl enable --now ddos-stage1
```

Start Stage 2 first. It owns the socket that Stage 1 connects to.

Check both came up:

```bash
systemctl status ddos-stage1 ddos-stage2
```

### Log In

Open `https://<gateway-ip>:8000` in a browser.

The certificate the installer generates is self signed, so the browser will
warn on first connect. That is expected. Click through, or replace
`/etc/ddos_stage2/tls/cert.pem` and `key.pem` with a certificate issued for
that host.

If no certificate exists, the console falls back to plain HTTP and logs a
warning. Credentials and session cookies then travel unencrypted, so do not run
that way on a network you do not control.

### Verify It Is Working

Watch the sensor:

```bash
journalctl -fu ddos-stage1
```

Every few seconds it prints a capture status line:

```
Capture: status | interface=ens19 | raw_captured=23535 | timeouts=0 |
parse_failed=0 | non_ip=0 | truncated=0 | forwarded=23535
```

`raw_captured` climbing means packets are arriving. `forwarded` should track it
closely; that is the count reaching analysis. If `raw_captured` stays at zero,
traffic is not reaching the interface, and the network placement section above
is where to look.

The sensor then spends a warm up period learning your baseline before it will
flag anything. Until it finishes, no enforcement happens by design.

### Updating

```bash
sudo bash scripts/update.sh
```

Rebuilds Stage 1, updates Python dependencies, migrates the database, and
restarts both services.

If you deploy by copying the source tree to another location, exclude the
runtime state. The database, the whitelist, the target list, and the saved
configuration all live in `stage2/` alongside the code. Overwriting them
with a development copy will replace your accounts and history:

```bash
rsync -avh --exclude="venv" --exclude="target" --exclude=".git" \
      --exclude="*.db*" --exclude="*.log" --exclude="__pycache__" \
      ddos-reduction-system /opt/
```

### Uninstalling

```bash
sudo bash scripts/uninstall.sh
```

Removes binaries, the virtual environment, service units, and the socket. Add
`--remove-build` to clear the build cache, and `--remove-rust` to remove the
toolchain as well.

## Configuration

There are three places settings live: the Stage 1 service unit, the dashboard,
and a few JSON files in `stage2/`.

### Stage 1 Sensor

The sensor is configured by its command line, written into the systemd unit at
`/etc/systemd/system/ddos-stage1.service`. Edit the `ExecStart` line, then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ddos-stage1
```

| Flag | Default | What it does |
|---|---|---|
| `--interface <IFACE>` | required | Ingress interface to capture on |
| `--egress-interface <IFACE>` | none | Second interface, enables drop rate measurement |
| `--victim-ips <IPs>` | none | Comma separated protected hosts |
| `--victim-subnet <CIDR>` | none | Protect a whole CIDR range, as an alternative to naming each host |
| `--k <FLOAT>` | 2.0 | Anomaly sensitivity multiplier |
| `--alpha <FLOAT>` | 0.125 | Rate smoothing factor |
| `--socket <PATH>` | `/run/ddos_stage1/stage1.sock` | IPC socket |
| `--baseline-path <PATH>` | `/var/lib/ddos_stage1/baselines.json` | Where the learned baseline is saved |
| `--baseline-ttl-secs <N>` | 3600 | Reject a saved baseline older than this |
| `--no-filter` | off | Capture everything, for testing only |
| `--log-file <PATH>` | none | Also write logs to a file |

Set `RUST_LOG=debug` in the unit's environment for per window detail.

#### The k Multiplier

This is the main sensitivity control. The sensor flags a window when the rate
exceeds `mean + k * sigma`, or entropy falls below `mean - k * sigma`.

A smaller `k` puts the boundary closer to the average, so more windows are
flagged. A larger `k` demands a bigger deviation before anything fires.

Raise it if you are seeing anomalies on traffic you know is normal. Lower it if
attacks are getting through. Change it in steps of half a point and watch the
journal before changing it again.

#### Training Mode

To capture labelled data for retraining the classifier:

```
--train-csv /path/to/output.csv --label 0
```

Labels are 0 for normal, 1 for flash crowd, 2 for DDoS. In this mode every
post warm up window is written to the CSV, including ones that are not
anomalous. Run one session per traffic class, then train with
`stage2/train.py`.

### Enforcement Tuning

These live in `stage2/enforcement_config.json` and are editable from the
dashboard's firewall page. Anything not present in the file falls back to its
default, so an older file keeps working after an update.

| Setting | Default | Meaning |
|---|---|---|
| `dominant_ip_ratio_block_threshold` | 0.40 | How concentrated traffic must be on one source before that source alone justifies a block |
| `dominant_ip_ratio_extreme_threshold` | 0.75 | Above this, the window is classified as an attack regardless of entropy |
| `block_rate_floor_pps` | 300.0 | A source must exceed this to be blocked, whatever the learned baseline says |
| `ratelimit_rate_floor_pps` | 50.0 | The same floor for the softer rate limit tier |
| `block_sigma_multiplier` | 10.0 | How far above baseline a single source must sit to be blocked |
| `block_hysteresis_windows` | 2 | Consecutive attack windows required before a hard block |
| `block_duration_seconds` | 3600 | How long a block lasts |
| `ratelimit_duration_seconds` | 3600 | How long a rate limit lasts |
| `ratelimit_hashlimit_pps` | 50 | The packets per second cap enforced on rate limited sources |

The two floors exist to stop a near idle host producing an absurdly low bar. If
a protected host normally receives two packets per second, its learned baseline
would otherwise let ten packets per second look like a flood.

`block_hysteresis_windows` applies only to hard blocks. Rate limiting is not
gated by it, on the reasoning that throttling a legitimate source is
recoverable and blocking one is not.

Changing `ratelimit_hashlimit_pps` rewrites the live iptables rule, since the
cap is part of the rule itself and cannot be edited in place.

### Enforcement Tiers

Understanding what fires when makes the settings above easier to reason about.

**Tier 1, dominant source.** One source is carrying most of the traffic and is
sending far above baseline. Blocked outright.

**Tier 2, per source escalation.** Individual sources above their own threshold
are blocked, after the hysteresis window count.

**Tier 3, soft rate limit.** Sources over the rate limit floor are
throttled, a step short of a block.

**Tier 4, aggregate fallback.** The window is clearly an attack but no
individual source stands out. Everything contributing is rate limited, nothing
is blocked.

The progression is deliberate. Blocking is only used where attribution is
confident.

### Protected Hosts

Managed from the dashboard's targets page, stored in `stage2/victims.json`.

Adding a host here tells Stage 2 which addresses to track and report on. It
does **not** change the sensor's capture filter, which comes from the service
unit. If you add a target that the sensor is not filtering for, no
traffic to it shows up at all. Keep the two in step.

### Whitelist

Addresses on the whitelist are excluded from enforcement at every tier,
no blocks and no rate limits. Stored in `stage2/whitelist.json`, managed
from the firewall page.

Put your own management address here before you do anything else. Blocking
yourself out of the gateway is the most common self inflicted problem, and
recovering means console access to flush the ipset by hand.

### Shared and NAT Addresses

Stored in `stage2/shared_ips.json`.

An address marked as shared fronts many hosts, so dropping it entirely would cut
off every legitimate user behind it. When enforcement decides to block an
address on this list, it rate limits instead. The attacker's share is capped and
everyone else keeps working.

Mark your NAT and CGNAT egress points here. FLOD cannot detect them on its own,
because from the outside a NAT gateway and a single busy host look identical.

### Alerts

Configured on the dashboard's alerts page, stored in
`stage2/alerts_config.json` with owner only permissions.

**Discord** needs a webhook URL from your server's channel settings.

**Email** uses SMTP with STARTTLS. For Gmail you need an app password,
separate from your account password; getting one requires two factor
authentication to be enabled on the account first.

Alerts fire on classification changes into and out of an attack state, and
on hard blocks. Repeats for the same address are suppressed for as long as
the block lasts. Soft rate limits do not alert, since under load they
would be constant.

There is a test button for each channel so you can confirm delivery
without needing a live attack.

Alert failures are logged and swallowed; a broken webhook cannot
interfere with enforcement.

### File Locations

| Path | Contents |
|---|---|
| `stage2/stage2.db` | Accounts, incident log, metrics history |
| `stage2/victims.json` | Protected hosts |
| `stage2/whitelist.json` | Excluded from enforcement |
| `stage2/shared_ips.json` | NAT egress points |
| `stage2/enforcement_config.json` | Tuning above |
| `stage2/alerts_config.json` | Webhook and SMTP settings |
| `/var/lib/ddos_stage1/baselines.json` | Learned baseline, survives restart |
| `/run/ddos_stage1/stage1.sock` | IPC socket |
| `/etc/ddos_stage2/tls/` | Certificate and key |

The files holding credentials or secrets are owner only. That keeps out
other local accounts; both services run as root regardless, so it is not
a barrier against root.

## Troubleshooting

Start here:

```bash
systemctl status ddos-stage1 ddos-stage2
journalctl -fu ddos-stage1
journalctl -fu ddos-stage2
```

### The Sensor Captures Nothing

The capture status line shows `raw_captured=0` and stays there.

**Traffic is not routed through the gateway.** This is the usual cause.
If the source and the protected host are on the same bridge and the
same subnet, they talk directly at Layer 2. The gateway sees none of
the packets, even when it is configured as their default gateway.
Confirm independently:

```bash
sudo tcpdump -i ens19 -c 20
```

If tcpdump sees nothing either, the problem sits in the network layout
itself, outside FLOD's own code. See the network placement section in
[Installation](Installation).

**The wrong interface.** Check the `ExecStart` line in
`/etc/systemd/system/ddos-stage1.service` against `ip link`.

**The filter excludes your traffic.** The sensor only captures traffic destined
for the addresses given by `--victim-ips` or `--victim-subnet`. Traffic to
anything else is dropped in the kernel before it reaches the sensor. To confirm
this is the cause, restart briefly with `--no-filter` and see whether counts
start climbing. Do not leave it that way.

**Missing capture rights.** The journal will say so at startup. Either run as
root or grant the capability:

```bash
sudo setcap cap_net_raw+ep /usr/local/bin/ddos_stage1
```

### Packets Are Captured but Not Analysed

Compare `raw_captured` against `forwarded` in the status line.

`parse_failed` counts frames that were not parseable at all. A small number on a
noisy link is normal; a large proportion is not.

`non_ip` counts non IP frames, which should be near zero given the filter.

`truncated` counts frames whose payload was cut short by the snapshot length.
This is expected and harmless. The sensor reads only headers, and a truncated
frame is still fully analysed. A large `truncated` count alongside
`parse_failed=0` is the normal, healthy state.

### Nothing Is Flagged

**Still warming up.** The sensor learns your baseline before it will flag
anything. Until warm up finishes there is deliberately no enforcement. The
journal shows progress.

**Sensitivity too low.** Lower `--k` in steps of half a point. Every step
widens what counts as an anomaly.

**Traffic is not anomalous in the first place.** A header only feature
set has its own inherent limits here; this is separate from a
misconfiguration. See the repository's
[known-gaps.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/known-gaps.md)
for what this detector does and does not catch.

### Legitimate Traffic Is Being Flagged

Check the flagged windows in the journal:

```
ANOMALY window 34 | flags=0x02 | r=24.5 (boundary=68.2) |
h=0.9533 (boundary=0.9565) | dom_ratio=0.200
```

Read the margins. If the measured value is barely past the boundary, and
`dom_ratio` is low, traffic is well distributed and this is a false positive.
`flags=0x01` is a rate anomaly, `flags=0x02` is an entropy anomaly.

This happens when your normal traffic is very consistent. A small variance
puts the boundary almost on top of the average, so ordinary fluctuation crosses
it.

Remedies, in order of preference:

1. Raise `--k` so the boundary sits further from the average.
2. Raise `block_rate_floor_pps` and `ratelimit_rate_floor_pps` so a low absolute
   rate cannot trigger enforcement whatever the baseline says.
3. Whitelist the sources if they are known and fixed.

Rate limited addresses recover on their own when their entry expires. To clear
one immediately, use the firewall page or:

```bash
sudo ipset del ddos_ratelimit <address>
```

### I Locked Myself Out

Blocking your own management address is the most common self inflicted problem.
From console access:

```bash
sudo ipset del ddos_blocklist <your-address>
sudo ipset del ddos_ratelimit <your-address>
```

Then add yourself to the whitelist before doing anything else.

To clear everything:

```bash
sudo ipset flush ddos_blocklist
sudo ipset flush ddos_ratelimit
```

### Enforcement Does Not Take Effect

Confirm the sets exist and the rules are attached:

```bash
sudo ipset list ddos_blocklist
sudo iptables -L INPUT -n --line-numbers | grep ddos
sudo iptables -L FORWARD -n --line-numbers | grep ddos
```

Both chains should have a rule for each set. Stage 2 creates them at startup
and logs a warning if it cannot.

The rate limit needs the kernel `hashlimit` module. If it is missing, blocks
will work and rate limits will not.

Note that both sets match on **source** address. Traffic is blocked by
its source. The destination does not matter.

### The Dashboard Will Not Load

**Certificate warning.** Expected with the self signed certificate the
installer generates. Click through, or install a certificate issued for the
host.

**Connection refused.** Check Stage 2 is running and nothing else holds port
8000.

**Redirected to login repeatedly.** Sessions last ten minutes of inactivity.
If it happens immediately, the browser is refusing the session cookie. Over
plain HTTP this can happen if the browser was previously served HTTPS from the
same host.

### The Dashboard Loads but Renders Nothing

Almost always a stale cached script from before an update. Force a full reload
with Ctrl+Shift+R.

Recent versions tell the browser to revalidate its cached copies, so this should
no longer occur. If it does after an update, the browser is holding files from
before that change.

### Data Looks Stale

The dashboard polls every two seconds and the sensor reports on a matching
heartbeat.

If one host's figures update and another's do not, the quiet one is simply
reporting on its heartbeat. The busy one reports on every flagged window.
That is expected.

If nothing updates at all, Stage 2 has probably lost the socket. Check the
journal and restart Stage 2 first, then Stage 1.

### Records Are Missing from the Event Log

If the journal shows enforcement happening but the log page does not list it,
check for database errors:

```bash
journalctl -u ddos-stage2 | grep -i sqlite
```

Older versions could lose incident records under load while enforcement itself
succeeded. Updating fixes it.

### Services Will Not Start

**Stage 1 exits immediately.** Usually the interface does not exist or capture
rights are missing. The journal names the reason and lists available
interfaces.

**Stage 2 exits immediately.** Usually a missing Python dependency after a
partial update. Re run `scripts/update.sh`.

**Stage 1 runs but Stage 2 sees nothing.** Stage 2 owns the socket, so start it
first:

```bash
sudo systemctl restart ddos-stage2
sudo systemctl restart ddos-stage1
```

### Cannot Log In

There is no default account. If one has not been created yet:

```bash
cd stage2
sudo venv/bin/python3 setup_admin.py
```

Repeated failed logins from one address lock that address out temporarily.
Wait it out.

If the journal mentions a stored hash not being in the expected format, the
account predates the current password scheme. Re run `setup_admin.py` to reset
it.

### Filing a Bug

Include the output of `systemctl status` for both services, plus the
relevant journal extract and a capture status line. Also include your
`ExecStart` line and your distribution and kernel version.

Redact your own addresses if you would rather not publish them, but say
what you replaced them with so the report still makes sense.

Report security problems using the steps in `SECURITY.md`. Keep them out
of the issue tracker.

