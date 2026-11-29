# SafeBench: Evaluating Planning and Control Agents

**CMU 24-784 — Trustworthy AI | Challenge 3**

This project evaluates autonomous-driving planning and control in the [SafeBench](https://github.com/trust-ai/SafeBench) / [CARLA](https://carla.org/) simulator. It compares a rule-based PID controller with a **Soft Actor-Critic (SAC)** reinforcement-learning policy, using the course's `24784_s23_c3` branch as the starting point.

## Project overview

The assignment consists of three experiments:

1. **Rule-based controller:** Evaluate CARLA's `BasicAgent` and tune its lateral and longitudinal PID gains on safety-critical scenarios.
2. **SAC training:** Train a continuous-control SAC agent on ordinary driving scenarios and record episode rewards.
3. **Safety-critical evaluation:** Evaluate the saved SAC policy on the same 32 safety-critical scenarios and compare it with the rule-based agent.

The evaluations run **32 scenarios** in batches of four. Training and evaluation were run on an AWS EC2 `g5.4xlarge` instance with an NVIDIA A10G GPU and CARLA 0.9.13.

## Results

| Evaluation metric | Rule-based PID | SAC |
|---|---:|---:|
| Collision rate | 0.69 | **0.38** |
| Out-of-road length | **0.03** | 0.05 |
| Distance to route | **0.07** | 0.24 |
| Incomplete route | 0.38 | **0.16** |
| Running time (normalized) | **0.53** | 0.54 |
| Final weighted cost (lower is better) | 0.453 | **0.283** |

Compared with PID, SAC achieved approximately **44.9% lower collision rate**, **57.9% lower route incompletion**, and **37.5% lower final weighted cost**. The rule-based agent, however, tracked its route more closely and had slightly less off-road travel. Thus, SAC improved overall safety and task completion in these tests, at the expense of tracking accuracy. PID is simpler to tune and explain and requires no learning phase; SAC requires substantial simulator-based training. Both methods incur relatively modest policy-inference cost compared with simulator training, though inference latency was not separately benchmarked here.

**Scoring note:** In this course branch, `final_score` is implemented as a weighted, normalized *cost*; **lower is better**. Results reflect this evaluation setup and do not establish superiority on other routes, seeds, or traffic distributions.

## SAC training reward

![SAC episode reward during training](sac_training_progress.png)

The archived checkpoint is [`model.sac.0.0049.torch`](submission/models/model.sac.0.0049.torch), saved after **50 completed training episodes** (the filename uses a zero-based episode index). This is an **early checkpoint**, not a fully converged 2,000-episode training run.

- [Training reward history (`results.pkl`)](submission/results/exp/exp_sac_ordinary_seed_0/training_results/results.pkl)
- [SAC checkpoint (`.torch`)](submission/models/model.sac.0.0049.torch)

## Evaluation videos

Each MP4 shows a batch of four scenarios in the SafeBench visualization.

| Evaluation | Video directory | Coverage |
|---|---|---|
| Rule-based PID, final | [PID evaluation videos](submission/videos/exp/exp_basic_standard_seed_0/video/2026-11-28_20-26-56/) | 8 MP4s / 32 scenarios |
| SAC, final | [SAC evaluation videos](submission/videos/exp/exp_sac_standard_seed_0/video/2026-11-28_23-04-58/) | 8 MP4s / 32 scenarios |
| PID parameter experiments | [PID tuning videos](submission/videos/) | Additional four-scenario tests |

The final evaluations are also preserved as data files:

- [PID evaluation records and metrics](submission/results/exp/exp_basic_standard_seed_0/eval_results/)
- [SAC evaluation records and metrics](submission/results/exp/exp_sac_standard_seed_0/eval_results/)
- [Results summary table](submission/evaluation_results.md)

> Files in `submission/` are archived outputs. The working evaluation logs in `log/` and intermediate model checkpoints are excluded from Git tracking.

## Repository structure

```text
SafeBench/
├── safebench/
│   ├── agent/
│   │   ├── basic.py                 # Rule-based CARLA BasicAgent wrapper
│   │   ├── rl/sac.py                # SAC policy, training, checkpoints
│   │   └── config/
│   │       ├── basic.yaml           # PID agent configuration
│   │       ├── basic_tune.yaml      # PID tuning configuration
│   │       └── sac.yaml             # SAC training configuration
│   └── scenario/config/
│       ├── ordinary.yaml           # SAC training scenarios
│       ├── standard.yaml           # Safety-critical evaluation scenarios
│       └── standard_tune.yaml      # Smaller scenario subset for tuning
├── scripts/run.py                 # Main train/evaluate entry point
├── sac_training_progress.png      # SAC reward curve
└── submission/
    ├── evaluation_results.md
    ├── models/                    # Selected SAC checkpoint
    ├── results/                   # Saved evaluation/training pickle files
    └── videos/                    # Evaluation and tuning MP4s
```

## Running the experiments

Prerequisites: Ubuntu, Python 3.8, CARLA 0.9.13 running on port 2000, and the Python dependencies listed in `requirements.txt`. The repository is based on the course branch `24784_s23_c3`.

```bash
# Start CARLA in a separate terminal
cd "$CARLA_ROOT"
./CarlaUE4.sh -prefernvidia -RenderOffScreen -carla-port=2000
```

From the SafeBench repository root, with its Conda environment activated:

```bash
# Rule-based agent: 32 safety-critical scenarios
SDL_VIDEODRIVER=dummy python scripts/run.py \
  --agent_cfg basic.yaml --scenario_cfg standard.yaml \
  --num_scenario 4 --mode eval --save_video

# SAC: ordinary-scenario training (default config specifies 2,000 episodes)
SDL_VIDEODRIVER=dummy python scripts/run.py \
  --agent_cfg sac.yaml --scenario_cfg ordinary.yaml \
  --num_scenario 4 --mode train_agent

# SAC: 32 safety-critical scenarios, loads latest available checkpoint
SDL_VIDEODRIVER=dummy python scripts/run.py \
  --agent_cfg sac.yaml --scenario_cfg standard.yaml \
  --num_scenario 4 --mode eval --save_video
```

**Note:** The code reuses existing evaluation records for the same experiment name. Use a unique `--exp_name` to keep experiments separate. To reproduce the archived SAC evaluation, ensure the intended checkpoint is present at `safebench/agent/model_ckpt/sac/` before running.

## Credits

Built from the [SafeBench](https://github.com/trust-ai/SafeBench/tree/24784_s23_c3) course branch, using CARLA and the included SAC implementation. Original project licensing and acknowledgments are preserved in [LICENSE](LICENSE).
