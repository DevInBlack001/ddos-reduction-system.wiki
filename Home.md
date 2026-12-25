# FLOD System

**First Line Of Defense**

An adaptive two stage Layer 4 volumetric DDoS mitigation gateway.

## What It Does

Most DDoS mitigation uses fixed thresholds: block anything sending more than
some hard coded number of packets per second. That fails in both directions.
Your legitimate traffic spikes during a busy period and the people
using your service get blocked. An attacker stays just under the line
and gets through.

FLOD learns what your normal traffic looks like and moves its own detection
boundaries to match. It distinguishes a DDoS flood from a flash crowd, a
legitimate surge, without anyone adjusting a threshold by hand.

It sits inline on a gateway between the traffic source and the hosts
you are protecting. It drops or throttles offending sources in the
kernel.

## How It Is Built

Two stages, connected by a Unix domain socket.

**Stage 1** is a Rust sensor. It captures every packet headed for a
protected host, and computes rate and source diversity over short
windows. It compares them against a running baseline it maintains
itself. When a window looks wrong, it
sends a feature vector to Stage 2. When nothing looks wrong, it still reports
periodically so the dashboard stays current.

**Stage 2** is a Python service. It receives those feature vectors and
runs a Random Forest classifier to decide whether the window is normal
traffic, a flash crowd, or an attack. It then issues kernel level
enforcement through ipset and iptables. A second model, an Isolation
Forest, runs alongside it on
every window, flagging traffic unlike anything either model has learned.
That flag drives a separate Anomalous state for display, independent of
enforcement. Stage 2 also serves the web dashboard.

The split matters: Stage 1 is on the packet path and must stay fast, so it
does only arithmetic. Stage 2 does the expensive work, off that path,
so it does not slow a single packet down.

## What It Detects

FLOD works on Layer 4 volumetric floods visible from packet headers
alone. That means rate, source IP entropy, protocol mix, and how
concentrated traffic is on its busiest source.

In practice that means floods that are
both high volume and concentrated, arriving from a bounded set of
non-spoofed addresses. SYN, UDP, and ICMP floods
qualify, as does reflected and amplified traffic returning from a finite
set of reflectors.

One thing is explicitly out of scope, one is partially addressed:

**Application layer attacks.** No request content is parsed. Low and
slow request floods, and connection exhaustion such as Slowloris, are
outside what a header only feature set can see. So is anything that
looks ordinary per packet but is malicious per request.

**Randomized source spoofing.** Forging a new source address for every
packet raises entropy where the address based features expect it to
drop, inverting the signal they look for. Source port entropy, TTL
variance, and TCP SYN fingerprint diversity (1.2.0 and later) are
invariant under address forgery and close this detection blind spot.
Detecting a spoofed flood is still a narrower problem than stopping
one, though. Blocking a forged address blocks whoever legitimately
owns it too, while the attacker goes free. Safe enforcement against
this class remains open.

## Which Version Are You Running?

```bash
ddos_stage1 --version
systemctl status ddos-stage1
```

Or check the release you installed from. The two lines differ enough that
following the wrong pages will waste your time.

**Version generations.** 0.x is Legacy, 1.x is the previous protocol generation and 2.x is the current one. A page that covers more than one generation says so at its top. The sensor and Stage 2 must come from the same generation.

**1.x** adds a second capture backend that runs in the kernel using XDP and
TC, selected with `--capture-mode`. It also adds tuning flags for the
detection boundaries. Everything from 0.x still works and remains the
default.

### Version History, 1.x (previous protocol generation)

