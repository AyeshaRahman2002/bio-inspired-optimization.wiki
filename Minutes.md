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

