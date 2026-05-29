## Biped Platform Jump with Deep Reinforcement Learning

## Overview

In this assignment, you will train a simulated biped robot to **jump off a 1 m platform and land upright** using the **SAC (Soft Actor-Critic)** algorithm. The environment image and expected output is shown below:
![biped_pybullet_env](biped_pybullet_env.png)
<p align="center">
  <img src="sample.gif" alt="animated" />
</p>

The robot spawns on top of a 1 m tall platform and must:
1. **Crouch and leap** off the edge
2. **Maintain an upright orientation** during flight
3. **Land stably** on the ground below

The environment (`BipedJumpEnv` in [`utils.py`](utils.py)) wraps PyBullet: a 6-DoF biped (3 DoF per leg) (`assest/biped_.urdf`) spawns on a box platform and must reach a stable landing on the flat ground.

---

## Repository structure

```
Assignment-3/
├── main.py            # ← Entry-point YOU will implement (train / test / view)
├── utils.py           # Environment + hyperparameters + callback (provided)
├── assest/
│   ├── biped_.urdf    # Robot model (provided)
│   └── stair.urdf     # Stair model (provided — for reference)
├── requirements.txt   # Python dependencies
└── models jump/       # Saved models (created automatically during training)
```

---

## Setup

```bash
# 1. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt
```

> **Note:** PyBullet GUI rendering requires a display. On headless servers use `--render` only locally or via VNC/X11.

---

## Quick start

### Preview the environment
```bash
# Spawn the biped on the platform in the GUI (no model needed)
python main.py --mode view --task jump
```

### Train
```bash
# Train SAC for the default number of timesteps (set in utils.py)
python main.py --mode train --algo sac --task jump

# Quick smoke-test with fewer steps
python main.py --mode train --algo sac --task jump --timesteps 200000

# Train with GUI (slow — only for debugging)
python main.py --mode train --algo sac --task jump --render
```

Training produces:
- `models jump/sac_biped_goal.zip` — final model
- `models jump/sac_best/best_model.zip` — best checkpoint (by eval reward)
- `reward_curve_sac.png` — episode reward plot
- `logs/sac_monitor.csv` — per-episode stats

### Evaluate
```bash
# Evaluate the best SAC checkpoint (headless, 10 episodes)
python main.py --mode test --algo sac --task jump

# Evaluate with GUI rendering
python main.py --mode test --algo sac --task jump --render --episodes 5

# Evaluate a specific model file
python main.py --mode test --algo sac --task jump \
    --model_path "models jump/sac_best/best_model" \
    --episodes 10
```



---
## Hints and common issues
- **Robot falls off the platform immediately**: the spawn height is `z = 1.81 m` (platform top + standing height). If it falls in the first step, check that the URDF loaded correctly with `--mode view`.
- **No landing reward**: the agent must reach `z < 1.15 m` with both feet contacting the ground. Watch the height signal in the observation.
- **Very slow training**: make sure `render=False` (default). Only use `--render` for final demos.
- **Out of memory**: reduce `buffer_size` in `SAC_CONFIG` (e.g. `500_000`).
- **Crash checkpoint**: if you interrupt training with Ctrl+C, the model is saved as `sac_biped_crashsave.zip` so you don't lose progress.
- **TensorBoard**: `tensorboard --logdir logs/` then open `http://localhost:6006`.
---
## References
- Haarnoja et al. (2018). *Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL with a Stochastic Actor.* ICML.
- Stable-Baselines3 documentation: https://stable-baselines3.readthedocs.io
- PyBullet quickstart guide: https://pybullet.org
---
## Acknowledgements
Thanks Jagannath Prasad Sahoo [(@Jaggu2606)](https://github.com/Jaggu2606) for his help.