| Version | What it added |
|---|---|
| 1.2.0 | Source port entropy, TTL variance, and TCP SYN fingerprint diversity join the feature set. A second model, an Isolation Forest, covers the Anomalous state in the [Dashboard Guide](Dashboard) |
| 1.3.0 | Confidence-gated automatic labeling. Passively captured traffic is labeled and folded into training data once two independently trained models agree on it, covered in [Configuration-Auto-Labeling](Configuration-Auto-Labeling#automatic-labeling) |
| 1.4.0 | A dashboard page for reviewing what was auto-labeled |
| 1.5.0 | DDoS windows get their own capture file. The auto-label loop grows Normal, Flash Crowd, and DDoS data together |
| 1.6.0 | Paging on the auto-label review page |
| 1.6.1 | Stage 2 no longer waits on the auto-label job. Enforcement is limited to the flows of the host under attack. Random Forest tree depth is chosen by how often its answers clear the confidence threshold. Adds the live benchmark comparing the two capture backends, in [Benchmarking](Benchmarking) |
| 1.7.0 | The rate sigma floor scales against each target's own mean, with an absolute floor during warm-up as a backstop |
| 1.8.0 | Operator [Playbooks](Playbooks) sequence staged responses on a trigger. Incident reports gain a timeline and per-source breakdown. A redesign of the whole web interface. Telegram and Custom Webhook [alerting](Configuration-Alerts) |
| 1.9.0 | Portable feature set (`FLOD_FEATURE_SET=portable`), using baseline-relative rate and entropy in place of raw values. A zero-shot portability check against a public attack dataset outside the classifier's own training, in [Benchmarking](Benchmarking#zero-shot-portability-against-cic-ddos2019) |
| 1.10.0 | Fixes a missing floor on the portable feature set's rate ratio that was costing the Isolation Forest its contamination budget on near-zero-rate artifacts. Extends the zero-shot check to a benign traffic replay |
| 1.11.0 | Dual time scale adaptive baseline (V11): a second, slower accumulator per target distinguishes a sustained traffic drift from an attack-shaped spike, covered in [Configuration](Configuration#drift-vs-an-attack-spike-v11). Adds an unprotected control run to the live benchmark, so the gateway's own effect, separate from the two capture backends, can be measured |
| 1.12.0 | Safe retraining: each model is saved atomically with a `.prev` copy and a `.meta.json`, a promotion gate rejects a candidate that is worse than the deployed model, and the retrain timer skips a cycle without enough new rows. Adds a tuning tag, a merge ledger with merge warnings, and a time range panel on the Auto Label page, covered in [Configuration-Auto-Labeling](Configuration-Auto-Labeling) |
| 1.13.0 | A retrain that reuses a cached hyperparameter scores a capped, stable sample of held out sessions (6 minutes 30 seconds instead of 59 for the RandomForest in the simulated lab), and the promotion gate widens its limits for a sampled score. Adds the Lab Control console and the published lab datasets, see [Lab-Control](Lab-Control) and [Configuration-Auto-Labeling](Configuration-Auto-Labeling) |
| 1.14.0 | Portable is the default feature set and each model records it, with Stage 2 refusing a mismatched model. A published set of portable starting models (`models-*` releases) that the installer downloads and verifies. The promotion gate no longer applies a margin to a sampled score: a borderline sample triggers a full evaluation. See [Installation](Installation) and [Configuration-Auto-Labeling](Configuration-Auto-Labeling) |
| 1.14.1 | Security fixes: the sensor binary no longer carries file capabilities, the model download requires every file in the checksum list and uses HTTPS only, SMTP alerts verify the server certificate, and uninstall removes the rate limit rules |
| 1.14.2 | Enforcement never blocks or rate limits a protected host, an address of the gateway, or a loopback, unspecified, multicast or link local address. Whitelist entries accept CIDR ranges and IPv6, see [Configuration-Enforcement](Configuration-Enforcement) |
| 1.14.3 | `update.sh` restarts the services that were running when an update fails after stopping them. The dashboard sends browser hardening headers (`nosniff`, no framing, no referrer, a framing-only content security policy) |
| 1.15.0 | Starting model releases are signature checked. `fetch_models.sh` verifies `SHA256SUMS.sig` against a public key pinned in the repository and refuses an unsigned release unless `FLOD_ALLOW_UNSIGNED_MODELS=1` is set. See [Installation](Installation) |
| 1.15.1 | The project's model signing key is pinned in `scripts/models_allowed_signers` (fingerprint `SHA256:xJ6fcQ/49S2KLg41w7Y59baPvdmZ4EbuM1vzjDcQaZI`). Models signed with it install without `FLOD_ALLOW_UNSIGNED_MODELS=1`. See [Installation](Installation) |
| 1.15.2 and 1.15.3 | Log retention (`FLOD_LOG_RETENTION_DAYS`, default 90 days), same origin checks on state changing requests, a 12 hour session limit, alert webhooks limited to https and public addresses, an audit line for every manual change, and tests that run on every pull request |
| 1.16.0 | The sensor socket is created private, a window with a bad number is dropped, the Stage 2 unit is sandboxed, `--max-targets` caps per target state, and the eBPF parser is bounded. The Accounts page lists recent actions |

### Version History, 2.x (current protocol generation)

| Version | What it added |
|---|---|
| 2.0.0 | Breaking: each window on the sensor socket carries an 8 byte frame header (marker, version, length). Sensor and Stage 2 must both be 2.x. The Interfaces page shows the protocol version |
| 2.0.1 | A model that cannot be loaded now shows as NOT LOADED on the Auto Label page and in `update.sh`, an error in one window no longer closes the sensor connection, alert targets are checked again on the connection itself, and the installer's certificate lists the host name and addresses. After a scikit-learn upgrade, retrain: saved models from the older version cannot be read, and Stage 2 then runs on the safety rules alone |
| 2.0.2 | Stage 2 logs a Class-2 line for every DDoS window, so benchmark verdict counts no longer read zero once blocks are enabled |
| 2.1.0 | The sensor measures receive-path loss, scales the rate up for it and skips the entropy check and baseline update on a lossy window (Receive Loss on the dashboard, wire protocol version 3, so update Stage 1 and Stage 2 together). A new `block_rate_ceiling_pps` setting (default 1000) caps the per-source block bar so mixed attack phases block. Calibration reads the new debug line. Models retrained with Normal plus Flash Crowd sessions |
| 2.2.0 | The per-source block bar's ceiling is a multiple of each victim's calm rate, set on the firewall page. |
| 2.3.0 | The Isolation Forest is fitted on Normal and Flash Crowd rows only, `calibrate.py --strict` refuses a biased sample without `--apply`, and the live benchmark adds TTL crowd repeats, a path shift stage and per phase Isolation Forest flags. |
| 2.4.0 | Stage 2 writes one rate limit batch per window (no backlog under a randomized source flood), the block bar is held while a target is flagged, the models are retrained with spoof sessions, and the path shift stage shapes every generator host. |
| 2.4.1 | Lab Control lists the benchmark statistics and chart scripts. |
| 2.5.0 | Adds `scripts/make_model_charts.py` (accuracy, recall, confusion matrix and Isolation Forest charts) and the 25 Dec training set (`lab/training_data_merged_v9_20261225.csv`, 129,317 rows). The datasets are in the `lab-datasets-20261225` release. |

**0.x** captures in user space with libpcap only and ended at 0.5.5. Its pages are on one [Legacy 0.x](Legacy-0x) page.

| Page | Covers |
|---|---|
| What each piece does, in plain words | [How It Works](How-It-Works) |
| Requirements, install, first login, the published starting models and training datasets | [Installation](Installation) |
| Sensor flags | [Configuration](Configuration) |
| Enforcement tiers, whitelist, shared addresses | [Configuration-Enforcement](Configuration-Enforcement) |
| Training, retraining, auto-labeling | [Configuration-Auto-Labeling](Configuration-Auto-Labeling) |
| Alerts | [Configuration-Alerts](Configuration-Alerts) |
| Operator playbooks (1.8.0+) | [Playbooks](Playbooks) |
| When something is not working | [Troubleshooting](Troubleshooting) |
| Comparing the capture backends on your own hardware | [Benchmarking](Benchmarking) |
| Running the lab from a local web console | [Lab Control](Lab-Control) |
| Every page in the web console | [Dashboard Guide](Dashboard) |

The Dashboard Guide describes the current web interface, which 1.8.0
redesigned. 0.x predates that redesign, so an 0.x install's dashboard
differs from what the guide describes. There is no separate 0.x dashboard
page to cover the older layout.

The [README](https://github.com/DevInBlack001/ddos-reduction-system) covers the
detection theory: Welford's algorithm, Shannon entropy, the EWMA rate, and how
the classifier is trained and evaluated.

## Reporting Problems

Bugs and feature requests go in the issue tracker.

Security vulnerabilities do not. Read
[SECURITY.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/SECURITY.md)
first and report privately.

## A Note on Scope

This is a personal, open source project built as a learning exercise in
network security, statistical detection, and systems programming. It
is a working system, and it does what this wiki describes. It has not
been through the kind of adversarial testing a production security
product needs. Deploy it on a lab network, or somewhere you can
afford to have it be wrong.
