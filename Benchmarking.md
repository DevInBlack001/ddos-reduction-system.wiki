# Benchmarking

From 1.6.1 the repository has a live benchmark that runs the same traffic
against both capture backends, kernel (XDP and TC) and libpcap. It compares
the two. Use it
to see how the two behave on your own hardware before choosing one. It needs a
gateway running FLOD 1.6.1 or later and machines that can generate Normal, Flash
Crowd, and attack traffic. The full write-up, with the figures and their limits,
is in the repository's
[Backend Benchmark](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/benchmark-backends.md).

Every figure quoted here comes from the project's own simulated lab environment.
Other networks, other hardware, and other traffic will give other numbers.

## Running it

The script runs from a workstation and controls the gateway and the traffic
machines over SSH.

```bash
cp scripts/benchmark_live.example.env my-benchmark.env
# edit it: gateway, generator hosts, SSH keys, targets, INGRESS_IFACE, EGRESS_IFACE
bash scripts/benchmark_live.sh my-benchmark.env
```

Run one copy at a time. The config file is shell that the script sources, so keep it
readable only by you.

| Variable | Default | Meaning |
|-|-|-|
| `CAPTURE_MODES` | `kernel pcap` | Backends to run, in order. Each gets the full phase set. Add `off` to run an unprotected control first, with Stage 1 and Stage 2 stopped and both ipsets emptied but the gateway still forwarding. That gives the protected runs something to compare against. |
| `RUNS_PER_MODE` | `1` | Repeats per backend. Two or more gives a run to run spread. |
| `CALIBRATE` | `off` | `measure` or `apply` runs `scripts/calibrate.py` during warm-up. The run refuses floors from a sample where a target spent over 25% of it flagged (`--strict`); set `CALIBRATE_ACCEPT_FLAGGED=1` to accept. |
| `ATTACK_SWEEP_SECS` | `0` | Seconds each attack type runs alone and with Normal traffic after the main phases. |
| `NORMAL_VARIANTS`, `FLASHCROWD_VARIANTS`, `ATTACK_VARIANTS` | empty | Named traffic variants that rotate between phases. |
| `IDLE_INGRESS_MAX_PPS` | `300` | The ingress interface must stay under this many packets a second with every generator stopped. |

A run takes roughly one and a half to two hours for both backends with calibration
on. It switches the sensor's backend through `/etc/ddos_stage1/tuning.env` and
gives each run its own baseline, deleted at the switch so warm-up starts from
scratch. It empties both ipsets and restarts Stage 2 before each run, and puts
your original configuration back at the end, byte for byte.

## Reading the report

Each session writes `benchmark-live-results/session_<UTC time>/report.txt` and
`results.json`. Read these in order:

1. **The calibration section of each run.** Floors close to your Normal
   traffic, around 2 to 3 packets a second in the lab, mean the run
   learned peacetime. So does a few percent of windows flagged. Floors
   far above it, or most windows flagged, mean something else was
   sending; the run's detection figures are then not usable.
2. **The Normal phase.** It should show almost no verdicts and no actions.
3. **The per phase throughput, CPU, context switches and memory.** Also the
   Stage 2 latency: handoff from the sensor, inference, the enforcement
   call, and window close to rule applied.
4. **The agreement table**, which shows whether the backends reached the same
   verdicts and actions in each phase.

## What the lab runs showed

In a clean pair of runs, one per backend:

| | Kernel | libpcap |
|-|-|-|
| Sensor CPU, phases without an unpaced flood | 0.8% to 5.9% | 3.0% to 39.7% |
| Sensor CPU at the unpaced floods (116,000 to 138,000 packets a second) | 72% to 79% | 44% to 50% |
| Context switches a second | 4 to 6 | 285 to 4,844 |
| Sensor memory | 7 MB | 271 MB |
| Handoff to Stage 2, mean per phase | 13 to 65 ms | 2.6 to 34 ms |

