# PPO × SAC — Humanoid Locomotion Benchmark

An instrumented MuJoCo Humanoid-v4 benchmark for comparing **Proximal Policy Optimization (PPO)** and **Soft Actor-Critic (SAC)** under a fixed interaction budget. The project evaluates task return, forward motion, mechanical actuator demand, and responses to changes in dynamics and observations.

## Experimental workflow

![Training and evaluation workflow](figures/fig1_workflow.png)

- Two independently trained policies (one training seed, seed 0, per algorithm).
- 501,760 environment interactions per policy; 1,003,520 training interactions overall.
- Nominal training followed by deterministic evaluation in eight conditions: nominal, low/high floor friction, increased mass, reduced actuator transmission, observation noise, and two lateral-force magnitudes.
- Ten matched evaluation reset seeds per policy and scenario: 160 final episodes, plus 30 intermediate checkpoint episodes.
- MuJoCo physics step: 3 ms; control step: 15 ms; maximum episode horizon: 15 s.
- Positive net generalized actuator work is integrated at physics substeps. Mechanical cost of transport (CoT) normalizes this work by body weight and horizontal path length; it is not electrical energy consumption.

## Simulation snapshots

![Actual MuJoCo simulation frames showing PPO and SAC](figures/fig2_simulation.png)

Actual rendered RGB frames from the nominal evaluation (reset seed 100000): initial pose, common step 25, and the respective terminal steps (PPO 67; SAC 108). The images illustrate the simulated policies, not sustained walking or physical-robot experiments.

## Results

### Nominal performance

Means across ten reset episodes for each trained policy.

| Measure | PPO | SAC |
|---|---:|---:|
| Undiscounted return | 445.44 | 610.45 |
| Episode duration (s) | 1.248 | 1.789 |
| Signed mean root speed (m/s) | 0.595 | 0.389 |
| Net forward root displacement (m) | 0.724 | 0.575 |
| Positive mechanical work (J) | 662.7 | 1400.7 |
| Mechanical CoT | 1.718 | 3.076 |
| Episodes reaching the 15 s horizon | 0/10 | 0/10 |

The observed SAC policy had 37.0% higher mean return and the observed PPO policy had 44.2% lower mean mechanical CoT. Return and physical locomotion metrics capture different aspects of behavior.

### Training checkpoints

![Nominal checkpoint evaluation return](figures/fig3_learning.png)

Filled markers show mean and sample standard deviation across three reset episodes per checkpoint. Final open diamonds show the separate ten-episode evaluation. These are not uncertainty intervals across independently trained policies.

### Speed versus mechanical cost

![Episode-level speed and mechanical cost of transport](figures/fig4_tradeoff.png)

Each point represents one final nominal episode; large markers represent conditional means. Higher signed speed and lower CoT describe distinct aspects of performance.

### Scenario sensitivity

![Relative change across scenarios and metrics](figures/fig5_sensitivity.png)

Changes relative to each policy's own nominal result. Across all eight scenario means, SAC had higher return and longer duration, whereas PPO had higher signed mean root speed and lower mechanical CoT. Increased or decreased metrics do not necessarily imply better performance.

### Lateral-force exposure

![Episode survival and delayed lateral-force onset](figures/fig6_exposure.png)

The lateral push begins at 2 s. All PPO episodes ended before this time; only three SAC episodes per push scenario lasted beyond onset. Therefore unchanged PPO outcomes cannot be interpreted as disturbance rejection. Duration provides an exposure proxy, not measured delivered impulse. Neither policy survived the 15 s horizon in any final evaluation.

## Reproduce the benchmark

The single-file [main.py](main.py) is designed for **Google Colab** and contains the source package, dependency installation, training, evaluation, checkpoint recovery, image capture, analysis, and result export.

1. Open a new Google Colab notebook; optionally select a GPU runtime.
2. Run the following in one cell (clone only once per runtime, or upload `main.py` directly to the Colab Files panel):

   ```python
   !git clone https://github.com/vitor-souza-ime/pposac-humanoid-robustness.git
   %run /content/pposac-humanoid-robustness/main.py
   ```

3. Authorize Google Drive mounting. The script prepares its managed Python 3.11 runtime automatically; no manual virtual environment is required. PPO uses CPU; SAC uses CUDA when available and falls back to CPU otherwise.
4. Keep the settings and Drive paths unchanged to resume after interruption. The default checkpoint interval is 100,000 transitions; the latest successfully saved checkpoint is the recovery point. SAC recovery includes replay state, but restarts the simulator episode.
5. Monitor progress and training ETA in the notebook. A runtime with GPU availability is recommended for SAC; actual time depends on the device and Colab availability.

Outputs are written persistently to:

```text
MyDrive/PPOxSAC_SingleSeed/
├── results/       # models, logs, evaluation records, analysis and simulation images
└── exports/       # consolidated ZIP exports
```

Allow at least 10 GB available Drive space for checkpointing. The optional pilot mode is separate from the full two-policy experiment.

## Evaluation data

- [Final episode-level evaluations (CSV)](data/episode_level_final_evaluations.csv)
- [Intermediate checkpoint evaluations (CSV)](data/episode_level_checkpoint_evaluations.csv)

The figures above are generated from archived evaluation records and actual MuJoCo renders. The original run used a CPU for PPO and a Tesla T4 GPU for SAC; SAC resumed from the 300,000-step checkpoint. Observed training times were approximately 33.82 and 140.69 minutes respectively, including the practical effects of the training configuration and recovery. These are not controlled same-device speed measurements.

## Scope and interpretation

This is a descriptive, limited-budget benchmark. Ten episode resets do not replace independent training seeds; the results do not establish statistical superiority of either algorithm. The short episodes are transient locomotion rather than fully developed sustained gait. The mechanical work estimate does not quantify battery consumption. Simulation findings should not be extrapolated directly to physical robots.

## Maintainer

Vitor Amadeu Souza
