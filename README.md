[readme.md](https://github.com/user-attachments/files/35597682/readme.md)
# MDP Value Iteration Explorer

An interactive, browser-based educational visualization tool that demonstrates how a **Markov Decision Process (MDP)** solves a stochastic grid-world navigation problem in real time using **Value Iteration** (Dynamic Programming).

## Live Demo

Once hosted via GitHub Pages, access the interactive simulator at:
`https://<your-username>.github.io/<your-repo-name>/`

## Features

* **Real-Time Bellman Optimality Updates:** Step through synchronous value updates one sweep at a time (`Step →`) or run continuous automated iterations (`▶ Run`).

* **Interactive Hyperparameter Controls:**

  * **Discount Factor (**$\gamma$**):** Adjust from `0.00` to `0.99` (default `0.90`) to observe how future reward weighting impacts optimal routing.

  * **Slip Probability:** Adjust unintended movement from `0%` to `50%` (default `20%`) to see how environmental risk pushes optimal paths away from the pit.

  * **Animation Speed:** Control sweep pacing between `100 ms` and `1200 ms`.

* **Visual Telemetry & Toggles:** Toggle state values, optimal policy arrows, and greedy agent traversal while monitoring **Iteration**, **Maximum Value Change (**$\Delta$**)**, **Convergence %**, and **Agent Coordinates**.

* **Zero Dependencies:** Built entirely in a single, self-contained HTML/CSS/JavaScript file—no build tools or external libraries required.

## Environment Architecture

The simulation operates on a 4×4 grid world (16 total states):

| Element | Grid Coordinate | Reward / Behavior | 
| ----- | ----- | ----- | 
| **Start State (`S`)** | `(3,0)` | Initial agent spawn; incurs a `−0.04` step cost | 
| **Goal State** | `(0,3)` | Terminal absorbing state (`+10` reward) | 
| **Pit State** | `(3,3)` | Terminal absorbing state (`−10` penalty) | 
| **Wall Obstacle** | `(1,1)` | Impassable; colliding keeps the agent in place | 
| **Ordinary Cells** | Remaining 12 cells | Non-terminal states with a `−0.04` living penalty | 

## Mathematical Formulation

At each sweep, every non-terminal, non-wall state updates its value estimate using the **Bellman Optimality Equation**:

$$
V(s) \leftarrow \max_a \sum_{s'} P(s' \mid s, a)\,[R(s, a, s') + \gamma V(s')]
$$

* **Transition Model (**$P$**):** An intended action succeeds with probability $1 - \text{slip}$, while the remaining probability is divided equally ($\text{slip} / 2$) between the two perpendicular directions.

* **Convergence Criterion:** Execution stops automatically when the maximum value shift across all states drops below $\Delta < 0.0001$ (or at 500 sweeps).

## Getting Started

### Run Locally

1. Clone this repository or download [mdp_value_iteration_explainer.html](https://github.com/Bhargav-Makireddi/MDP-value-iteration-explorer/blob/main/mdp_value_iteration_explainer.html "mdp_value_iteration_explainer.html").

2. Double-click [mdp_value_iteration_explainer.html](https://github.com/Bhargav-Makireddi/MDP-value-iteration-explorer/blob/main/mdp_value_iteration_explainer.html "mdp_value_iteration_explainer.html") to open it in any modern web browser.

### 