The backends agreed on the DDoS verdict in 16 of 17 phases. The kernel backend is far
cheaper until a flood is unpaced, where the order reverses, and its handoff to Stage 2
is longer. Each backend has one clean run, so the spread between identical runs is
unknown.

## Does the gateway actually matter?

`CAPTURE_MODES="off kernel pcap"` answers this directly. The victim
fixture's own resources were capped tightly: 30% of one core for CPU,
and a permanent 1mbit on its own NIC for bandwidth. That was tight
enough for the lab's attack volume to threaten them. The attack was
also shaped to draw a
response from the victim, so its traffic looks different from a pure
one-directional flood. Full story, including why the attack's own
traffic shape mattered, is in the repository's
[lessons-learned.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/lessons-learned.md#a-pure-flood-saturated-ingress-and-still-never-touched-the-victims-own-content).

In a clean run: the unprotected victim's availability fell from 100% to
0.0% in every attack phase, CPU busy 93% to 96%. Both protected backends
held 100% availability throughout the same attacks. They cut the packet
rate actually reaching the victim from 30,000 to 33,000 packets a
second down to 159 to 576.

## The 24 Dec 2026 session on release 2.1.0

The kernel backend ran twice and the libpcap backend once in the simulated lab
environment, with models retrained on a set that adds Normal plus Flash Crowd
sessions. Every attack phase blocked on both backends, 293 to 629 addresses in
the mixed phases that blocked none on 23 Dec, because the per-source block bar
now has a ceiling (1000 packets per second) and the Class-2 lines print it.
`normal_flashcrowd` still drew 3 to 5 DDoS verdicts, rate limited and never
blocked, which stays open in the repository's `docs/known-gaps.md`. Calibration
failed in both kernel runs because a new field in the sensor's window line was
not read (fixed in 2.1.0) and applied in the libpcap run. The loss validation
passed 8 of 8: a full source table was reported as loss and its windows skipped
the entropy check, and a 64 KiB libpcap buffer produced counted drops.

## The 23 Dec 2026 session on release 2.0.1

Both backends ran twice in the simulated lab environment, with the models
retrained under scikit-learn 1.10 and calibration applied in every run. The
first attack phase (`attacker`) drew 43 to 66 DDoS verdicts and 280 to 385
blocks in all four runs, with the first block 4.8 to 6.6 seconds after the phase
began. `normal` drew 0 to 2 verdicts. Three mixed attack phases showed no DDoS
verdict lines because Stage 2 stopped logging them once blocks were enabled
(fixed in 2.0.2); the firewall dropped more than 99 percent of arriving packets
in those phases. `normal_flashcrowd` drew 2 to 4 verdicts in every run; that and
the absence of blocks in the mixed phases are open in the repository's
`docs/known-gaps.md`. Under attack the interface carried 7 to 15
percent fewer packets a second in the libpcap runs, and Stage 1 used more CPU
with libpcap in every phase (44.5% against 28.7% in `attacker`). A host power
loss interrupted one libpcap run, which was rerun alone.

## The 20 Dec 2026 follow-up: two runs on each model set

To test whether the retrained models stopped the multi port flood from being
blocked, the kernel backend ran twice on the retrained models and twice on the
earlier 15 Dec models, with the multi port flood as the only attack. Blocks
varied between identical runs: the retrained models blocked 13 and 182 times in
run 2 after none in run 1, and the earlier models blocked almost nothing in
the multi port flood phases. Both model sets blocked heavily in the first attack
phase of a run. So the missing blocks are not caused by the retrain.

One new finding: in the second run's `normal_flashcrowd` phase, the Flash Crowd
variant with per-source TTL diversity drew 308 DDoS verdicts on the retrained
models and 352 on the earlier ones, against 2 to 19 for the other variant. Both
model sets call that traffic an attack. The cause is not established and the
issue is open in Known Gaps.

## The 20 Dec 2026 session on release 1.13.0, after a retrain

The same phases and generators as 19 Dec, run after the gateway's three models
were retrained on the lab training set (the 1.13.0 capped evaluation, depth
10, 7 leaf nodes, contamination 0.1). Both backends finished cleanly and the
rollback left `tuning.env` unchanged. The RandomForest scored 0.888 and the
second model 0.886 on the 100 session sample, and the RandomForest passed the
gate only through the sample margin.

| DDoS verdicts, kernel / libpcap | 19 Dec | 20 Dec |
|-|-|-|
| `normal` | 0 / 0 | 0 / 0 |
| `attacker` | 34 / 34 | 23 / 27 |
| `all_three` | 36 / 92 | 26 / 43 |
| `attacker_syn_flood` | 40 / 45 | 61 / 65 |
| `attacker_mp_flood` | 55 / 45 | 60 / 69 |

Normal traffic still produced no verdicts. The multi port flood showed no
blocks after the retrain (the 19 Dec run on the earlier models blocked it 223
times on the kernel backend and 56 on libpcap), and the follow-up below found
that the retrained models do not explain it. Stage 1 CPU stayed lower under the kernel
backend (0.2% against 1.2% in the Normal phase). Each backend has one run.
Full tables are in the repository's `docs/benchmark-backends.md`.

## The 19 Dec 2026 session on release 1.12.0

This session ran release 1.12.0 code with the gateway's earlier models (dated 15 Dec, before the
model registry existed), so it is not a post-retrain run. The 20 Dec session above is.

