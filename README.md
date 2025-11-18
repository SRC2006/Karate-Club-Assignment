## Overview

This project implements a spectral method to identify and analyze communities within the well-known Karate Club graph. Using the modularity matrix and its leading eigenvector, the graph is recursively partitioned into meaningful communities without relying on edge weights.

Throughout the process, various node centrality metrics are computed and tracked across iterations, providing insights into the evolving roles of nodes within their communities. Visualization tools are employed to illustrate the progression of community structures and key graph metrics.

## Features

- Recursive community detection based on modularity maximization  
- Spectral decomposition of the modularity matrix for graph partitioning  
- Computation of centrality metrics per node per iteration:
  - Degree Centrality  
  - Betweenness Centrality  
  - Closeness Centrality  
  - Clustering Coefficient  
- Visualizations including:
  - Original and partitioned graph layouts  
  - Centrality progression plots  
  - Modularity score evolution  
