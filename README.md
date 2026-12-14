# DS-AD-vibration — Vibration Anomaly Detection and Alerting

Anomaly detection and alerting for industrial machines monitored by vibration sensors
(velocity and acceleration RMS on three axes, sampled every few minutes).

The system has three product requirements:

1. **Detect high-vibration anomalies** relative to each machine's normal baseline.
2. **Avoid repetitive alerts** for the same ongoing event.
3. **Re-alert on escalation** when the condition gets worse after an alert.

The full write-up (in Portuguese) is in [`REPORT.md`](REPORT.md).

## Results

Evaluated on 29 scenarios (one asset each) with 29 labeled incidents. An alert is a true
positive when its timestamp falls inside an incident window.

| Approach | TP | FP | FN | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| Original baseline | 5 | 14 | 24 | 0.26 | 0.17 | 0.21 |
| Tuned baseline (notebook only) | 16 | 12 | 13 | 0.57 | 0.55 | 0.56 |
| PCA (Hotelling T² + SPE) | 18 | 17 | 11 | 0.51 | 0.62 | 0.56 |
| **Sustained level (default, run by `main.py`)** | **17** | **3** | **12** | **0.85** | **0.59** | **0.69** |
| Sustained level, leave-one-scenario-out | 14 | 5 | 15 | 0.74 | 0.48 | 0.58 |

![Precision, recall and F1 of the four approaches](docs/figures/scoreboard.png)

## Approach

**Detection** (`classes/anomaly_model.py`)

- Works on the velocity norm and the acceleration norm, using only samples where the
  machine is running.
- The baseline is the 99th percentile of each norm in the fit data.
- Each window scores its last 3 hours: the *sustained level* is the value the vibration
  stayed at or above for at least 35% of that span (about one hour).
- Severity = sustained level ÷ baseline, taking the worse of the two norms. A window is
  anomalous at severity ≥ 1.5.

**Alerting** (`classes/alert_engine.py`)

- The first anomalous window opens an event and raises an alert.
- While the event is open, a new alert is raised only when severity reaches 2× the
  severity of the last alert.
- The event closes after 24 hours (measured on timestamps) without an anomalous window.

**Pipeline** (`hyperparameters/pipeline_hyperparams.yaml`)

- 12-hour windows with a 30-minute step.
- The window is longer than the largest telemetry gap (10.1 h), so analysis does not stop
  at gaps. Only the last 3 hours are scored, so the long window adds no reaction delay.

The PCA detector and a window-count alert engine are kept as alternatives
(`classes/pca_model.py`, `classes/window_alert_engine.py`). They are used by the analysis
notebook only.

## Repository structure

```
classes/
  anomaly_model.py         default detector (sustained level / baseline)
  alert_engine.py          default alert engine (onset, escalation, re-arm)
  pca_model.py             alternative detector (PCA, T² + SPE)
  window_alert_engine.py   alternative alert engine (consecutive-window counts)
  interface.py             data classes and hyperparameter schemas (pydantic)
  data_pipeline.py         windowing and model/engine wiring
hyperparameters/           YAML configuration for every component
labels/incidents.yaml      ground-truth incident windows
notebooks/
  eda.ipynb                exploratory data analysis
  detection_analysis.ipynb baseline diagnosis, experiments and final evaluation
docs/figures/              figures used in REPORT.md
utils/                     data loading, evaluation and plotting
main.py                    runs the full experiment
```

## Data

The dataset is not included in this repository. Place the parquet files in `data/`
(git-ignored):

- `vibe_data_fit_{i}.parquet`: historical data used to learn each asset's baseline.
- `vibe_data_pred_{i}.parquet`: data the model runs inference on.

Columns: `sampled_at` (UTC), `uptime` (bool), `vel_rms_{x,y,z}` (mm/s), and
`accel_rms_{x,y,z}` (g).

## How to run

With [uv](https://docs.astral.sh/uv/):

```bash
uv run main.py                 # fit, predict, save metrics and show plots
uv run main.py --no-plot       # without plots
uv run main.py --no-save       # without writing output files
uv run jupyter lab notebooks/detection_analysis.ipynb
```

With plain `python` (3.10+):

```bash
python -m venv .venv && source .venv/bin/activate
pip install numpy pandas pyyaml plotly pyarrow pydantic
pip install jupyterlab ipykernel   # only for the notebooks
python main.py --no-plot
```

Outputs are written to `experiment_outputs/` (git-ignored):

- `metrics_scenario_{i}.json`: TP, FP, FN, precision, recall and F1 for each scenario.
- `metrics_all_scenarios.json`: the same metrics aggregated over all scenarios.
