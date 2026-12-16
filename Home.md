# FLOD System

**First Line Of Defense**

An adaptive two stage Layer 4 volumetric DDoS mitigation gateway.

## What It Does

Most DDoS mitigation uses fixed thresholds: block anything sending more than
some hard coded number of packets per second. That fails in both directions.
Your legitimate traffic spikes during a busy period and the people using
your service get blocked; an attacker stays just under the line and gets
through.

FLOD learns what your normal traffic looks like and moves its own detection
boundaries to match. It distinguishes a DDoS flood from a flash crowd, a
legitimate surge, without anyone adjusting a threshold by hand.

It sits inline on a gateway between the traffic source and the hosts you are
protecting, and it drops or throttles offending sources in the kernel.

## How It Is Built

Two stages, connected by a Unix domain socket.

**Stage 1** is a Rust sensor. It captures every packet headed for a protected
host, computes rate and source diversity over short windows, and compares them
against a running baseline it maintains itself. When a window looks wrong, it
sends a feature vector to Stage 2. When nothing looks wrong, it still reports
periodically so the dashboard stays current.

**Stage 2** is a Python service. It receives those feature vectors, runs a
Random Forest classifier to decide whether the window is normal traffic, a
flash crowd, or an attack, and issues kernel level enforcement through ipset
and iptables. A second model, an Isolation Forest, runs alongside it on
every window, flagging traffic unlike anything either model has learned
as a separate Anomalous state rather than driving enforcement itself. It
also serves the web dashboard.

The split matters: Stage 1 is on the packet path and must stay fast, so it does
only arithmetic. Stage 2 does the expensive work and is never in the way of a
packet.

## What It Detects

FLOD works on Layer 4 volumetric floods that are visible from packet headers
alone: rate, source IP entropy, protocol mix, and how concentrated traffic is
on its busiest source. In practice that means floods which are both high volume
and concentrated, arriving from a bounded set of real addresses. SYN, UDP, and
ICMP floods qualify, as does reflected and amplified traffic returning from a
finite set of reflectors.

One thing is explicitly out of scope, one is partially addressed:

**Application layer attacks.** No request content is parsed, so low and slow
request floods, connection exhaustion such as Slowloris, and anything that
looks ordinary per packet but is malicious per request are outside what a
header only feature set can see.

**Randomized source spoofing.** Forging a new source address for every packet
raises entropy instead of lowering it, inverting the signal the address based
features look for. Source port entropy, TTL variance, and TCP SYN fingerprint
diversity (1.2.0 and later) are invariant under address forgery and close
this detection blind spot, but detecting a spoofed flood is a narrower
problem than stopping one: blocking a forged address still blocks whoever
really owns it while the attacker goes free. Safe enforcement against this
class remains open.

## Which Version Are You Running?

```bash
ddos_stage1 --version
systemctl status ddos-stage1
```

Or check the release you installed from. The two lines differ enough that
following the wrong pages will waste your time.

**1.x** adds a second capture backend that runs in the kernel using XDP and TC,
selected with `--capture-mode`, along with tuning flags for the detection
boundaries. Everything from 0.x still works and remains the default. From
1.2.0, also adds source port entropy, TTL variance, and TCP SYN fingerprint
diversity to the feature set and a second model, an Isolation Forest, for
the new Anomalous state described in the [Dashboard Guide](Dashboard). From
1.3.0, passively captured traffic gets labeled and folded into training
data automatically once two independently trained models agree on it
confidently, covered in [Configuration](Configuration#automatic-labeling).
1.4.0 added a dashboard page for reviewing what was labeled. 1.5.0 gave
DDoS windows their own capture file, so the loop grows Normal, Flash Crowd,
and DDoS. 1.6.0 added paging to that review page. 1.6.1 stops Stage 2 from
waiting on the auto-label job, limits enforcement to the flows of the host under
attack, picks the Random Forest's tree depth by how often its answers clear the
confidence threshold, and adds a live benchmark that compares the two capture
backends, described in [Benchmarking](Benchmarking). 1.7.0 scales the rate
sigma floor against each target's own mean instead of a single flat value,
backstopped by an absolute floor during warm-up. 1.8.0 adds operator
[Playbooks](Playbooks) that sequence staged responses on a trigger, gives
incident reports a timeline and per-source breakdown, redesigns the whole
web interface, and adds Telegram and Custom Webhook
[alerting](Configuration#alerts). 1.9.0 adds a portable
feature set (`FLOD_FEATURE_SET=portable`), baseline-relative instead of raw
rate and entropy, and a zero-shot portability check against a public
attack dataset the classifier never trained on, also in
[Benchmarking](Benchmarking#zero-shot-portability-against-cic-ddos2019).
1.10.0 fixes a missing floor on the portable feature set's rate ratio that
was costing the Isolation Forest its contamination budget on near-zero-rate
artifacts, and extends the zero-shot check to a benign traffic replay.
1.11.0 adds the dual time scale adaptive baseline (V11): a second, slower
accumulator per target distinguishes a sustained traffic drift from an
attack-shaped spike, covered in
[Configuration](Configuration#drift-vs-an-attack-spike-v11); also adds an
unprotected control run to the live benchmark so the effect of the gateway
itself, not just the two capture backends, can be measured.

**0.x** captures in user space with libpcap only. Ended at 0.5.5.

| Page | 1.x | 0.x |
|-|-|-|
| Requirements, install, first login | [Installation](Installation) | [Installation 0.x](Installation-0x) |
| Sensor flags, enforcement tuning, alerts | [Configuration](Configuration) | [Configuration 0.x](Configuration-0x) |
| When something is not working | [Troubleshooting](Troubleshooting) | [Troubleshooting 0.x](Troubleshooting-0x) |
| Comparing the capture backends on your own hardware | [Benchmarking](Benchmarking) | Not available |
| Every page in the web console | [Dashboard Guide](Dashboard) | [Dashboard Guide](Dashboard) |

The Dashboard Guide describes the current web interface, which 1.8.0
redesigned. 0.x predates that redesign, so an 0.x install's dashboard
differs from what the guide describes; there is no separate 0.x dashboard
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
network security, statistical detection, and systems programming. It is a
working system, and it
does what this wiki describes, but it has not been through the kind of
adversarial testing a production security product needs. Deploy it on a lab
network or somewhere you can afford to have it be wrong.
