# spectral-graph-community-detection

A mathematical and computational study of spectral graph theory and its applications to community detection.

## Repository Structure

- `data/` – Datasets used for experiments.
- `files/` – Supporting project files.
- `notebooks/` – Jupyter notebooks containing mathematical experiments and implementations.
- `src/` – Reusable Python source code.
- `results/` – Experimental outputs and visualizations.

## Experiments

### 01 - Graph Laplacian and Spectral Partitioning

- Graph construction
- Adjacency, degree and Laplacian matrices
- Eigenvalues and eigenvectors
- Algebraic connectivity
- Fiedler vector
- Spectral partitioning
- Stochastic Block Model
- Ratio Cut and Sweep Cut

### 02 - Stochastic Block Model and Community Detection

**Objective:** Study how community structure changes with varying intra-community and inter-community connection probabilities, and investigate the spectral properties of the resulting graphs.

**Experiments:**

Three SBM configurations with 100 nodes and two equally sized communities:

| Configuration | p_in | p_out |
|---|---:|---:|
| Clear communities | 0.30 | 0.02 |
| Moderate communities | 0.30 | 0.10 |
| Weak communities | 0.30 | 0.25 |

**Topics Covered:**

- Stochastic Block Model (SBM) and probability mechanism
- Intra-community and inter-community edges
- Expected adjacency matrix
- Graph generation and visualization
- Unnormalised graph Laplacian
- Symmetric normalised Laplacian
- Random-walk Laplacian
- Eigenvalue spectra and algebraic connectivity
- Fiedler vectors and spectral embeddings
- Spectral clustering using K-means
- Louvain community detection
- Leiden community detection
- Community detection evaluation metrics:
  - Normalized Mutual Information (NMI)
  - Adjusted Rand Index (ARI)
  - Modularity
- Comparison of five community detection methods
- Eigenvalue spectrum and community visualization
- Real-world network analysis:
  - Zachary's Karate Club
  - Les Misérables character co-appearance network

**Tools and Libraries:**

Python, NumPy, Pandas, NetworkX, Matplotlib, Scikit-learn, igraph and leidenalg.

**Research Focus:**

Investigate how increasing inter-community connection probability affects spectral properties, community recovery and the performance of different community detection algorithms.

Compare spectral clustering methods with Louvain and Leiden using NMI, ARI and modularity.
