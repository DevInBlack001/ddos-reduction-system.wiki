# Training, Retraining and Auto-Labeling

> Covers **2.x** (current) and **1.x** (previous). Sensor flags live on the main
> [Configuration](Configuration) page; this page covers manual training
> capture, the periodic retrain job, and confidence-gated auto-labeling.

## Training Mode

The lab's own training set and other datasets are already published, see
[Installation](Installation#training-datasets). To capture labelled data of
your own for retraining the classifier:

```
--train-csv /path/to/output.csv --label 0
```

Labels are 0 for normal, 1 for flash crowd, 2 for DDoS. In this mode every
post warm up window is written to the CSV, including the ones that are not
anomalous. Run at least two independent sessions per traffic class, killing
and restarting the sensor between them. A single process flipping labels
shares one baseline draw across all of them. Then train with
`bash scripts/train.sh`, which prompts for the CSV and trains the
RandomForest, the Isolation Forest, or both. You can also run
`stage2/train.py` and `stage2/train_isolation_forest.py` directly, if you
want to run one without the prompts.

Traffic generator timing matters as much as the labels. A load tool
paced on a fixed interval produces almost no window to window variation
in the smoothed rate. So does a flood tool run unpaced. That
teaches the model "this traffic is mechanically regular," burying the
class signature you actually want captured. Randomise wait times and vary
the active source count over the session.

## Retraining and Hyperparameter Sweeps

`train.py`, `train_isolation_forest.py`, and `train_second_model.py` each
pick one hyperparameter against a Leave-One-Session-Out (or held out)
sweep. That's RandomForest tree depth, Isolation Forest contamination,
and the second model's `max_leaf_nodes`. Since 1.10.0, three environment
variables shorten or skip that sweep:

| Variable | Script | Effect |
|-|-|-|
| `FLOD_MAX_DEPTHS` | `train.py` | Comma separated list of depths to try, or one value to skip the sweep and fit directly at it |
| `FLOD_CONTAMINATIONS` | `train_isolation_forest.py` | Same, for contamination values |
| `FLOD_MAX_LEAF_NODES` | `train_second_model.py` | Same, for `max_leaf_nodes` (`None` allowed for unlimited leaves) |

Leave any of them unset while running by hand at a terminal, and the
script prompts for a value. Running one by hand this way also avoids
the full default sweep.

The periodic retrain job (`ddos-stage2-retrain.service`/`.timer`, set up by
`scripts/install.sh` when it's given a training CSV) runs all three
scripts unattended with none of these set. Since 1.11.0, each script
caches the hyperparameter it swept in `<model_path>.hyperparams.json` next
to the model file. An unattended run that finds a cache there skips the
sweep and fits directly at the cached value. That is the same fast path
`FLOD_MAX_DEPTHS` and its siblings give a manual run. Only the first
unattended run after a fresh install, or after deleting the cache file,
pays for the full sweep. Every cycle after that scores the one cached
value and fits the final model, which takes the time of a single sweep
candidate. In the simulated lab environment, on 771 sessions, the
RandomForest went from 6h26m to 59 minutes, and the second model from
4h30m to 13 minutes. A cache is written only after a model is promoted,
so a rejected retrain leaves nothing behind.

Since 1.13.0, that scoring step uses at most `FLOD_LOSO_MAX_FOLDS` held out
sessions (default 100, `0` scores all, or `scripts/train.sh --max-folds`).
On the same 771 sessions the RandomForest run took 6 minutes 30 seconds
instead of 59. The sample is proportional per label and is chosen by a hash
of each session's start time, so a session stays in it as captures are
added. A sample scores a few points differently from the full evaluation (0.916
full, 0.937 and 0.888 for two samples). Since 1.14.0 the promotion gate applies
no margin to a sampled score. When the sampled accuracy lies within
`FLOD_GATE_SAMPLE_MARGIN` (default 0.04) of the floor or of the deployed
accuracy less the tolerance, the run scores the remaining held out sessions as
well and the gate decides on the full figure. A figure clear of both thresholds
decides on the sample. In the simulated lab, the first run on 1.14.0 scored a
sampled 0.888 for the RandomForest, scored all 771 sessions, got 0.916, and
promoted it.

Set `FLOD_FORCE_RESWEEP=1` on the retrain service to force a fresh sweep
on its next run. Do this, for example, after a known shift in the
training data's distribution. Unset it again afterward so later cycles
go back to reusing whatever that sweep picks.

## Automatic Labeling

Since 1.3.0. Manual labeling above needs a person running a deliberate
capture session. Most traffic is instead captured passively during
normal operation: Isolation Forest flagged windows, and windows seen
before any RandomForest exists on a fresh deployment. Since 1.5.0 this
also includes windows the RandomForest confidently calls DDoS. None of
that has a path to
labeled training data otherwise. `stage2/auto_label.py`, run periodically
by `ddos-stage2-auto-label.timer`, closes that gap without trusting a
model's opinion of itself.

A captured row is only auto-labeled once:

- The RandomForest and an independently trained second model
  (`HistGradientBoostingClassifier`) agree on the same class.
- Both clear a confidence threshold on it.
- Both were trained after the row was captured. A model that has not
  changed since a row was captured cannot confirm its own blind spot,
  even with a second opinion agreeing.
- The row is not a degenerate, all-zero-traffic window. A window with no
  measurable signal in any of its shape features is not evidence for any
  class, whatever a model reports.

Anything that does not clear every check stays exactly where it is, for
the next run or for a person to review by hand. That is how it works
today. Staged rows land in `auto_labeled_capture.csv` for review first.
Merge them into your training CSV yourself once you are satisfied,
following the same clean rule as a manual capture above.

Or do it from the dashboard's Auto Label page. A completed run with
rows to review shows up there as a timestamped alert, with a matching
badge on every other page's sidebar. Merge and Discard buttons there do
the same thing this section describes,
from a browser, with no terminal needed. Merge needs `TRAINING_CSV_PATH`
set, the same value `--training-csv` below sets for you; without it, Merge
is disabled on the page and Discard still works.

Enable the timer and its interval at install or update time:

```bash
sudo bash scripts/update.sh --auto-label-interval 1h
```

A row's age also gates it, independent of model freshness, set with
`AUTO_LABEL_DELAY_HOURS` (default 24) as an environment override on the
service. A model retrained five minutes ago does not make a row captured
four minutes ago trustworthy; give it time for a second, independent look.

**Keeping both models fresh.** The freshness check above means a static
model eventually blocks every row permanently, since every future
capture postdates it. `--training-csv` at install or update time
installs a second timer for this. It retrains the RandomForest, the
Isolation Forest, and the second model together against the CSV you
name, on `--retrain-interval` (default 7 days):

```bash
sudo bash scripts/update.sh --training-csv /path/to/training_data.csv --retrain-interval 7d
```

No default path is guessed. Point it at whatever CSV you already
maintain by hand. The retrain job does not need or use the passively
captured, unlabeled rows this whole feature exists to eventually
produce. It only uses your own reviewed and merged training data.

The same `--training-csv` value is also the file the dashboard's Merge
button appends to, so a merge lands in the data the next retrain reads.
Point it at a file you are prepared to grow. `update.sh` rewrites the
service unit on every run, setting the path only when the flag is
present. Running it without `--training-csv` turns Merge off until you
pass the flag again.

**Safe retraining (since 1.12.0).** A retrain run never replaces a working
model with a worse one:

- The retrain job skips itself unless the training CSV has grown by at
  least `FLOD_RETRAIN_MIN_NEW_ROWS` rows (default 500) since the
  RandomForest was last trained.
- The RandomForest and the second model replace the deployed model only
  when their held out accuracy is at least `FLOD_GATE_FLOOR` (default 0.90)
  and within `FLOD_GATE_TOLERANCE` (0.02) of the deployed model's.
- The Isolation Forest is checked on its outlier rates. It may flag at most
  `FLOD_GATE_BENIGN_CAP` (0.05) of benign windows, and its DDoS flag rate
  may fall at most `FLOD_GATE_OUTLIER_TOLERANCE` (0.10) below the deployed
  model's.
- A rejected candidate is discarded and the deployed model stays. The first
  model on a new install is always accepted. `FLOD_SKIP_GATE=1` bypasses the
  checks for one run.
- Each model is saved as a whole file at once. The previous one is kept
  beside it as `<model>.joblib.prev`, and `<model>.joblib.meta.json` records
  how the current one was trained. Copying the `.prev` file back restores it.

These variables are read by the retrain job, so set them on the retrain
service with `sudo systemctl edit ddos-stage2-retrain`. The defaults are
starting points.

**Tuning tag (since 1.12.0).** Each merge is recorded in
`<training csv>.ledger.json` with the sigma floor regime the rows were
captured under. `scripts/calibrate.py` writes a `FLOD_TUNING_TAG` line to
`/etc/ddos_stage1/tuning.env` that changes whenever the calibrated values
change. `install.sh` and `update.sh` take `--tuning-tag <NAME>` (letters,
digits, `.`, `_` and `-`) for a regime you set by hand, and a tag in the
tuning file takes precedence. The Auto Label page warns on a merge when the
tag differs from the previous merge, when the batch's sigma medians differ
from the training set's by more than half, or when a class would fall under
15% of the set. The merge still goes ahead.

**Capture under the tuning you deploy.** The Isolation Forest fits on
every feature column, including the sensor's learned standard deviations
(`sigma_h` and `sigma_r`), which depend on the sigma floors in
`/etc/ddos_stage1/tuning.env`. Rows captured under different floors than
the ones a model was trained on sit in a range the model has no experience
of. Run `scripts/calibrate.py` first and leave the floors alone for the
whole capture. Do not pool rows from a gateway with an older training set
without comparing those two columns first.

**How confident is confident.** The threshold is
`AUTO_LABEL_CONFIDENCE_THRESHOLD` (default 0.90). A shallow Random Forest
cannot report high probabilities on some traffic shapes. At a depth of
3, a large share of DDoS windows sit just under it. Since 1.6.1
`train.py` measures, for every tree depth, how often the model's correct
answers on held-out sessions reach the threshold. Among the depths that
tie on accuracy, it prefers the one reaching the threshold more often.
That was depth 6 on the lab training set, where depth 3 was chosen
before.

If runs stage far fewer DDoS rows than the capture file suggests, see
[Troubleshooting](Troubleshooting#auto-labeling-always-reports-zero-rows).

**What the capture files hold.** `ddos_capture.csv` receives only
windows the Random Forest called DDoS. `anomalous_capture.csv` receives
only windows the Isolation Forest flagged. Ordinary Normal and Flash
Crowd windows go into neither, so a run stages mostly DDoS rows.
Normal and Flash Crowd rows have to come from your own captures. From 1.6.1 a
window with no traffic at all is not written to the anomalous capture.

**Stage 2 settings.** These are environment variables on the
`ddos-stage2` service. `update.sh` rewrites the unit file on every run, so
set them with `sudo systemctl edit ddos-stage2` (a drop-in survives
updates) and restart the service.

| Variable | Default | Meaning |
|-|-|-|
| `LATENCY_LOG_INTERVAL_SECS` | 30 | Seconds between the `Latency: summary` log lines (handoff, inference, enforcement, window to rule, time spent per window). 0 turns them off. |
| `FLOD_SLOW_WINDOW_LOG_SECS` | 1.0 | A window that takes at least this long is logged with the time it spent in inference, the database, the flow snapshot and enforcement. |
| `FLOD_FLOWS_MAX_AGE_SECS` | 30 | Enforcement ignores the sensor's flow snapshot when it is older than this. |
| `FLOD_CAPTURE_PENDING_MAX_ROWS` | 5000 | Capture rows Stage 2 holds in memory while the auto-label job owns a capture file. Beyond this the oldest waiting rows are dropped. |
| `FLOD_REGIME_TOLERANCE` | 0.5 | Relative difference in the sigma medians at which a merge shows a warning. |
| `FLOD_MIN_CLASS_SHARE` | 0.15 | Smallest share a class may have in the training set after a merge before a warning shows. |
| `FLOD_TUNING_TAG` | unset | Label for the sigma floor regime, recorded on each merge. `scripts/calibrate.py` or `--tuning-tag` sets it. |

These are starting points for your own tuning.
