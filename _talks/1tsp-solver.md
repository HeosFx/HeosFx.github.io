---
title: "Little Algorithm"
collection: talks
type: "University Project"
permalink: /talks/tsp-solver
venue: "Operational research"
location: "Exact TSP solver in C based on Little’s branch-and-bound algorithm, benchmarked against GLPK"
---

[Link to repository](https://github.com/HeosFx/Little-Algorithm-TSP-Solver)
* Implemented **branch and bound** (cost-matrix reduction, penalty-based branching, nearest-neighbour initial
bound) and an optimized variant with **subtour elimination**
* **Benchmarked** on 6 to 50 cities: the optimized variant is ≈50× faster at 15 cities (3.4 s vs 171 s)