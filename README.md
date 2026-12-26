# Decoupled Noise Effects on Surface-Code Memories

Simulation code and results for a study of how a **surface-code quantum memory** behaves when
**gate noise**, **measurement (readout) noise** and **idle noise** are varied separately
("decoupled"), instead of being tied to a single noise rate.

A paper based on this work is currently **under review**.

## In short

- **Tools:** circuits are made with [Stim](https://github.com/quantumlib/Stim)'s built-in
  surface-code generator (`stim.Circuit.generated`), sampled with Stim / [Sinter](https://pypi.org/project/sinter/),
  and decoded with [PyMatching](https://github.com/oscarhiggott/PyMatching) (minimum-weight perfect matching).
- **Noise model:** standard circuit-level depolarizing noise.
  Gate noise = depolarizing after every Clifford gate, measurement noise = bit flip before every measurement,
  idle noise = depolarizing on data qubits at the start of every round.
- **Error bars:** every failure rate comes with a **95% Wilson confidence interval**.

## What we studied and what we found

**1. Measurement-noise sensitivity** (rotated code, d = 3, 5, 7, T = d rounds, 10,000 shots per point)
- Gate noise fixed at 0.1%, 0.5% or 1.0%; measurement noise swept from 1% to 16%.
- At 0.1% and 0.5% gate noise, larger codes help when readout noise is low, but the advantage disappears as readout noise grows, and at high readout noise d = 3 becomes best.
- At 1.0% gate noise, a larger code is worse at every readout level (above threshold).

**2. Distance crossover** (100,000 shots per point)
- At 0.1% gate noise, d = 5 and d = 7 cross at about **8.4–9.2%** measurement noise.
- At 0.5% gate noise, d = 3, 5 and 7 meet at about **6.0–6.5%**, and from 7% the order fully reverses (d = 3 is best).
- So raising gate noise from 0.1% to 0.5% lowers the tolerable readout noise by about 2.5 percentage points.

**3. Optimal number of syndrome rounds T under idle noise** (unrotated code, d = 5, 50,000 shots per point)
- **Model 1:** fixed idle noise of 0.1% per round. More rounds means longer storage, so the total failure rises with T,
  while the estimated error *per round* keeps falling.
- **Model 2:** a fixed *total* idle-noise budget spread over T rounds (fixed storage time).
  The best T grows with the budget: about **T = 4** for a 0.5% budget, **T = 15** for 4%, and **T = 20** for 8%.

**Limitations:** symmetric depolarizing noise only (real hardware has different T1 and T2), rounds treated as instantaneous,
and the idle-noise study uses d = 5 only.

## Folder layout

```
scripts/    code for each experiment (Python scripts + one Jupyter notebook)
results/    saved CSV data and plots, one folder per experiment
requirements.txt
```

| Code (in `scripts/`) | Saved results (in `results/`) |
|---|---|
| `decoupled_sweeper.ipynb` | `measurement_noise/` (data, settings, raw Sinter output, 3 plots) |
| `02_uncertainty_analysis.py` | `measurement_noise_uncertainty/` (same data with Wilson intervals + plots) |
| `crossover_sweep_100k_py.py` | `crossover_gate_0p1/` |
| `crossover_sweep_p0005.py` | `crossover_gate_0p5/` |
| `refined_100k_gate0p1_py.py` | `refined_100k/` (extra 100k-shot check of four d = 5 vs d = 7 points) |
| `optimal_t_under_fixedideal.py` | `fixed_idle_noise_model1/` and `model_2_part_2/` |

The exact settings of the measurement-noise sweep (distances, noise values, shots, library versions)
are in `results/measurement_noise/experiment_settings.json`.

## How to run

Python 3.10 or newer.

```bash
pip install -r requirements.txt
python scripts/crossover_sweep_p0005.py
```

- Run the scripts from the top folder of this repository.
- Each script saves its CSV and plots into a new folder (for example `crossover_sweep_results_gate0p5/`),
  so the saved files in `results/` are never overwritten.
- The 100,000-shot sweeps can take a long time on a laptop; Google Colab or Linux works well.
- The idle-noise script uses fixed random seeds, so it reproduces the saved numbers exactly.
  Sinter runs are not seeded, so a new run gives numbers within the error bars.

## Authors

Kathirkanth G, Sanjaiyan D, Dr. P. Ajitha
