# Machine Learning Surrogate for Uncertainty Propagation in the CR3BP

This project was developed during my internship and focuses on uncertainty propagation in the Earth–Moon Circular Restricted Three-Body Problem (CR3BP).

The project combines physics-based simulation with machine learning to approximate Monte Carlo uncertainty propagation for periodic orbits in the cislunar environment.

## Project Overview

Traditional uncertainty propagation using Monte Carlo simulations requires a large number of numerical integrations and can be computationally expensive.

This project explores the use of a neural network surrogate model to approximate the propagated covariance of spacecraft states.

## Pipeline

1. Generate initial conditions for periodic orbits and synthetic trajectories.
2. Assign regime-based uncertainty to the initial states.
3. Propagate uncertainty using Monte Carlo simulations.
4. Construct supervised datasets from simulation results.
5. Train a neural network model to predict propagated covariance.

## Technologies Used

- Python
- PyTorch
- NumPy
- SciPy
- Scikit-learn
- Monte Carlo simulation
- Numerical integration (CR3BP dynamics)

## Key Features

- Monte Carlo uncertainty propagation
- Dataset generation pipeline
- Machine learning surrogate for fast covariance prediction
- Physics-based simulation in the Earth–Moon system

## Note

The source code and datasets are not included in this repository because they belong to the internship project.  
This repository serves as a documentation and overview of the implemented system.

## Author

Muhammad Zaki
Faisal Rehman
Junaid Ahmed
Danial Janke
MSc Computer Science Students — Julius-Maximilians-Universität Würzburg