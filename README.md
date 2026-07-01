# Random Walks in $R^2$ — Simulations and Recurrence Analysis

This repository contains a Data Science project focused on simulating and analyzing the behavior of random walks in a two-dimensional continuous state space ($\mathbb{R}^2$). The project investigates how different step-increment distributions influence the recurrence behavior of a Markov chain.

*Note: The Jupyter Notebook, code comments, and theoretical notes within this repository are written in English.*

---

## 🎯 Aim of the Project
The core objective is to analyze how a random walk behaves over a large number of steps when its increments follow various probability distributions. Specifically, the project explores the concept of **recurrence** — testing whether the process returns infinitely often to an arbitrarily small neighborhood ($\varepsilon$-circle) around its starting point $S_0 = (0,0)$.

The project is structured into three main phases:
1. **Theoretical Background:** Formulating the mathematical framework of Markov chains and increment distributions.
2. **Simulations of Random Walks:** Implementing efficient simulation loops in Python.
3. **Visualization & Interpretation:** Plotting trajectories and evaluating return statistics.

---

## 📊 Theoretical Framework & Distributions

A random walk in $\mathbb{R}^2$ is modeled as a continuous state-space Markov chain:
$$S_0 = x_0 \in \mathbb{R}^2, \quad S_n = x_0 + \sum_{k=1}^{n} X_k$$

The simulation benchmarks three distinct types of independent and identically distributed (i.i.d.) increments ($X_k$):
1. **Gaussian (Normal) Distribution:** $X_n \sim N(0, \sigma^2 I_2)$ — standard baseline walk with well-defined mean and variance.
2. **Uniform Distribution:** $X_n^{(i)} \sim U(-a, a)$ — bounded increments mapping step movements across a flat probability block.
3. **Cauchy Distribution (Heavy-Tailed):** Equivalent to a $t$-student distribution with 1 degree of freedom ($\nu = 1$). Unlike Gaussian models, the Cauchy distribution has an undefined mean and variance, creating long, unpredictable "jumps" due to its heavy tails.

---

## ⚙️ Simulation Setup & Key Metrics

The pipeline is governed by configurable parameters within the notebook:
* `N = 10000` (Number of steps per walk)
* `epsilon = 0.5` (The radius of the $\varepsilon$-neighborhood determining a "return" to origin)
* `reps = 50` (Number of independent iterations to compute robust statistical estimates)

### Captured Metrics:
* **Estimated Probability of Return:** The empirical probability that the particle enters the $\varepsilon$-circle at least once during $N$ steps.
* **Estimated Conditional Expected Return Time ($\tau_\varepsilon$):** The average number of steps it takes for the particle to make its first return to the origin, conditioned on it successfully returning.

---

## 📁 Repository Structure

* `Project_Python_for_Data_Science.ipynb` — The primary Jupyter Notebook containing the mathematical equations, core simulation function (`simulation`), experimental loops, output logs, and interactive visualization charts.

---

## 🛠️ Tools & Libraries Used

* **Python** (v3.x recommended)
* **NumPy** — Vectorized cumulative sums (`np.cumsum`) and linear algebra norm calculations (`np.linalg.norm`) for high-performance path computation.
* **Matplotlib** — Generation of spatial path charts and Empirical Cumulative Distribution Function (ECDF) step-plots.

---

## 🚀 How to Run

1. Clone this repository to your local workspace or open it inside Google Colab.
2. Ensure you have a standard Python environment with the required libraries installed:
   ```bash
   pip install numpy matplotlib jupyter
