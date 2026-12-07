# NeuroSpace
### EEG Signal Processing, Dimensionality Reduction & Hybrid Kernel Analysis

**A Python-based computational pipeline for transforming high-dimensional EEG recordings into compact feature representations using classical machine learning and experimental quantum kernel computation.**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-PCA-orange)
![Signal Processing](https://img.shields.io/badge/Signal%20Processing-EEG-purple)
![Quantum Computing](https://img.shields.io/badge/Quantum%20Computing-Qiskit-6929C4)
![Status](https://img.shields.io/badge/Status-Experimental-green)

---

## 01. Project Overview

NeuroSpace is an EEG data processing and feature representation pipeline built to address the computational complexity of high-dimensional brainwave recordings.

The system converts raw EEG recordings into structured numerical representations through signal preprocessing, window-based segmentation, feature standardisation and dimensionality reduction.

It integrates three computational approaches within a unified workflow:

- **Linear Feature Transformation:** Classical Principal Component Analysis (PCA) for dimensionality reduction, variance retention and signal reconstruction.
- **Nonlinear Kernel Transformation:** RBF Kernel PCA for exploring nonlinear feature representations.
- **Quantum Kernel Computation:** Quantum fidelity-based kernel evaluation using Qiskit, combined with Nyström approximation for computationally efficient kernel representation.

The pipeline generates quantitative evaluation metrics and visual outputs to examine feature compression, reconstruction behaviour, kernel structure and low-dimensional embeddings.

## 02. System Architecture

NeuroSpace follows a modular processing architecture:

```text
              EEG INPUT
                  |
                  v
         DATA INGESTION
          MNE / EDF
                  |
                  v
        SIGNAL PREPROCESSING
        --------------------
        Bandpass Filtering
        Window Segmentation
        Feature Standardisation
                  |
                  v
         FEATURE MATRIX
                  |
         +--------+--------+
         |        |        |
         v        v        v
      CLASSICAL  KERNEL  QUANTUM
        PCA       PCA    KERNEL
         |        |        |
         |        |        v
         |        |    QUANTUM
         |        |    FEATURE MAP
         |        |        |
         |        |    FIDELITY
         |        |    COMPUTATION
         |        |        |
         |        |    NYSTROM
         |        |    APPROXIMATION
         |        |        |
         +--------+--------+
                  |
                  v
        REPRESENTATION ANALYSIS
                  |
                  v
        PERFORMANCE EVALUATION
        ----------------------
        Explained Variance
        Reconstruction MSE
        Compression Ratio
        Kernel Spectrum
                  |
                  v
          OUTPUT VISUALISATION
```

## 03. Core Processing Modules

### Module 1 — EEG Data Ingestion & Preprocessing

**Input:** EDF-format EEG recordings.

The preprocessing module uses MNE to load and prepare multichannel EEG signals.

Processing operations:

- EDF file ingestion using `mne.io.read_raw_edf()`.
- EEG channel selection.
- Bandpass filtering between 1 Hz and 40 Hz.
- Signal amplitude conversion from volts to microvolts.
- Overlapping window segmentation.
- Feature standardisation using `StandardScaler`.

**Window configuration:**
- Window duration: 0.2 seconds.
- Overlap: 50%.
- Maximum retained windows: 10,000.

The resulting window matrix is transformed into a standardised numerical feature space for subsequent processing.

### Module 2 — Classical Dimensionality Reduction Engine

**Algorithm:** Principal Component Analysis (PCA)

The classical PCA engine performs linear feature transformation to reduce the dimensionality of the standardised EEG feature matrix.

Implemented operations:

- Principal component extraction.
- Explained variance computation.
- Cumulative variance analysis.
- Component-wise dimensionality evaluation.
- Inverse transformation for signal reconstruction.
- Reconstruction error computation.
- Compression ratio analysis.

**Observed implementation result:**

| Parameter | Value |
|---|---:|
| Original feature dimensions | 1,173 |
| Reduced feature dimensions | 50 |
| Retained variance | 80.06% |
| Dimensionality reduction | Approximately 95.74% |

The implementation also evaluates component configurations of 2, 5, 10, 20, 30 and 50 to examine the relationship between feature count, information retention and reconstruction error.

### Module 3 — Nonlinear Kernel Representation Engine

**Algorithm:** RBF Kernel Principal Component Analysis

The nonlinear representation module applies an RBF kernel to investigate feature relationships beyond the linear transformations captured by classical PCA.

Implemented functionality:

- RBF kernel-based feature transformation.
- Reduced-dimensional kernel representations.
- Four-component comparative visualisation.
- Classical PCA versus Kernel PCA comparison.
- Cumulative component contribution analysis.

The implementation examines the differences between linear principal component representations and nonlinear kernel-based representations.

### Module 4 — Quantum Kernel Computation Engine

**Framework:** Qiskit and Qiskit Machine Learning

The quantum module implements an experimental fidelity-based kernel computation workflow.

Core components:

- `ZZFeatureMap` for quantum feature encoding.
- `FidelityQuantumKernel` for quantum fidelity evaluation.
- Feature scaling into the range [-π, π].
- Landmark selection.
- Nyström kernel approximation.
- Kernel matrix symmetrisation.
- Eigenvalue decomposition.
- Quantum spectral analysis.
- Two-dimensional quantum embedding.

**Quantum configuration:**

| Parameter | Configuration |
|---|---|
| Feature map | ZZFeatureMap |
| Feature dimension | Up to 4 |
| Feature map repetitions | 2 |
| Entanglement | Linear |
| Quantum samples | Up to 50 |
| Landmark points | Up to 10 |
| Kernel approximation | Nyström |

The approximate kernel matrix is constructed using:

$$
K \approx CW^{\dagger}C^T
$$

Where:

- $C$ represents the kernel similarities between input samples and landmark points.
- $W$ represents the kernel matrix of landmark points.
- $W^{\dagger}$ represents the Moore-Penrose pseudoinverse.

Eigenvalue decomposition is subsequently applied to obtain a low-dimensional representation of the approximated quantum kernel matrix.

## 04. Performance Evaluation & Analytics

NeuroSpace incorporates multiple evaluation procedures to examine the behaviour of the implemented representations.

| Metric | Purpose |
|---|---|
| Explained Variance Ratio | Quantifies variance captured by PCA components |
| Cumulative Explained Variance | Evaluates cumulative variance retention |
| Reconstruction MSE | Measures reconstruction error |
| Compression Ratio | Evaluates feature dimensionality reduction |
| PCA Component Analysis | Examines component behaviour over time |
| Kernel Eigenvalue Contribution | Examines the kernel spectrum |
| Quantum Spectral Share | Measures the relative contribution of kernel eigenvalues |

The evaluation outputs are used to generate comparative plots, numerical tables and low-dimensional visualisations.

**Note:** Classical PCA explained variance and Kernel PCA eigenvalue contribution are different quantities and should not be interpreted as directly equivalent performance metrics.

## 05. Technology Stack

| Layer | Technologies |
|---|---|
| Programming Language | Python |
| EEG Data Processing | MNE |
| Numerical Computing | NumPy |
| Data Manipulation | Pandas |
| Signal Visualisation | Matplotlib |
| Feature Standardisation | Scikit-learn |
| Classical Dimensionality Reduction | PCA, Kernel PCA |
| Quantum Computing | Qiskit |
| Quantum Machine Learning | Qiskit Machine Learning |
| Kernel Approximation | Nyström Method |

## 06. Repository Structure

```text
NeuroSpace-EEG-Representation/
│
├── EEG_Brain_Analysis.ipynb
│
├── results/
│   ├── README.md
│   ├── pca_scree_plot.png
│   ├── cumulative_explained_variance.png
│   ├── reconstruction_mse.png
│   ├── compression_ratio.png
│   ├── eeg_reconstruction.png
│   ├── pca_kernel_pca_comparison.png
│   ├── pca_kernel_cumulative_comparison.png
│   ├── quantum_kernel_spectrum.png
│   ├── quantum_cumulative_spectral_share.png
│   └── quantum_nystrom_embedding.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

*The results directory is intended to contain the actual outputs exported from the notebook.*

## 07. Installation & Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook or Google Colab
- EEG recording in EDF format

### Clone the Repository

```bash
git clone https://github.com/geetsavi/NeuroSpace-EEG-Representation.git
```

### Navigate to the Project

```bash
cd NeuroSpace-EEG-Representation
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Execute the Pipeline

1. Open `EEG_Brain_Analysis.ipynb` in Google Colab or Jupyter Notebook.
2. Upload the required EDF-format EEG recording.
3. Execute the notebook cells sequentially.
4. Review the generated feature representations, evaluation metrics and visualisations.

**Dataset requirement:** The EEG recording is supplied separately and is not bundled with this repository. The notebook currently uses the `chb01_01.edf` recording as its input.

## 08. Current Scope & Engineering Constraints

- The current implementation is an experimental processing pipeline, not a production medical system.
- Evaluation is based on the EEG recording used in the notebook; broader generalisation requires additional recordings and independent validation.
- PCA reconstruction error is evaluated on the data used to fit the PCA model.
- Quantum kernel computation uses a reduced feature subset and a limited number of landmark points.
- Nyström approximation is used to reduce the computational requirements of the quantum kernel representation.
- Quantum kernel experimentation does not establish quantum advantage over classical methods.
- The pipeline does not currently perform disease classification, seizure prediction or clinical diagnosis.

## 09. Potential Engineering Extensions

- Multi-recording EEG ingestion and batch processing.
- Configurable preprocessing and windowing parameters.
- Additional feature extraction and representation techniques.
- Automated benchmarking of dimensionality reduction configurations.
- Scalable kernel computation and approximation.
- Downstream machine learning integration.
- Reproducible experiment tracking and performance reporting.

## 10. Project Information

**Project:** NeuroSpace<br>
**Domain:** Artificial Intelligence | Machine Learning | Signal Processing | Quantum Computing<br>
**Implementation:** Python<br>
**Environment:** Google Colab / Jupyter Notebook


**Author:** Geethika Saveri
---

*NeuroSpace — Engineering compact representations from complex EEG signals.*

