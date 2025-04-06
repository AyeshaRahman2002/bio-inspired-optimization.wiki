# **Benchmark Plan**

This page outlines the benchmark strategy for evaluating and comparing the performance of the following algorithms:
* Marine Predators Algorithm (MPA)  
* Particle Swarm Optimization (PSO)  
* Levenberg–Marquardt + Improved MPA (LM-IMPA)

## **Objective**
To fairly and consistently assess each algorithm’s:
* Convergence speed  
* Optimization accuracy  
* Stability across runs  
* Computational cost

## **Benchmark Functions**

We will test all algorithms on two well-known optimization functions:

Function | Type | Description  
-- | -- | --  
**Sphere** | Unimodal | Smooth, convex function with a single global minimum  
**Rastrigin** | Multimodal | Many local minima — useful for testing ability to escape traps  

## **Function Definitions**

### **Sphere Function**
```
f(x) = ∑(xᵢ²), for i = 1 to n
```
* Global minimum at **x = 0**, **f(x) = 0**

### **Rastrigin Function**
```
f(x) = 10n + ∑(xᵢ² − 10cos(2πxᵢ)), for i = 1 to n
```
* Global minimum at **x = 0**, **f(x) = 0**  
* Many local minima make it a strong test for exploration/exploitation

## **Experimental Setup**

Parameter | Value  
-- | --  
**Dimensionality** | 30  
**Population Size** | 50 (same across all algorithms)  
**Iterations** | 500  
**Runs Per Algorithm** | 10 (for averaging results)  
**Search Bounds** | Lower Bound = -5.12, Upper Bound = 5.12  
**Random Seed** | 42  
**Initialization Method** | Uniform random (unless overridden in LM-IMPA)  
**Language** | Python  

> *Note: LM-IMPA may use chaotic or opposition-based initialization.*

## **Metrics to Record**
* Best fitness per iteration  
* Final best solution  
* Runtime per run  
* Standard deviation over 10 runs  
* (Optional) Number of function evaluations

## **Visualizations**
Each benchmark will include:
* **X-axis**: Iterations  
* **Y-axis**: Fitness value  
* One line per algorithm showing convergence

## **Output Directory Structure**
```
/results/
├── fitness_logs/
│   ├── mpa_sphere_run1.csv
│   ├── pso_rastrigin_run3.csv
│   └── ...
├── plots/
│   ├── convergence_sphere.png
│   ├── convergence_rastrigin.png
│   └── ...
```