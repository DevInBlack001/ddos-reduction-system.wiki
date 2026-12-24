# Configuration

> Covers **2.x** (current protocol generation) and **1.x** (previous protocol generation); the steps are the same unless a step names a version. The sensor and Stage 2 must be the same generation, since 2.0.0 changed the socket format. Running 0.5.5 or earlier (Legacy)? See
> [Legacy 0.x](Legacy-0x#configuration).

Settings live in three places: the Stage 1 service unit, the dashboard, and a
few JSON files in `stage2/`. This page covers the Stage 1 sensor.

See [Enforcement](Configuration-Enforcement) for tiers, the whitelist, and
shared addresses. See [Auto-Labeling](Configuration-Auto-Labeling) for
training, retraining, and the confidence gate. See
[Alerts](Configuration-Alerts) for Discord, Email, Telegram, and the custom
webhook.

## Stage 1 Sensor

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
| `--victim-subnet <CIDR>` | none | Protect a CIDR range of hosts, as an alternative to naming each one |
| `--k <FLOAT>` | 2.0 | Anomaly sensitivity multiplier |
| `--alpha <FLOAT>` | 0.125 | Rate smoothing factor |
| `--socket <PATH>` | `/run/ddos_stage1/stage1.sock` | IPC socket |
| `--baseline-path <PATH>` | `/var/lib/ddos_stage1/baselines.json` | Where the learned baseline is saved |
| `--baseline-ttl-secs <N>` | 3600 | Reject a saved baseline older than this |
| `--entropy-sigma-floor <F>` | 0.05 | Smallest entropy deviation used for the boundary |
| `--entropy-sigma-ceiling <F>` | 0.15 | Largest, so the boundary cannot drift too wide |
| `--rate-sigma-floor <F>` | 50.0 | The same floor for the rate, in pps, as an absolute backstop |
| `--rate-sigma-floor-ratio <F>` | 0.24 | The rate sigma floor as a fraction of the mean; the absolute floor above is the backstop when this fraction would come in lower |
| `--rate-sigma-ceiling-ratio <F>` | 0.40 | Rate sigma ceiling as a fraction of the mean |
| `--rate-sigma-ceiling-floor <F>` | 10000.0 | Floor under that ceiling, in pps |
| `--emergency-volume-sigma <F>` | 10.0 | Rate deviation, in sigma, past which entropy scaling of `--k` is bypassed |
| `--entropy-k-fallback <F>` | 0.8 | Divisor for entropy-guided `--k` scaling before a baseline entropy is learned |
| `--outlier-sigma <F>` | 5.0 | A sample this many sigma from the mean is excluded from the baseline it would otherwise update |
| `--cooldown-windows <N>` | 10 | Windows of heightened sensitivity after an anomaly |
| `--cooldown-k-factor <F>` | 0.5 | How much cooldown reduces `--k`, floored at 1.0 |
| `--peacetime-ewma-weight <F>` | 0.001 | EWMA weight for the slow poisoning-detection reference |
| `--max-baseline-freeze-windows <N>` | 400 | Consecutive frozen windows before current traffic is accepted as the new baseline (1.2.0+) |
| `--rate-mean-cap-ratio <F>` | 5.0 | Ceiling on the learned mean rate, as a multiple of the target's own peacetime reference |
| `--rate-mean-cap-floor <F>` | 10000.0 | Floor under that ceiling, in pps, before a target has a peacetime reference yet |
| `--welford-max-n <N>` | 500 | Recency cap for the fast rate/entropy accumulator |
| `--slow-welford-max-n <N>` | 2500 | Recency cap for the slow, always-updating accumulator (V11) |
| `--drift-gap-tolerance <F>` | 0.15 | Fast/slow mean agreement, as a fraction of the slow mean, to count as a drift candidate (V11) |
| `--drift-confirm-windows <N>` | 100 | Consecutive drift-candidate windows before a frozen baseline is accepted as drift (V11) |
| `--distributed-dominance <F>` | 0.40 | Below this share from one source, traffic is too spread out to be a flood |
| `--entropy-min-packets <N>` | 100 | Packets a window needs before its entropy may raise an anomaly |
| `--exclude-ips <IPs>`, `--exclude-ip <IP>` | none | Comma-separated addresses carved out of `--victim-subnet`, for example the gateway's own address |
| `--capture-mode <MODE>` | pcap | `pcap` or `kernel`. See below |
| `--bpf-object <PATH>` | `/usr/local/lib/ddos_stage1/ddos-stage1.o` | Compiled programs, for the kernel backend |
| `--max-sources <N>` | 65536 | Source addresses tracked per window, kernel backend |
| `--max-flows <N>` | 8192 | Flows tracked per window, both backends |
| `--max-protected-hosts <N>` | 256 | Protected hosts, kernel backend |
| `--no-filter` | off | Capture everything, for testing only |
| `--log-file <PATH>` | none | Also write logs to a file |

### Sizing For Your Network

The kernel backend's tables have defaults suited to a modest gateway. They are
not fixed limits, and raising them does not need the object rebuilt:

| Flag | Default | Bounds |
|-|-|-|
| `--max-sources` | 65536 | Distinct source addresses tracked per window |
| `--max-flows` | 8192 | Distinct flows tracked per window |
| `--max-protected-hosts` | 256 | Hosts you are protecting |

Raise them if any of the following applies.

**You protect more than 256 hosts.** Past this limit the kernel backend
refuses to track the extra hosts at all; it does not slow down gradually.
Size it to your host count with room to grow.

**Your gateway carries more concurrent flows than the default.** This
table fills first. A source reaching several destination ports takes
one entry per port here, plus one entry in total in the source table.
A flood from 2,200 addresses filled 27% of the default.

**You have memory to spare and want accuracy under a wider flood.** Per CPU
tables hold one value per core, so the cost scales with core count. The
sensor prints its own estimate at startup:

```
Kernel: map sizes | sources=65536 | flows=8192 | protected hosts=256 |
  locked memory ~7 MiB
```

Watch the occupancy while running. `flows` approaching its limit, or a
non-zero `errors`, means the measurement is degrading:

```
Kernel: status | interface=eth0 | ingress=89810 | egress=0 |
  sources=1696 (2.6% of map) | flows=1730 | drains=20 | errors=0
```

Nothing is dropped when a table fills. The sensor stops tracking addresses or
flows it has not seen before in that window. Existing ones keep counting and
the entropy figure is computed from a partial picture. Enforcement
continues.

`--max-flows` also sizes the libpcap backend's flow table, so the two
backends stay comparable. `--max-sources` and `--max-protected-hosts` apply
only to the kernel backend; libpcap has no equivalent structure.

Raising `--max-sources` does not make the sensor immune to a flood that
forges a new source address per packet. It buys a larger sample before the
histogram truncates, which is worth having. The underlying limitation is
covered in the project's detection notes.

### Choosing a Capture Backend

**`pcap`** is the default and works anywhere. Packets are copied to user
space and parsed there.

**`kernel`** runs the counting inside the kernel, using XDP on ingress
and TC on egress. Packets are counted in the driver path before any
copy to user space. Detection is identical either way: the kernel side only
accumulates counts, and every decision still happens in user space.

This has been measured directly. Run against the same traffic on the
same hosts, with each backend learning its own baseline from scratch.
The two agree on entropy to within about 1%, and on ingress packet
counts to within about 6%.

Base the choice on whether your interface supports XDP and whether the
build toolchain is available. The two backends' accuracy is close
enough that it should not be the deciding factor.

The kernel maps have been checked under a flood at around 18,000 packets
per second from roughly 2,200 addresses. The source table reached 3% of
its capacity and the flow table 27%, with no errors recorded. See
[Sizing For Your Network](#sizing-for-your-network) above for raising them.

It needs the compiled object, which the installer builds and places at the
default path above. It also needs a target list or subnet, since matching
happens in the kernel and there is no equivalent of running without a
filter.

```bash
ddos_stage1 --interface eth0 --victim-subnet 192.0.2.0/24 --capture-mode kernel
```

Watch the startup log to see which attachment mode the kernel gave you:

```
Kernel: XDP attached to 'eth0' in driver mode
```

Driver mode is the fast path. On an interface whose driver has no XDP
support, the sensor falls back to a generic mode and says so. That
still works, but costs more per packet.

If the object is missing or the kernel rejects the programs, the sensor logs
the reason and exits. It does not fall back silently to a degraded capture
mode. Start with `--capture-mode pcap` while sorting it out.

Set `RUST_LOG=debug` in the unit's environment for per window detail.

### Setting Values At Install Time

The installer asks whether you want to set tuning values, defaulting to no.
Answer no unless you already have a reason.

Anything you do not set is left out of the service unit entirely, so the
sensor's own default applies. That matters for upgrades: a unit with every
value written into it is frozen at the day it was installed. A later release
that improves a default would then have no effect on you.

Non interactively:

```bash
sudo bash scripts/install.sh --interface eth0 --victim-subnet 192.0.2.0/24 \
    --entropy-sigma-floor 0.08 --no-tuning-prompt
```

Changing them later means editing `ExecStart` in
`/etc/systemd/system/ddos-stage1.service`, then `systemctl daemon-reload` and
restarting.

### Measuring The Right Values Automatically

Start with the defaults. They are what the system was tested against.
The sensor also relearns your traffic baseline continuously on its own,
so most installs can leave them alone.

**You are not expected to re tune as traffic changes.** The mean and
standard deviation are relearned continuously with a bounded recency
window. Ordinary variation across a day or a season is absorbed
without intervention this way. These settings matter only when the
measured statistic goes degenerate; they are not something to
hand-tune per network.

When you do need to change them, do not guess. `scripts/calibrate.py` reads
the sensor's own log and works the values out from what your network
actually does:

```bash
sudo python3 scripts/calibrate.py --auto-debug
```

It watches for 1000 ordinary windows per protected host, roughly 8 to 17
minutes, then prints what it found and what it recommends. Nothing is
written until you ask for it:

```
Per target, from clean windows only (k=2.00, margin=10%)

target              windows  flagged   mean pps   peak pps   rate flr   entr flr
--------------------------------------------------------------------------------
192.0.2.2              1000     1.2%      205.3      241.0       19.0     0.0550
192.0.2.3              1000     0.4%       48.1       66.7       10.4     0.0410

Recommended, covering every target:
  --rate-sigma-floor 19.0 --entropy-sigma-floor 0.055
```

Add `--apply` to save them and restart the sensor:

```bash
sudo python3 scripts/calibrate.py --auto-debug --apply
```

**Run it on traffic you know is normal.** It skips windows the sensor
flagged, and the ten that follow each one, but it cannot distinguish a busy
afternoon from a slow attack. It warns when more than a quarter of the
sample was flagged. That means the sample was not peacetime, and the
numbers should not be trusted.

If it sits without producing anything, it will tell you why. Either a
host is still warming up (and it names which, and how far along), or
nothing is
being logged at debug level at all. `--auto-debug` checks right after
restart that the log level actually reached the service. That catches a
misconfigured log level immediately, before the collection has a chance to
time out.

**Do not put the gateway in the target set.** See the warning below about a
wide spread between hosts, which is usually this.

| Option | What it does |
|-|-|
| `--auto-debug` | Turns on the detailed logging it reads, then turns it back off |
| `--apply` | Saves the values and restarts the sensor |
| `--since -6h` | Uses journal history, as an alternative to waiting for new windows |
| `--windows <N>` | Sample size per host, default 1000 |
| `--clear-baseline` | Also wipes the learned baseline so it relearns |
| `--reset` | Removes the calibration and returns to the defaults |

Applied values live in `/etc/ddos_stage1/tuning.env`, read by the service
unit. They override whatever was chosen at install time. Deleting the file
and restarting gives those back, and `--reset` does the same thing for you.

Calibration takes a one-time snapshot. Re-run it when what your network
carries changes; it does not run on any fixed schedule of its own.

### Choose Targets Before Calibrating

Protect the services behind the gateway. Leave the gateway itself out of the
target set. A gateway carries its own management traffic, from many
sources, at a volume and variability that has nothing in common with the
hosts behind it. Its address usually sits in the same range, so
`--victim-subnet` sweeps it in. `--victim-ips` does not.

```bash
# Sweeps in the gateway if its address is in this range
--victim-subnet 192.0.2.0/24

# Names only the services
--victim-ips 192.0.2.10,192.0.2.11,192.0.2.12
```

Including a gateway costs you twice. Its spread sets the floors for everyone. Every protected target is then
measured against a figure taken from infrastructure traffic, regardless
of its own kind of traffic. And
because those floors fit it badly, it flags continuously. That means
the enforcement tiers start throttling whatever talks to it, which on a
gateway is the operators.

The symptom is a host flagging a large share of its windows on rate
while entropy stays near maximum and source concentration stays low.
That combination describes well distributed legitimate traffic.

In one case, removing a single such host from a four target set
mattered a lot. It took the other three from about a fifth of their
windows flagged down to none.

If the gateway itself needs protecting, it needs its own baseline, which
means its own sensor.

If `--victim-ips` is present, `--victim-subnet` is ignored, so there is no
need to remove it. If you remove the subnet without adding a list, though,
the sensor has no configured targets at all. The kernel backend refuses
to start; the libpcap backend falls back to tracking every destination
it sees. Check the startup line to confirm what it resolved:

```bash
journalctl -u ddos-stage1 --no-pager -o cat | grep 'thread started'
```

It prints `targets=Some(List([...]))`, `targets=Some(Subnet { ... })`, or
`targets=None`.

### Reading The Values Yourself

To see the raw measurements, raise the log level for long enough to pass
warm-up and settle. `RUST_LOG` is an environment variable, separate from
the sensor's own flags, so it goes before the binary. `sudo` also clears the
environment unless you route it through `env`:

```bash
sudo env RUST_LOG=info,ddos_stage1::analysis=debug \
  ddos_stage1 --interface eth0 --victim-ips 192.0.2.10 --log-file /tmp/run.log
```

Naming the analysis module, as an alternative to a bare `debug`, limits the
output to the lines below, keeping out every dependency's own logging.
`--log-file` matters when running by hand: without it, output goes to the
journal, bypassing your terminal.

Every window prints a line like:

```
Window #648[victim=192.0.2.2]: r=205.29 pps | h=0.9892 bits |
  μ_r=150.34 σ_r=39.46 (active=50.00) | μ_h=0.9236 σ_h=0.1096 (active=0.1096)
```

Read four things out of a few minutes of that:

| What to note | Why |
|-|-|
| The range `h` spans | Sets the entropy sigma floor |
| The range `r` spans | Sets the rate sigma floor |
| `active=` versus the raw sigma | Tells you whether a bound is binding |
| Typical packets per window | Sets the entropy minimum |

**`active=`** is the one people miss. It shows the value actually in force
after the floor and ceiling are applied. When it differs from the raw sigma
next to it, a bound is setting the boundary instead. That is expected when
the measurement is degenerate, and worth a second look otherwise.

Then:

- **Entropy sigma floor.** If `h` ranges across roughly 0.85 to 0.99 on
  normal traffic, that is a spread of about 0.14. Set the floor to
  something like a third of the observed spread. Keep it low enough that
  `mean - k * sigma` still sits below the lowest ordinary reading.
- **Rate sigma floor.** Same idea in pps. It exists so a near idle host
  does not get an absurdly low bar. If your quietest protected host
  normally sees a few pps, a floor of 50 means ten pps cannot look like
  a flood.
- **Entropy minimum packets.** Note how many packets a single ordinary
  client sends in one window, and set this well above it.

**Confirm afterwards.** A correct setting shows up as ordinary windows
no longer being flagged. The anomaly lines that remain should have a
wide margin between the measured value and the boundary. A flagged
window whose value sits a thousandth below its boundary is noise.
One at `h=0.0007` against a boundary of `0.94` is a clear attack signal.

**Which direction is dangerous.** Too sensitive is loud and self
correcting: the journal fills with anomalies and you notice within
minutes. Too insensitive is silent, and you find out during an
incident. When unsure, err toward more sensitive and let the
enforcement tiers below absorb the noise. A rate limit is reversible,
and a missed flood is not.

The sensor prints every tuning value in force at startup and warns about
settings that would stop detection working. Check that line after any
change:

```
Analysis: tuning | entropy sigma 0.05..0.15 | rate sigma floor 50 |
  entropy min packets 100 | distributed dominance 0.4 | emergency 10σ |
  cooldown 10 windows
```

### The k Multiplier

This is the main sensitivity control. The sensor flags a window when the
rate exceeds `mean + k * sigma`, or entropy falls below `mean - k * sigma`.

A smaller `k` puts the boundary closer to the average, so more windows are
flagged. A larger `k` demands a bigger deviation before anything fires.

Raise it if you are seeing anomalies on traffic you know is normal. Lower it
if attacks are getting through. Change it in steps of half a point and
watch the journal before changing it again.

### The Entropy Sigma Floor

Reach for this when normal traffic is being flagged and the journal shows
the measured entropy barely below its boundary:

```
ANOMALY window 34 | flags=0x02 | h=0.9533 (boundary=0.9579) | dom_ratio=0.200
```

A margin that small, with dominance low, means traffic is well spread
and the boundary has collapsed onto the mean. That happens when the
sensor learned its baseline during a period of unusually uniform
traffic: the standard deviation comes out near zero. Roughly half of
ordinary windows then fall below their own mean and get flagged.

Raising `--entropy-sigma-floor` widens the gap. Compare the entropy figures
in your own journal over a quiet period. If they range across 0.85 to 0.99,
set the floor to around a third of that spread, higher than the default.

`--distributed-dominance` is the companion. A window flagged only on
entropy, at a normal rate, with dominance below this value is treated as
ordinary traffic and still updates the baseline. Without that, a boundary
sitting too close to the mean freezes the baseline permanently, and the
false positives sustain themselves.

Stage 2 has its own copy of this idea in
`dominant_ip_ratio_block_threshold`. The two are separate processes, so
changing one does not change the other.

### Quiet Windows Reading As Floods

A different symptom with a different fix. The journal shows total
concentration at a low rate:

```
ANOMALY window 14 | flags=0x02 | r=31.4 | h=0.0000 | dom_ratio=1.000
```

Entropy of zero with dominance of one means every packet in that window
came from a single source. That is accurate but usually meaningless: it
happens when one client sent a short burst while the others were idle.
There was only one participant, so of course it was concentrated.

Raise `--entropy-min-packets`. Concentration only carries information when
there were enough packets for it to be surprising. Size it well above the
number of packets a single ordinary client sends in one window on your
network.

Leaving it too low costs more than the false alarm: these windows also
freeze the baseline. Dominance above `--distributed-dominance` means the
clean window exception does not apply, so the standard deviation stops
learning while they keep firing.

### Drift vs. an Attack Spike (V11)

`--max-baseline-freeze-windows` is a backstop. Once a target has
stayed frozen that long, current traffic is accepted as the new
baseline, whether or not it is still flagged.

V11 adds a second, usually faster, way out of the same freeze: a slow
accumulator (`--slow-welford-max-n`). It keeps updating every window
even while the fast one is frozen.

When the fast mean settles within `--drift-gap-tolerance` of the slow
mean for `--drift-confirm-windows` consecutive windows, that gap is
accepted as drift in the traffic itself. It is treated as separate
from an attack. Validated on the
gateway VM with `traffic-gen/scenarios/poison_ramp`: an attack-magnitude
ramp stayed frozen for the whole run and did not trigger this path. A much
smaller deviation on another host converged and was accepted within 20
windows under test-only tuning. See
[detection.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/detection.md)
for the full mechanics.

## File Locations

| Path | Contents |
|---|---|
| `stage2/stage2.db` | Accounts, incident log, metrics history, playbooks and their run history |
| `stage2/victims.json` | Protected hosts |
| `stage2/whitelist.json` | Addresses excluded from enforcement at every tier |
| `stage2/shared_ips.json` | NAT egress points |
| `stage2/enforcement_config.json` | See [Enforcement](Configuration-Enforcement) |
| `stage2/alerts_config.json` | See [Alerts](Configuration-Alerts) |
| `/var/lib/ddos_stage1/baselines.json` | Learned baseline, survives restart |
| `/etc/ddos_stage1/tuning.env` | Measured tuning, written by `calibrate.py` |
| `/run/ddos_stage1/stage1.sock` | IPC socket |
| `/etc/ddos_stage2/tls/` | Certificate and key |
| `/var/lib/flod/anomalous_capture.csv` | Isolation Forest flagged windows, awaiting review or auto-labeling |
| `/var/lib/flod/pretraining_capture.csv` | Windows captured before any RandomForest exists on this deployment |
| `/var/lib/flod/ddos_capture.csv` | Windows the RandomForest confidently calls DDoS, awaiting auto-labeling (since 1.5.0) |
| `/var/lib/flod/auto_labeled_capture.csv` | Auto-labeled rows, staged for you to merge into training data |
| `/var/lib/flod/<model>.joblib.prev` | The model before the last retrain (since 1.12.0) |
| `/var/lib/flod/<model>.joblib.meta.json` | When and how the current model was trained (since 1.12.0) |
| `<training csv>.ledger.json` | One entry per merge into the training CSV (since 1.12.0) |

The files holding credentials or secrets are owner only. That keeps out
other local accounts; both services run as root regardless, so it is not a
barrier against root.
