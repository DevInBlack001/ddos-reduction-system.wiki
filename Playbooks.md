# Playbooks

Since 1.8.0. A playbook is a second, optional layer on top of the four
enforcement tiers described in [Configuration-Enforcement](Configuration-Enforcement#enforcement-tiers).
The tiers keep running automatically and unconditionally on every window,
exactly as they do with zero playbooks configured. A playbook leaves
that path alone; it only adds a second, separately triggered sequence of
actions on top of it. Full design detail is in the
repository's
[playbooks.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/playbooks.md).

What a playbook can do that the tiers alone cannot:

- Escalate a target over time without an operator watching and acting
  by hand. For example: if this host is still under attack five
  windows from now, take it to the next tier.
- Fire an [alert](Configuration-Alerts) as a scripted step, timed
  however you want. This is on top of the one baseline alert the
  system already sends on a DDoS verdict.
- Generate an incident report the moment the trigger fires, without
  waiting for someone to pull one by hand from the dashboard's Incident
  Response page.

A playbook is configured data; no code change is needed to add one.
Different deployments are expected to want different sequences. Writing
a new playbook leaves how any existing traffic is already being enforced
against unchanged.

## Triggers

A playbook has one or more triggers and a `trigger_mode` (`any` or
`all`) saying how they combine, evaluated once per window per protected
host.

| Trigger type | Fires when |
|-|-|
| `tier_reached` | The window's enforcement reached at least `min_tier` (1 highest severity, 4 lowest) |
| `persistence` | This host has been classified as under attack for at least `consecutive_windows` windows in a row |
| `scale` | At least `min_hosts_simultaneously` protected hosts are under attack in the same window |

At most one run is in progress per `(playbook, host)` pair at a time.
So a still-firing trigger cannot spawn a second, duplicate run against
the same host.

## Stages

Once a run starts, its stages fire in order. Each fires after its own
`delay_seconds` has elapsed since the run started or since the previous
stage fired. Three stage types:

| Stage type | Action |
|-|-|
| `escalate` | Tier 1 or 2 (`target_tier`): blocks the run's attributed source. Tier 3 or 4: rate limits it. Calls the same enforcement functions the tiers themselves call, changing only *when* the action happens; *what* the action is stays identical. |
| `notify` | Sends an alert through one configured channel (`channel`: `all`, `discord`, `email`, `telegram`, or `webhook`), in addition to the baseline alert the system already sends. |
| `report` | Generates an incident report immediately (the same 6 hour window the Incident Response page uses), without an operator needing to pull one. |

If a run's attributed source is unknown at escalate time, that stage
records itself as skipped; it does not escalate against an empty target.

## Scope

A playbook is scoped to one protected host, a CIDR subnet, or every
protected host (`all`), set once and validated when you save it.

## Building one

Both the form builder and the JSON/YAML text editor on `/playbooks.html`
read and write the same one definition document. A hand edited
definition therefore stays within what the form itself could have
produced.

```json
{
  "triggers": [{ "type": "tier_reached", "min_tier": 1 }],
  "trigger_mode": "any",
  "stages": [
    { "type": "notify", "delay_seconds": 0, "channel": "all" },
    { "type": "escalate", "delay_seconds": 60, "target_tier": 2 }
  ]
}
```

That example notifies immediately and escalates to tier 2 a minute
later if the attack is still going.

Two more ready-to-use patterns are in
[docs/playbooks.md](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/playbooks.md#example-playbooks-to-test-with).
One waits to act until an attack has actually persisted. The other
reacts to a coordinated event across several hosts at once.

## Run history and incident reports

`/playbooks.html` shows run history: running, completed, or
cancelled, which stage it's on, and why it started. Each run's own
event list expands inline, alongside the reports a `report` stage has
generated so far.

![The dashboard's Playbooks page: configured playbooks with enable/disable and edit controls, and run history below showing each run's host, source, status, and start time](https://github.com/DevInBlack001/ddos-reduction-system/blob/master/docs/images/dashboard-playbooks.png?raw=true)

Since 1.8.0, two new sections appear on top of existing content. This
applies both to the incident report on the
[Incident Response](Dashboard#incident-response) page, and to any
report a `report` stage generates.

A **timeline** shows which stage fired when, and against which source
or host. A **per-source detail table** shows first seen, last seen,
peak rate, and current enforcement status, for the incident's
duration.

## API reference

| Method | Path | Purpose |
|-|-|-|
| GET/POST | `/api/playbooks` | List or create |
| GET/PUT/DELETE | `/api/playbooks/{id}` | Get, replace, or delete one (deleting cascades its run and event history) |
| POST | `/api/playbooks/{id}/toggle` | Flip enabled state without resending the definition |
| POST | `/api/playbooks/validate` | Check a definition without saving it |
| POST | `/api/playbooks/parse-yaml` | Normalize YAML to the same JSON shape the form uses |
| GET | `/api/playbooks/runs` | Recent run history |
| GET | `/api/playbooks/runs/{run_id}/events` | One run's stage by stage event log |
| GET | `/api/playbooks/reports` | Files a `report` stage has written |
| GET | `/api/playbooks/reports/{filename}` | Download one report |