One run per backend covered the seven base phases and six attack variants,
alone and with Normal traffic. Both runs finished cleanly and the rollback
restored the original configuration. Calibration under Normal traffic
recommended a rate floor of 5.5 packets a second on both backends and an
entropy floor of 0.0837 (kernel) and 0.1169 (libpcap).

| | Kernel | libpcap |
|-|-|-|
| Sensor CPU, Normal phase | 0.2% | 1.2% |
| Sensor CPU, all three classes | 2.6% | 14.8% |
| Sensor CPU, SYN flood | 31.2% | 41.2% |
| Sensor CPU, multi-port flood | 27.2% | 44.2% |

Normal traffic produced no DDoS verdicts and no enforcement on either backend.
Interface throughput matched within 1% in nine of 19 phases, and the two flood
phases differed most because the generator does not repeat exactly. Each
backend has one run, so differences in time to first block are not a measured
difference. Two report figures read oddly (a verdict share above 100% and a
low consistency percentage in flood phases); see
[Known Gaps](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/known-gaps.md).

The gateway's ingress traffic for the whole session was recorded and is
published as per-phase files in the GitHub release `lab-datasets-20261219`,
along with 12 more datasets from the gateway VM. The repository's
`lab/README.md` describes every file.

## When a run looks wrong

See [Troubleshooting](Troubleshooting#a-benchmark-run-refuses-to-start-or-looks-wrong).
The usual causes are a generator left running by an interrupted session, or
two copies of the script running at once. Another is an egress interface
that lost its address.

## Zero-shot portability against CIC-DDoS2019

The benchmark above measures backend performance on this project's own
lab traffic. A separate question is whether the classifier generalizes.
Can it recognize an attack it was not trained on, from a network outside
its training data entirely? All three portable models (1.9.0,
`FLOD_FEATURE_SET=portable`) were scored zero-shot against CIC-DDoS2019,
a public dataset, on both sides of that question. Attack recall came out
at 100.0% (RandomForest), 100.0% (GradientBoosting), and 30.5% (Isolation
Forest). False positive rate came out at 0.6%, 1.4%, and 0.5%
respectively, against a separate replay of CIC-DDoS2019's own benign
traffic. None of the three had any exposure to that traffic during
training.

These two figures are attack recall and false positive rate, a different
measurement from accuracy. See the repository's
[known-gaps.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/known-gaps.md)
for what this result does and does not establish. Full result, exclusion
accounting, and method in the repository's
[benchmark-results.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/benchmark-results.md#cic-ddos2019-zero-shot-portability).
