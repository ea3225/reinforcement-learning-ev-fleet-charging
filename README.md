# Reinforcement Learning for EV Fleet Charging

## Overview

This project develops a Reinforcement Learning (RL) agent for online scheduling of an electric vehicle (EV) fleet under uncertain electricity prices and charging demand.

The objective is to minimize total operational cost while ensuring vehicles meet their charging requirements before departure. Unlike optimization approaches that rely on perfect future information, the RL agent makes decisions sequentially using only the current system state.

The implemented solution uses a Deep Q-Network (DQN) with Double DQN updates and a target network to learn charging policies through interaction with the environment.

---

## Academic Context

This project was completed as part of the graduate course:

**AI for Financial Engineering and Operations Research (IEOR E4010)**
Columbia University

The environment specification, assignment framework, and starter code were provided by the course staff. The reinforcement learning implementation, experiments, model design decisions, and analysis included in this repository are my own work.

---

## Problem Description

The environment models the charging of a fleet of 20 electric vehicles over a 24-hour horizon.

The agent must determine charging decisions in real time while facing:

* Uncertain electricity prices
* Vehicle arrivals and departures
* Vehicle-specific charging requirements
* Grid capacity limitations

The objective is to balance:

1. Electricity charging cost
2. Penalties for unmet charging requirements

---

## Reinforcement Learning Formulation

### State Space

The agent observes information describing:

* Current electricity price
* Vehicle state of charge (SoC)
* Vehicle connection status
* Remaining time until departure
* Recent price history
* Short-term pricing signals

The resulting state representation contains 71 features.

### Action Space

The action corresponds to selecting how many vehicles should be charged at the current decision step.

Charging priority is assigned to vehicles with the earliest departure times.

### Reward Function

The reward is defined as:

Reward = -(Energy Cost + Departure Penalty)

This encourages the agent to learn policies that simultaneously reduce charging cost and satisfy charging requirements.

### Episode Definition

* One episode corresponds to one day
* 96 decision periods (15-minute intervals)

---

## Model Architecture

The final agent uses a Deep Q-Network (DQN) enhanced with:

* Double DQN updates
* Target network stabilization
* Experience replay
* Epsilon-greedy exploration
* Gradient clipping
* Soft target updates

### Neural Network

Input:

* 71-dimensional state vector

Hidden Layers:

* Linear(71, 256) + ReLU
* Linear(256, 256) + ReLU

Output:

* Q-values for 21 possible charging actions

---

## Training Configuration

Key training parameters:

| Parameter           | Value  |
| ------------------- | ------ |
| Episodes            | 6000   |
| Learning Rate       | 5e-4   |
| Discount Factor (γ) | 0.99   |
| Replay Buffer Size  | 20,000 |
| Batch Size          | 64     |
| Initial ε           | 1.0    |
| Final ε             | 0.05   |
| Soft Update τ       | 0.005  |

---

## Results

The training process shows a substantial reduction in total operational cost.

Key observations:

* Total cost decreased from approximately 35–40 during early training to around 23–25 after convergence.
* Departure penalties dropped significantly as the agent learned to prioritize urgent charging needs.
* Energy cost stabilized at lower levels while maintaining charging performance.
* The RL agent consistently outperformed the online greedy charging policy.
* Performance remained below the offline optimal benchmark, which has access to perfect future information.

The learned policy successfully balances cost efficiency and charging reliability under uncertainty.

---

## Data Availability

The original datasets used in this project are not included in this repository.

The data and environment files were provided as part of Columbia University's *AI for Financial Engineering and Operations Research* course and are therefore not redistributed here.

The repository focuses on the reinforcement learning implementation, training procedure, and experimental analysis. The code can be adapted to equivalent EV charging environments with the same state and action structure.

Some utility functions from the original course framework are not redistributed in this repository. Visualizations may require adapting or replacing those helper functions.

---

## Repository Structure

```text
reinforcement-learning-ev-fleet-charging/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── ev_fleet_charging_rl.ipynb
└── report/
    └── AI final report.pdf
```

---

## Technologies

* Python
* PyTorch
* NumPy
* Gymnasium
* Reinforcement Learning
* Deep Q-Networks (DQN)

---

## Report

The repository focuses on the Reinforcement Learning component of a broader course project on EV charging optimization.

The accompanying report contains:
- Part 1: Electricity price forecasting using Gradient Boosting Machines (developed by Tinna Saemundsdottir)
- Part 3: Reinforcement Learning for online EV fleet charging (my primary contribution)

My work focused on the RL formulation, DQN implementation, training, evaluation, and the corresponding report sections.

## My Contribution

My work focused on the reinforcement learning component of the project, including:

* RL problem formulation
* DQN implementation
* Double DQN enhancements
* Training and hyperparameter tuning
* Performance evaluation and analysis
* Project documentation and reporting

---

## References

This repository contains only the reinforcement learning component of the broader EV charging project. The original project also explored electricity price forecasting and optimization-based charging approaches.
