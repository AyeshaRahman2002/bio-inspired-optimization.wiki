# **Team Meeting 1 – Benchmarking & Planning**

**Date:** April 7, 2025  

## **Benchmark Functions**

We plan to expand our benchmark suite to include:
- Sphere (already implemented)
- Rastrigin (already implemented)
- Rosenbrock (global minimum)
- Ackley (many local minima)
- Griewank (complex landscape)
- Potentially Goldstein-Price for asymmetrical testing (mentioned due to differnce from other functions)

**Reasoning:**
- These functions test both global convergence and ability to escape local minima (especially critical for MPA).
- Easy to add (just mathematical function definitions).
- Allows comparison of optimizer performance under varying difficulty.

## **Simple Comparison Algorithm**
- Add a simple **Gradient Descent** implementation or import one.
- Helps us test whether bio-inspired algorithms escape local minima better.
- May also explore Stochastic Gradient Descent (SGD) or Adam just for comparison.

## **Real-World Applications (Optional, Time-Permitting)**
Use the error as the fitness function:
- Neural network classification (e.g., iris, breast cancer)
- Linear regression (minimize error on prediction)
- Use datasets
- Fitness = error to minimize (e.g., MSE, accuracy error, etc.)

Framework-wise, integrate real-world functions into the existing `evaluate()` interface.

## **Algorithm Extensions & Combination Ideas**
- Combine LM + MPA (as in existing literature) for faster convergence
- Consider hybrid approaches like:
  - PSO + Local Search (e.g., gradient descent)
  - MPA + Adam
- Test the effect of hyperparameters on performance (e.g., c1, c2, inertia weight in PSO)

## **Evaluation Strategy**
- Use mean + standard deviation over 10 runs
- Measure runtime per run
- Save fitness logs
- Use convergence curves (already auto-generated)
- Compare bio-inspired vs non-bio-inspired methods

## **To-Do by Next Week**
| Task | Notes |
|------|-------|
| Add benchmark functions (Rosenbrock, Ackley, etc.) | Import from existing math lib if needed |
| Implement at least one more optimizer (e.g., LM or GD) | Use same main.pyformat |
| Tidy MPA and finalize config values | Clean up if needed - Ayesha |
| Tidy PSO and finalize config values | Clean up if needed - James |
| Integrate any new evaluate functions | Keep consistent pipeline |
| Decide on real-world dataset (optional) | Breast cancer, diabetes, etc. |


---

