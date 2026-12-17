# How It Works

A plain words tour of each piece, for anyone who wants the shape of the
system before diving into [Configuration](Configuration) or
[architecture.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/architecture.md)
in the repository.

## Why There Are Two Stages

Stage 1 is a Rust program that watches every packet. Stage 2 is a Python
program that only sees a summary, about one or two of them per second per
protected host.

Looking at every packet in Python would be too slow to keep up with a
flood. A language with a garbage collector and no compiled machine code
puts a hard ceiling on how many packets a second it can process. Rust
has neither limitation, so it does the per packet work.

Once Stage 1 boils a window of traffic down to a handful of numbers,
the per packet cost is gone. Python is fast enough to do the modeling
and decision making from there.

## The Sensor (Stage 1)

Stage 1 sits on the gateway and watches two interfaces. One watches
traffic coming in toward a protected host (ingress); the other watches
traffic that actually gets through to it (egress). It counts packets
per source address, per source port, per protocol, per TTL, and by a
few TCP fingerprint traits. None of this slows the packet down.

Roughly once a second, a window closes, and the counts become two
numbers: how fast traffic is arriving, and how spread out the sources
are. Entropy is the name for that second one: many different sources
looks different from one source flooding. Both numbers are compared
against a running baseline the sensor has learned for that host. The
window is flagged if either looks far enough from normal.

It can count two ways: in user space with libpcap (works everywhere),
or inside the kernel with XDP and TC (faster, needs a build toolchain).
See [Benchmarking](Benchmarking) for how the two compare. Either way,
the decision making that follows is the same.

## The Brain (Stage 2)

When Stage 1 flags a window, it hands Stage 2 a feature vector over a
local socket. Stage 2 runs it through two trained models. A RandomForest
or GradientBoosting classifier says which of Normal, Flash Crowd, or
DDoS the window looks like. A separate Isolation Forest flags anything
that looks unlike anything it was trained on at all (the `Anomalous`
state).

Both models are retrained periodically against a growing training set,
built from manually captured traffic and from confidence-gated
auto-labeling, covered in
[Configuration-Auto-Labeling](Configuration-Auto-Labeling).

## Acting On It (Enforcement)

A DDoS verdict does not mean every source involved gets the same
treatment. Enforcement runs in tiers. A single dominant source is
blocked outright. Individual sources over their own threshold are
blocked after a short delay. Sources over a softer limit are throttled, a step short of a block.
If the window is clearly an attack but no single
source stands out, everything contributing is throttled. The full
breakdown is in
[Configuration-Enforcement](Configuration-Enforcement#enforcement-tiers).

Blocks and rate limits live in kernel ipsets. Enforcement keeps working
even if Stage 2 is slow or briefly down; only the decision to add or
remove an entry depends on Stage 2.

## Watching and Steering It

The [Dashboard Guide](Dashboard) covers the day to day: live status,
targets, the event log, alerts, and the auto-label review queue.
[Playbooks](Playbooks) cover scripted, multi-step responses that go
beyond a single enforcement tier. [Benchmarking](Benchmarking) covers
measuring it on your own hardware.
