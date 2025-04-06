Metric | MPA (Marine Predators Algorithm) | PSO (Particle Swarm Optimization) | LM-IMPA (Levenberg–Marquardt + Improved MPA)
-- | -- | -- | --
Inspiration Source | Marine predator foraging strategies (Lévy & Brownian movements) | Swarm behavior in bird flocking / fish schooling | Hybrid: Marine foraging (MPA) + gradient-based local search (LM algorithm)
Algorithm Type | Bio-inspired, population-based metaheuristic | Bio-inspired, swarm intelligence metaheuristic | Hybrid optimization combining global and local strategies
Strengths | Excellent global exploration; strong diversity in agents | Simple to implement; fast initial convergence | High accuracy; fast convergence; effective local refinement; escapes local optima
Weaknesses | Weak local exploitation; slower fine-tuning phase | Prone to local optima; requires good parameter tuning | More complex to implement; requires managing hybrid components
Convergence Speed | Moderate — explores widely but converges slowly | Fast initial convergence, but may stagnate early | Very fast — global exploration (IMPA) followed by precise tuning (LM)
Accuracy | Good — balances search well across many benchmark functions | Acceptable — performance depends heavily on tuning | Excellent — demonstrates superior precision in optimization tasks
Computational Cost | Medium — iterative population updates | Low — lightweight, fewer operations | High — added cost from hybridization and local gradient optimization
Search Strategy | Lévy flights and Brownian motion across 3 energy-based predator-prey phases | Updates guided by inertia, personal best (pBest), and global best (gBest) | Global search via IMPA; local convergence using LM
Exploration | Strong — adaptive motion helps escape local optima | Moderate — based on inertia and randomness | Very strong — chaotic and opposition-based initialization improves global coverage
Exploitation | Weak — relies on Brownian motion and elite influence | Moderate — convergence near known optima | Very strong — LM uses gradient for fine-tuned convergence
Robustness | Good — works well across various problem landscapes | Variable — depends on swarm size and parameter settings | High — combines wide search diversity with precise convergence
Popular Applications | Engineering design, structural optimization, routing problems | Neural network training, scheduling, feature selection | Robot calibration, complex system modeling, parameter identification