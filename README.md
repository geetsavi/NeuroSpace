# EEG Signal Dimensionality Reduction and Comparative Kernel Analysis

## Project Overview

This project explores dimensionality reduction techniques applied to Electroencephalography (EEG) signals using classical machine learning and experimental quantum kernel methods.

The objective is to investigate how high-dimensional EEG data can be represented in lower-dimensional spaces while retaining important information from the original signals.

The project implements and explores three approaches:

- Classical Principal Component Analysis (PCA)
- Kernel Principal Component Analysis (Kernel PCA)
- Quantum Fidelity Kernel-based analysis

## Objectives

- Preprocess raw EEG signals for analysis.
- Apply dimensionality reduction using classical PCA.
- Investigate nonlinear dimensionality reduction using RBF Kernel PCA.
- Explore quantum feature mapping and fidelity-based kernel computation.
- Compare dimensionality reduction and reconstruction behaviour.
- Visualise low-dimensional representations of EEG signals.

## Methodology

### 1. EEG Signal Preprocessing

- Loading EEG recordings using MNE.
- Applying bandpass filtering (1–40 Hz).
- Dividing signals into overlapping windows.
- Standardising features using StandardScaler.

### 2. Classical Principal Component Analysis

PCA is used to transform the original high-dimensional feature space into a smaller set of principal components.

The implementation investigates:
- Explained variance ratio.
- Cumulative explained variance.
- Dimensionality reduction.
- Signal reconstruction.
- Mean Squared Error (MSE).

**Experimental observation:** The implementation reduces 1,173 features to 50 principal components, retaining approximately 80.06% of the variance.

### 3. Kernel Principal Component Analysis

RBF Kernel PCA is explored to investigate nonlinear dimensionality reduction.

The implementation examines how kernel transformations can capture nonlinear relationships in the feature space.

### 4. Quantum Kernel Analysis

An experimental quantum fidelity kernel approach is implemented using Qiskit.

The implementation explores:
- Quantum feature mapping.
- ZZFeatureMap.
- FidelityQuantumKernel.
- Nyström approximation.
- Eigenvalue decomposition.
- Low-dimensional quantum kernel representations.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- MNE
- Qiskit

## Repository Structure

```text
EEG-Signal-Dimensionality-Reduction/
│
├── EEG_Brain_Analysis.ipynb
├── README.md
├── .gitignore
└── requirements.txt
```

## Key Learning Outcomes

- Understanding the mathematical foundations of PCA.
- Applying linear algebra concepts to real-world signal data.
- Exploring linear and nonlinear dimensionality reduction.
- Understanding kernel-based methods.
- Experimenting with quantum kernel computation.
- Evaluating dimensionality reduction through reconstruction error and variance retention.

## Limitations

- The implementation is exploratory and should not be interpreted as a clinical diagnostic system.
- Results from a single recording do not establish generalisation across EEG populations.
- Quantum kernel implementation does not establish a computational quantum advantage over classical approaches.
- Further experiments with additional EEG recordings and evaluation strategies would be needed for broader conclusions.

## Future Scope

- Experimenting with additional EEG datasets.
- Exploring different PCA component configurations.
- Comparing additional classical and quantum kernel approaches.
- Investigating the usefulness of reduced EEG representations for downstream machine learning tasks.

## Disclaimer

This project is an academic and experimental implementation of existing mathematical and computational techniques. It does not propose a new PCA algorithm or claim clinical applicability.

---

**Author:** Geethika Saveri

**Domain:** Machine Learning | Signal Processing | Dimensionality Reduction | Quantum Machine Learning
