# Dashboard Guide

The web console runs on port 8000 of the gateway. Every page requires a login,
and sessions expire after ten minutes of inactivity.

## Overview

The landing page has two tabs.

**Overview** shows the whole gateway: total packet rate, the count of blocked
and rate limited addresses, engine status, and the most recent mitigation
actions. The rate figure here is the most recent window from whichever
protected host reported last, so under load it moves constantly.

**Target Monitor** narrows to one protected host. Pick it from the selector and
the charts, boundaries, and classification all become specific to that host.

### Attack Sources

Beside the target table, the Overview tab lists the addresses that were
blocked for attacking a protected host. It shows the target they went
after, the rate that got them blocked, and when. This is the answer to
"which of these addresses was actually hostile" for someone who does
not already know the network.

Rate limited addresses are deliberately absent. Throttling is also
applied as a precaution during a flash crowd. A distributed attack,
where no single sender can be held responsible, triggers the same
response. In that case it is applied to every address currently
talking to the host. Its
membership therefore includes bystanders, and listing them here would
accuse them.

The panel shows only addresses still under enforcement, so entries disappear as
blocks expire. Under a large attack it shows the busiest and says how many more
there are.

### Reading the Charts

Each chart draws three lines: the measured value, the boundary the sensor is
currently using, and the learned baseline.

The gap between baseline and boundary is the sensor's tolerance, set by the `k`
multiplier. When the measured line crosses the boundary, that window is flagged.

Two things are being watched.

**Rate** is packets per second, smoothed. It crossing *above* its boundary
means more traffic than this host normally receives.

**Entropy** measures how spread out the traffic is across source addresses. High
entropy means many sources contributing evenly. Low entropy means a few sources
dominating. It crossing *below* its boundary means traffic has become
concentrated, which is what a flood from a bounded set of sources looks like.

**Receive Loss** is the share of packets the sensor could not read in the latest
window, either because libpcap dropped them or because the sensor's source table
was full. It reads near 0 percent on a healthy gateway. A window that loses more
than a tenth of its packets is rated up for the loss and skips the entropy check
and the baseline update, because a thinned sample would mislead both.

Neither alone is conclusive, which is why the classifier looks at both together
along with protocol mix and source concentration.

### Classification

Each window is labelled:

| Label | Meaning |
|---|---|
| Normal | Traffic consistent with the learned baseline |
| Flash Crowd | A legitimate surge, high volume but well distributed |
| DDoS | High volume and concentrated |
| Anomalous | Doesn't look like an attack, but doesn't look like anything the model has seen either |

The distinction between the middle two rows is the point of the project. A
flash crowd has many sources sending moderately. An attack has few sources
sending heavily. Volume alone cannot tell them apart.

Anomalous comes from a second model, an Isolation Forest, running
alongside the classifier on every window. It answers a different
question: does this traffic look like anything the training data
contained at all? That question is independent of which class it
would otherwise be scored as.

A window the classifier reads as Normal or Flash Crowd, but that
looks unlike anything either model was shown, gets relabelled. It
shows as Anomalous for display and logging. It does not drive blocking or rate
limiting on its own; it is a flag for a human to look at.

### Egress View

If an egress interface is configured, the overview also shows what arrived
against what was forwarded. The difference is what enforcement actually dropped.

Without an egress interface this reads as unavailable, since nothing was
measured, and is kept distinct from a measured zero.

## Active Flows

Every source currently sending to a protected host, with its rate, destination,
port, protocol, and enforcement status.

The filter narrows to Normal, Flash Crowd, or DDoS. A flow's classification
is its *destination's* classification, since the classifier scores traffic
per protected host as a whole. Flows toward a host with no
metrics yet stay unclassified and appear only under All. An Anomalous
destination shows its own badge here too, though it has no dedicated
filter button; it appears under All.

Each row has actions to block, rate limit, or whitelist that source
immediately.

## Network Map

A live graph of what is talking to what. Nodes are addresses, edges are flows,
and edge weight follows rate. Node colour shows role and enforcement state.

Positions persist across refreshes, so the graph animates smoothly as
traffic changes, without rearranging itself every few seconds. Nodes
can be dragged.

## Traffic

The same data as the network map in table form, sortable, showing source,
destination, port, protocol, rate, and status. Easier than the graph when you
want to read exact numbers or find one specific address.

### What These Two Draw Under Load

An attack can involve more senders than any screen can usefully show, and
both views redraw continuously. Each one draws only the busiest flows, and
says so in its header when it has left anything out.

How many that is depends on the size of the panel. A large display
shows proportionally more than a laptop, since neither is held to a
fixed budget.

Flows are combined per source and destination before ranking. An
address spread across many ports is judged on its combined total
across every port, its full footprint, when ranking which flows to
show.

If you need an address that is not shown, the Traffic table sorts, and the
Event Log holds every address that was actually actioned.

## Interfaces