Here’s your updated **Meeting 2 summary**, now including the **issues your teammate mentioned** — but without implying they’ve already been resolved (we'll leave that for Meeting 3):

---

# **Team Meeting 2 – Real-World Integration, Debugging & Report Planning**  

**Date:** April 15, 2025  

## **Progress Summary**

### **Real-World Classification (Breast Cancer Dataset)**

- **Objective**: Use bio-inspired algorithms (MPA, PSO, LM_IMPA) to optimize the weights of a shallow neural network for classifying breast cancer data.
- **Dataset**: Breast cancer dataset from `sklearn.datasets`, chosen due to:
  - Binary output (malignant/benign).
  - Balanced class distribution.
  - Small size (fast training).
  - Common use in bio-inspired optimization literature.
- **Fitness Function**:
  - Defined as **classification error** (`1 - accuracy`) on the validation set.
  - This allows optimization algorithms to **treat prediction error as fitness** and aim to minimize it.
- **Algorithms Tested**:
  - **MPA**: Marine Predators Algorithm.
  - **PSO**: Particle Swarm Optimization.
  - **LM_IMPA**: A hybrid of Levenberg-Marquardt and MPA (from literature).
- **Current Integration**:
  - Initial implementation created in `breastCancer.py`.
  - Weight vector flattened and treated as a genome; fitness function uses validation error.
  - Real-world benchmarks added to the shared pipeline in `main.py`.

### **Issues & Observations**

- **Weight Vector Size Confusion**:
  - Uncertainty around the correct number of weights and biases needed for input → hidden → output mapping.
  - Some initialized weights seem clamped to the `[-5, 5]` range without meaningful optimization.

- **Optimization Output Unexpected**:
  - Observed cases where some weights remained unchanged or stayed near boundary values.
  - Possibly indicates premature convergence or ineffective update steps in specific algorithms.

- **Speed Concerns**:
  - Certain optimizers (especially LM-based ones) running **significantly slower** on the breast cancer problem.
  - Consideration needed on whether to replace with a faster optimizer (e.g., Adam) for testing.

- **Benchmark Class Compatibility**:
  - Existing benchmark functions are class-based but **do not require initialization**, unlike real datasets which require `__init__` setup (e.g., to load and scale data).
  - Real-world integration into the benchmark loop required adjustments, particularly to handle initialization separately from function references.

> Current Status: Real-world convergence plots available; `evaluate()` pipeline functional; `main.py` successfully runs all algorithms on this task.

## **Benchmarking Setup**

- All benchmark functions are implemented and tested:
  - **Sphere**
  - **Rastrigin**
  - **Ackley**
  - **Rosenbrock**
  - **Griewank**
  - **Schwefel**
- Benchmarks are used to test:
  - **Convergence speed** to global minimum.
  - **Robustness against local minima traps**.
  - **Generalizability** of optimizers across different mathematical landscapes.
- **Motivations**:
  - Sphere, Rosenbrock: single global minimum → test pure convergence.
  - Rastrigin, Ackley, Griewank, Schwefel: multiple local minima → test ability to **escape traps**.
- **Comparison Metrics**:
  - Mean final fitness.
  - Standard deviation across runs.
  - Runtime per run.
  - Convergence curves (shaded std regions shown on graphs).
- All benchmarks follow the shared `evaluate()`, `getBounds()`, and `getDimension()` interfaces for consistency.

## **Report Structure & Content Plan**

### **1. Introduction**
- Motivation: Why bio-inspired optimization?
- Applications in engineering, machine learning, and classification.
- Overview of project goals: Benchmark performance + real-world evaluation.

### **2. Methodology**
- Overview of implemented algorithms (MPA, PSO, LM_IMPA).
- Mathematical formulation of each.
- Pseudocode or flowcharts.
- Summary of benchmark functions and their properties.
- NN structure used in breast cancer classification.

### **3. Benchmarking Results**
- Justify choice of each benchmark.
- Compare performance of all algorithms.
- Use:
  - Fitness values over iterations (convergence plots).
  - Final fitness + std dev + runtime (table).
  - Qualitative discussion of how well each optimizer copes with the landscape.
- Highlight strengths (e.g., MPA escapes local minima) and weaknesses (e.g., PSO stagnates early).

### **4. Real-World Application: Breast Cancer Classification**
- Why breast cancer dataset? (availability, simplicity, interpretability).
- Architecture of NN (input size, hidden layers, activation).
- Comparison of:
  - MPA, PSO, LM_IMPA
  - vs. traditional gradient-based optimizer: Adam (via `torch.optim`)
- Convergence plot already generated (`BreastCancer_convergence.png`).
- Discuss:
  - Fitness curve trends.
  - Generalization of optimized weights.
  - Runtime and convergence stability.
  - Observed issues: bounds, overfitting, slow convergence.

### **5. Framework Design**
- Show how modular architecture allows any benchmark or dataset to be plugged in.
- Every benchmark requires only 3 functions (`evaluate()`, `get_bounds()`, `get_dim()`).
- Real-world datasets require minimal extra setup (e.g., `__init__` for data loading).
- Demonstrates **reusability and scalability** of our codebase.

### **6. Conclusions & Future Work**
- Summary of insights from both synthetic and real-world evaluation.
- Which algorithms performed best, and why.
- Real-world relevance and how performance differs from theory.
- Future directions:
  - More datasets (e.g., diabetes, wine).
  - More hybrid algorithms (e.g., PSO+Adam).
  - Use in multi-objective or constrained optimization.

## **Technical Implementation Notes**

- Real-world classification integrated into `main.py` using a flag or benchmark ID.
- `evaluate()` returns classification error given a weight vector.
- Optimized weights saved in `.npy` and logged for convergence analysis.
- Reproducibility: seed set, results averaged across 10+ runs.

## **Key Discussion Outcomes**
- **Benchmarking and real-world evaluation are complementary**.
  - Benchmarks test algorithm mechanics.
  - Real-world validates practical relevance.
- **Fitness in benchmarks ≠ fitness in classification**.
  - Use accuracy or error as appropriate.
  - Can't compare across problem types using same metric.
- **All 3 algorithms show promise**; convergence behavior is consistent with expectations.

## **Presentation Plans**
- Focus on:
  - Motivation for benchmarking and real-world application.
  - Challenges of real-world integration (weight size, bounds).
  - How each algorithm behaves differently on real data.
  - Framework design and extensibility.
- Include:
  - Convergence graphs (benchmarks + real-world).
  - Tables of metrics.
  - Short demo of running `main.py`.
- Practice runs: May 1–6

## **Timeline & Deliverables**

| Task | Responsibility | Deadline |
|------|----------------|----------|
| Integrate real-world classification (Breast Cancer) into framework | James | April 18 |
| Refine and test real-world integration (debug bounds, weight shapes) | Ayesha | April 24 |
| Investigate weight size bug and bounds issues | Both | April 24 |
| Begin draft write-up (Intro, Methodology, Benchmarks) | Ayesha | April 18–23 |
| Continue write-up (Real-world section, draft results) | James | April 24–28 |
| Finalize report: polish, format, appendices | Both | April 29 – May 4 |
| Prepare slides & practice presentation | Both | May 1–12 |
| **Submit Final Report** | – | **May 6** |
| **Presentation** | – | **May 12** |

---