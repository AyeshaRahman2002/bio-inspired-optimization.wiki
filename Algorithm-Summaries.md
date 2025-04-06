This page provides an in-depth explanation of the three core algorithms used in our research project: Marine Predators Algorithm (MPA), Particle Swarm Optimization (PSO), and the hybrid LM-IMPA (Levenberg-Marquardt + Improved MPA).

# **1. Marine Predators Algorithm (MPA)**
Official Paper: [Marine Predators Algorithm: A Nature-Inspired Metaheuristic](https://www.sciencedirect.com/science/article/pii/S0957417420302025)
## Overview
MPA is introduced to overcome common limitations in traditional nature-inspired metaheuristics:
* Slow convergence
* Prone to local optima
* Poor balance between exploration and exploitation
Inspired by the efficient hunting behavior of marine predators, MPA simulates the adaptive switching between local and global search modes using:
* Brownian motion (small local steps)
* Lévy flights (long-distance jumps)

## **Biological Inspiration**
Marine predators such as sharks and tuna alternate between different movement strategies:
* **Brownian Motion**: Used when prey is abundant; results in steady, local movements.
* **Lévy Flights**: Used when prey is sparse; involves large, random steps based on heavy-tailed distributions.
MPA models this behavior to adaptively switch between exploration and exploitation.

## **Algorithm Phases**
MPA simulates three phases based on the energy levels of predator and prey:
Phase | Condition | Motion Used | Purpose
-- | -- | -- | --
Phase 1 | Predator > Prey (High) | Brownian Motion | Global Exploration
Phase 2 | Predator ≈ Prey | Mix of Lévy & Brownian | Balanced Search
Phase 3 | Predator < Prey (Low) | Lévy Flight | Local Exploitation

## **Key Operators**
* Elite Matrix: Stores the best solution found so far; guides the movement of other solutions.
* FADs Effect (Fish Aggregating Devices): Adds randomness to maintain diversity and avoid premature convergence.
* Solution Agents: Represented as predator and prey matrices; updated relative to elite.
Each iteration updates all non-elite agents based on their interaction with the elite solution using motion rules and FADs.

## **Performance & Evaluation**
MPA was benchmarked on:
* 29 classical functions
* CEC 2019 real-world benchmarks

MPA outperformed:
* PSO
* Genetic Algorithms (GA)
* Differential Evolution (DE)
* Grey Wolf Optimizer (GWO)
* Whale Optimization Algorithm (WOA)

Observed Benefits:
* Strong balance between exploration and exploitation
* High global search accuracy
* Faster convergence in complex landscapes

## **Complexity**
Time Complexity: O(N × D × T)
* N = Population size
* D = Problem dimension
* T = Iterations

## **Code**
GitHub: [Marine Predators Algorithm Implementation](https://github.com/afshinfaramarzi/Marine-Predators-Algorithm)

# **2. Particle Swarm Optimization (PSO)**
Official Paper: [A New Optimizer Using Particle Swarm Theory (1995)](https://ieeexplore.ieee.org/document/488968)

## **Biological Analogy**
PSO is inspired by the social behavior of animals such as birds and fish.
Each particle represents a candidate solution, guided by:
* Its own best experience (personal best)
* The group’s best knowledge (global best)
Over time, the swarm converges toward promising regions in the search space.

## **Core Components**
* Particles: Candidate solutions
* Velocity: Directional update
* Position: Current coordinates in the solution space
* pBest: Best position a particle has found
* gBest: Best position found by the entire swarm

## **Update Equations**

### **Velocity Update**
```
v_i(t+1) = w ⋅ v_i(t) + c_1 ⋅ r_1 ⋅ (pBest_i - x_i(t)) + c_2 ⋅ r_2 ⋅ (gBest - x_i(t))
```

### **Position Update**
```
x_i(t+1) = x_i(t) + v_i(t+1)
```

### **Parameter Definitions**
- **`w`**: Inertia weight — controls the momentum of the particle  
- **`c1`, `c2`**: Learning factors (cognitive and social coefficients)  
- **`r1`, `r2`**: Random numbers drawn from a uniform distribution in [0, 1]  

## **Parameter Tuning**
* Inertia weight (w): Controls exploration vs exploitation
  * Higher: More global search
  * Lower: More local refinement
* Cognitive Component (c1): Trust in personal knowledge
* Social Component (c2): Trust in group knowledge

## **Performance & Applications**

**Advantages:**
* Simple implementation
* Efficient for continuous problems
* Versatile in neural networks, robotics, and control systems

**Limitations:**
* May converge prematurely
* Sensitive to parameter settings
* Not ideal for discrete problems without modifications

## Code & Visual Explanation
GitHub: [PSO Implementation](https://github.com/sotostzam/particle-swarm-optimization)
Article: [PSO Visually Explained (Medium)](https://medium.com/data-science/particle-swarm-optimization-visually-explained-46289eeb2e14)

# **3. LM-IMPA (Levenberg-Marquardt + Improved MPA)**
Official Paper: [A novel kinematic calibration method for robot](https://www.sciencedirect.com/science/article/pii/S0263224124020104)

## **Context**
The paper addresses robot kinematic calibration. Traditional methods using Denavit-Hartenberg parameters do not capture:
* Hand-eye transformation
* Base-world transformation
This work proposes a hybrid optimization model for better calibration accuracy.

## **Calibration Problem**
**Objective:** Minimize sum of position and orientation errors.
**Variables:**
* Joint lengths
* Twists, offsets
* Hand-eye matrix
* Base-world matrix

## **Algorithm Design**
* **IMPA (Improved MPA):** Uses chaotic maps for diverse initialization + opposition-based learning for enhanced coverage.
* **LM (Levenberg-Marquardt):** Performs local refinement via gradient-based optimization.
* **IMPA handles global search:** LM tunes the solution locally for better convergence.

## **Results**
* Outperforms PSO, Genetic Algorithms, and classic MPA.
* Demonstrates faster convergence and higher calibration accuracy.
* More robust to noise and uncertainty in real-world applications.

## **Code**
* LM: [Levenberg-Marquardt in TensorFlow (Notebook)](https://github.com/empathy87/nn-samples/blob/master/tf/LevenbergMarquardt/%5BTutorial%5D%20Levenberg-Marquardt.ipynb)
* IMPA example: [TheisLab IMPA GitHub](https://github.com/theislab/IMPA/tree/main)
* Real-world usage: [Nature Article Using IMPA](https://www.nature.com/articles/s41467-024-55707-8)