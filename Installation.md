# Installation

> Covers **2.x** (current protocol generation) and **1.x** (previous protocol generation); the steps are the same unless a step names a version. The sensor and Stage 2 must be the same generation, since 2.0.0 changed the socket format. Running 0.5.5 or earlier (Legacy)? See
> [Legacy 0.x](Legacy-0x#installation).

## Requirements

**Operating system.** Linux. Stage 1 uses libpcap for raw capture and Stage 2
shells out to `iptables` and `ipset`, so neither works on macOS or Windows. The
installer supports apt and dnf based distributions and installs systemd units.

**Privileges.** Root, for packet capture and firewall control.

**Hardware.** Modest. The sensor is a few threads doing arithmetic. What
matters is that the machine sits on the traffic path.

The installer handles the package dependencies itself, but for reference:

| Component | Needs |
|-|-|
| Stage 1 | Rust toolchain, libpcap headers |
| Stage 2 | Python 3, pip, venv |
| Enforcement | iptables, ipset, the kernel hashlimit module |
| TLS | openssl, optional but recommended |
| Kernel capture | LLVM and clang, optional |

The last row is for the kernel level capture backend. The installer sets it up
when the pieces are available, choosing versions that match what your
distribution ships. If they are not, the sensor still installs and runs using
the standard capture path, and the installer reports this; it does not fail.

## Network Placement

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

## Install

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
| `--victim-subnet <CIDR>` | Protect an entire range |
| `--no-service` | Skip systemd unit installation |
| `--training-csv <path>` | Installs `ddos-stage2-retrain.service`/`.timer`, retraining the RandomForest, Isolation Forest, and second model together against this CSV on a schedule. Not installed by default, since no path is right for every deployment. |
| `--retrain-interval <duration>` | How often the retrain timer fires, default `7d`. Only meaningful with `--training-csv` |

The installer builds Stage 1 in release mode, which takes a few minutes on
first run.

Since 1.14.0 the installer also downloads the published portable starting
models from the newest `models-*` release into `/var/lib/flod`, but only when
no models are installed yet. Each file is checked against the release's
`SHA256SUMS`, and each model must record the portable feature set. The models
were trained in the simulated lab environment, so they are a starting point: the
retrain timer replaces them with models trained on your own traffic. A failed
download prints a warning and Stage 2 runs in passive mode until models exist.
Set `FLOD_SKIP_MODEL_DOWNLOAD=1` to skip the download, or run
`scripts/fetch_models.sh` on its own (`--force` replaces existing models). The
installer checks signatures since 1.15.0: `SHA256SUMS.sig` is verified with
`ssh-keygen -Y verify` against the public key in `scripts/models_allowed_signers`,
and a release without a valid signature is refused. The pinned key's
fingerprint is `SHA256:xJ6fcQ/49S2KLg41w7Y59baPvdmZ4EbuM1vzjDcQaZI`. The
project key is in place since 1.15.1, and the first signed models release is
still to come, so until then set `FLOD_ALLOW_UNSIGNED_MODELS=1` to accept a
checksum only release. A model file can run code when it is loaded,
so only install releases you trust.

### Training datasets

The data the starting models were trained on is published too, so you can
retrain, compare or audit without capturing your own first:

- The training set the models come from is `lab/training_data_merged_v9_20261225.csv`
  in the repository (13 columns, ending in `timestamp` and `label`, where 0 is
  Normal, 1 is Flash Crowd and 2 is DDoS). Pass it to the installer with
  `--training-csv` to retrain on it.
- The GitHub release `lab-datasets-20261225` holds the spoof rows and the 25 Dec
  benchmark reports, and `lab-datasets-20261219` holds the other lab datasets (the
  DDoS, auto labeled, overlap and anomalous captures and earlier training set
  versions) and the per phase packet captures of the 19 Dec benchmark session,
  each with a `SHA256SUMS` file to check them (`sha256sum -c SHA256SUMS`).

All of it was recorded in the simulated lab environment. Treat it as a starting
point: your own traffic will differ, and the retrain timer adapts the models to
it.

The retrain timer, once installed, runs at low priority
(`Nice=10`, `CPUWeight=20`, `IOSchedulingClass=idle`) so it cannot
contend with live enforcement during an active attack. See
[Configuration-Auto-Labeling](Configuration-Auto-Labeling#retraining-and-hyperparameter-sweeps)
for how each retrain cycle picks its hyperparameters.

### What It Does

1. Installs system packages
2. Installs the Rust toolchain into the invoking user's own `~/.cargo`,
   separate from root's, and builds Stage 1 under that same user account
3. Installs the built binary to `/usr/local/bin/ddos_stage1`
4. Copies Stage 2's code and creates its Python virtual environment under
   `/opt/flod/stage2`, root owned. The account that ran `git clone`
   cannot modify the code or the venv that the root owned service
   later trusts and executes. That copy lives outside the checkout
   entirely
5. Creates `/var/lib/flod`, also root owned, for the database, the trained
   models, and Stage 2's JSON configuration
6. Generates a self signed TLS certificate in `/etc/ddos_stage2/tls`
7. Writes systemd units for both services

The checkout itself is left as source only after this. Stage 2 always
runs from `/opt/flod/stage2`, independent of the directory you cloned into.

## Create the Administrator Account

There is no default password. The account must be created before the dashboard
will let anyone in. `install.sh` already does this as its last step. To
do it again later, run it the same way the installer does, against the
installed copy at `/opt/flod/stage2`:

```bash
sudo DB_PATH=/var/lib/flod/stage2.db /opt/flod/stage2/venv/bin/python3 /opt/flod/stage2/setup_admin.py
```

It prompts for a username and password, and will generate a strong password if
you press Enter at the prompt. Write it down; it is stored only as a bcrypt
hash.

## Start the Services

```bash
sudo systemctl enable --now ddos-stage2
sudo systemctl enable --now ddos-stage1
```

Start Stage 2 first. It owns the socket that Stage 1 connects to.

Check both came up:

```bash
systemctl status ddos-stage1 ddos-stage2
```

## Log In

Open `https://<gateway-ip>:8000` in a browser.

The certificate the installer generates is self signed, so the browser will
warn on first connect. That is expected. Click through, or replace
`/etc/ddos_stage2/tls/cert.pem` and `key.pem` with a certificate issued for
that host.

If no certificate exists, Stage 2 refuses to start. It does not fall back
to plain HTTP, since credentials and session cookies would otherwise
travel unencrypted. Setting `FLOD_ALLOW_INSECURE_HTTP=1` opts back into
plain HTTP explicitly, for a trusted lab network or local testing only.

## Verify It Is Working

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

On `--capture-mode kernel` the equivalent line reads:

```
Kernel: status | interface=ens19 | ingress=23535 | egress=23180 |
sources=412 (0.6% of map) | flows=88 | drains=20 | errors=0
```

The sensor then spends a warm up period learning your baseline before it will
flag anything. Until it finishes, no enforcement happens by design.

## Optional: Calibrate The Detection

The defaults work, and the sensor relearns your traffic baseline on its own, so
this is not a required step. If ordinary traffic starts getting flagged,
run this so the system measures your network directly, in place of a
guessed value:

```bash
sudo python3 scripts/calibrate.py --auto-debug --apply
```

It samples 1000 ordinary windows per protected host, roughly 8 to 17 minutes,
and writes what it finds to `/etc/ddos_stage1/tuning.env`. Run it without
`--apply` to see the numbers first, and `--reset` to undo it. Configuration
covers the options.

## Updating

```bash
sudo bash scripts/update.sh
```

Rebuilds Stage 1, copies the updated Stage 2 code into
`/opt/flod/stage2`, updates Python dependencies there, migrates the
database, and restarts both services.

Runtime state (the database, the whitelist, the target list, and the
saved configuration) lives in `/var/lib/flod`, separate from the
code. Re-running the installer or the updater does not touch your
accounts or history.

You can sync your own checkout to the machine before running the
installer or updater, as an alternative to cloning directly on it.
If you do, exclude your local build artifacts and virtual environment
so they are not copied somewhere they do not belong:

```bash
rsync -avh --exclude="venv" --exclude="target" --exclude=".git" \
      --exclude="*.db*" --exclude="*.log" --exclude="__pycache__" \
      ddos-reduction-system user@host:~/
```

That copies source only. The installer or updater still has to put
Stage 2 into `/opt/flod/stage2` and its state into `/var/lib/flod` on
the target machine.

## Uninstalling

```bash
sudo bash scripts/uninstall.sh
```

Removes binaries, the virtual environment, service units, and the socket. Add
`--remove-build` to clear the build cache, and `--remove-rust` to remove the
toolchain as well.