Every network interface on the gateway with its address, MAC, link state, and
whether it is in promiscuous mode.

The interfaces the sensor is actually capturing on are identified from the
service unit, reading the live configuration directly, with no guessing
involved.

## Firewall

Three things live here.

**Blocked addresses**, dropped outright, with time remaining on each entry.
Entries expire on their own so a mistake heals without intervention.

**Rate limited addresses**, throttled to the configured cap, a softer
response than an outright drop.

**The whitelist**, excluded from enforcement at every tier.

The enforcement tuning described in
[Configuration-Enforcement](Configuration-Enforcement) is editable here too.

Everything shown is read directly from the kernel ipsets, live, so it
reflects what is actually in force.

## Targets

The protected hosts. Adding one tells Stage 2 to track and report on that
address.

This does not change what the sensor captures. The capture filter comes
from the service unit. A target added here that the sensor is not
filtering for shows no traffic at all. The two need to stay in step.

## Event Log

Every enforcement action: what was done, to which source, on behalf of
which protected host, at what rate, and how the window was classified.

The rate recorded is that individual source's own rate, separate from the
window total.

`Rate Limited` and `Rate Limited (Flash Crowd)` are both capped the
same way but mean different things. The first is a DDoS verdict. The
second is the dominant source of a window judged a legitimate flash
crowd, capped as a precaution; no DDoS verdict is involved.

## Alerts

Discord, Email, Telegram (1.8.0), and Custom Webhook (1.8.0) configuration,
each independently enabled. A test button for each lets you confirm
delivery without needing a live attack. See
[Configuration-Alerts](Configuration-Alerts) for what each channel needs.

A credential field is not sent back to the browser. It shows whether one
is set, and typing a new value replaces it.

## Auto Label

Since 1.3.0. Every completed confidence-gated labeling run with rows
to review shows up here as a timestamped alert. The count is also
badged on every other page's sidebar. A table below shows the actual
staged rows.

Merge appends every staged row into the configured training CSV and
clears the queue; Discard clears it without merging anything. The staged rows
are shown 500 to a page (since 1.6.0). Previous and Next buttons sit under
the table, alongside a "Rows 1 to 500 of N" line. Paging changes only what is
displayed, and Merge and Discard still apply to every staged row. Both act
on the whole staged file at once, since every pending alert points at the
same shared queue, so neither offers a per-row selection. See
[Configuration-Auto-Labeling](Configuration-Auto-Labeling#automatic-labeling)
for `TRAINING_CSV_PATH`, required for Merge to be available at all.

Since 1.12.0 a merge can show warnings under the buttons: the tuning tag
changed since the last merge, the batch looks captured under different
sigma floors, or a class would fall under 15% of the training set. The
merge still goes ahead.

The "Label a time range" panel stages captured rows from a period you
investigated. Pick a start time, an end time and a label (Normal, Flash
Crowd or DDoS), then Stage range. The rows join the staged queue for review
and merge like any other, up to 5000 per request, and rows already staged
are skipped.

## Users

Add accounts, change passwords, remove accounts. Each of these three
actions requires re entering your own current password first, verified
against your own stored hash. A session cookie alone is not enough on its
own to take over an account.

The last remaining account cannot be deleted, since that would lock everyone
out with no recovery path short of running `setup_admin.py` on the machine.

Changing a password or deleting an account immediately invalidates that user's
active sessions.

## Playbooks

Since 1.8.0. A second, optional layer on top of the four
[enforcement tiers](Configuration-Enforcement#enforcement-tiers).

Configure a trigger (a tier reached, an attack persisting for N
windows, N hosts under attack at once). Pair it with a sequence of
timed stages (escalate, send an alert, generate an incident report).
That sequence fires on top of the tiers, which keep enforcing exactly
as they always do.

`/playbooks.html` has the form builder, a JSON/YAML text editor, and
run history. Full reference: [Playbooks](Playbooks).

## Incident Response

Generates a PDF report for a time window you choose: the last hour,
six hours, a day, or a week. It covers traffic volume by classification per window, and packet
rate and entropy against the current baseline. It also includes a
plain summary of what happened during the window, the classification
breakdown, the busiest sources and targets, and any addresses
currently blocked.

Since 1.8.0, it also gains a timeline of playbook stages fired during
the window. It also gains a per-source detail table (first seen, last
seen, peak rate, current enforcement status); see
[Playbooks](Playbooks#run-history-and-incident-reports). A playbook's
`report` stage can generate the same report automatically, without an
operator pulling one by hand.

The report is built entirely from what the server already has on
hand: the stored event log and the live block list. Nothing is
uploaded from the browser to generate it.

All timestamps in the report are UTC.

## Keeping Current

The dashboard polls every two seconds. The sensor reports on a
matching heartbeat, so a quiet host's figures stay within a couple of
seconds of current. A host under attack updates faster still, because
every flagged window reports immediately.

If a page shows stale data or stops updating, see
[Troubleshooting](Troubleshooting).
