# Towards the Evaluation of Reinforcement Learning
## Comparison of PPO, DQN, and A2C on the Paddle-Ball System

This repository contains the implementation and experimental evaluation of three reinforcement learning algorithms — PPO, DQN, and A2C — applied to a hybrid dynamical Paddle-Ball system.  
The project investigates differences in learning efficiency, stability, and final performance when solving a discrete–continuous control problem.

---

## Project Overview

The Paddle-Ball environment models a physical system in which a ball falls under gravity, while the agent controls a paddle that should hit the ball and keep it in motion.  
The simulation is performed using **malbrid**, which supports hybrid dynamics combining continuous motion and discrete transitions.  
The goal is to analyze and compare how PPO, DQN, and A2C handle this control problem.

---

## Technical Stack

**Language:** Python 3.10+  
**Libraries:**
- stable-baselines3  
- gymnasium  
- malbrid  
- matplotlib  
- pandas  

**Algorithms examined:**
- PPO (on-policy policy gradient with clipping)  
- DQN (off-policy value-based learning with replay buffer)  
- A2C (on-policy actor–critic method)  

---

## Environment Description: PaddleBallEnv

### State Space (normalized)

Each observation consists of:

1. Ball position  
2. Ball vertical speed  
3. Paddle position  

### Action Space

- `0` = no action  
- `1` = upward paddle movement  

---

## Reward Function (as implemented)

The reward function consists of three components:

### 1. Positional shaping reward
Encourages the paddle to stay close to the falling ball:

\[
r_{\text{pos}} = 0.02 \cdot e^{-|x - p|}
\]

### 2. Contact reward based on bump energy delta

At each step:

\[
\Delta b = \text{bumpEnergy}_t - \text{bumpEnergy}_{t-1}
\]

Reward assignment:

| Situation | Reward |
|----------|--------|
| Correct hit (Δb > 0) with upward paddle | +10 |
| Correct hit with still paddle | −1 |
| Incorrect hit (Δb < 0) with upward paddle | −3 |
| Incorrect hit with still paddle | 0 |

This encourages correctly timed upward paddle movement.

### 3. Terminal conditions

Episodes terminate early if:

- The ball becomes almost stationary: `−5`  
- The episode reaches its maximum number of steps  

All rewards are clipped to the range **[−10, 10]** for stability.

---

## Installation

```bash
pip install gymnasium stable-baselines3 matplotlib pandas malbrid
