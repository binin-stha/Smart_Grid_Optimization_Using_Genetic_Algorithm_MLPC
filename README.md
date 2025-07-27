# Smart_Grid_Optimization_Using_Genetic_Algorithm_MLPC
Overview
This project implements a Genetic Algorithm (GA) and a Greedy Algorithm to optimize energy allocation in a smart grid environment. The objective is to minimize total energy cost while:

Meeting demand for all nodes
Respecting source capacity limits
Considering line losses and efficiency

The project includes Serial and Parallel GA implementations and compares them with a Greedy baseline approach.

Features
✔ Flexible data loading from CSV files
✔ Customizable GA parameters (population size, generations, mutation rate)
✔ Serial and parallel GA implementations using PyGAD
✔ Multi-constraint handling:

Demand satisfaction

Source capacity

Energy wastage

Transmission loss
✔ Greedy algorithm for baseline comparison
✔ Visualization of:

Convergence curves
Execution time comparison
Cost improvements

SmartGrid_Optimization/
│
├── MLPC_GROUP_ASSIGNMENT.ipynb   # Main Jupyter Notebook
├── demand_matrix.csv             # Demand data for nodes
├── loss_matrix.csv               # Transmission loss matrix
├── distance_matrix.csv           # Distance matrix (optional)
├── source_info.csv               # Source cost and capacity
├── README.md                     # Project documentation
