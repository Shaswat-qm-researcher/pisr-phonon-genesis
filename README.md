
<h1 align="center" style="font-size: 1.9em; font-weight: 1000; line-height: 1.5;">
  Physics-Informed Symbolic Regression for<br>
  Phonon-Related Property Prediction and<br> 
  Materials Discovery
</h1>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Anaconda-Compatible-44A833?logo=anaconda&logoColor=white"/>
  <img src="https://img.shields.io/badge/Framework-XAI%20%7C%20Symbolic%20Regression-teal"/>
  <img src="https://img.shields.io/badge/Properties-Θ_D%20%7C%20C_p%20%7C%20κ-orange"/>
  <img src="https://img.shields.io/badge/License-MIT-lightgrey"/>
</p>

<p align="center">
  <em>Bridging the gap between data-driven modeling and physical insight.</em><br>
  PISR-phonon-genesis is an XAI framework that derives compact, interpretable analytical scaling relations for phonon-related material properties — enabling targeted materials screening with DFT-level validation.
</p>

<p align="center">
  <img src="logo.png" 
       alt="PI-SR based Material Discovery"
       style="
         width: 75%;
         border-radius: 26px;
         opacity: 0.89;
         box-shadow: 0 8px 24px rgba(0,0,0,0.15);
         transition: transform 0.3s ease, box-shadow 0.3s ease;
       "
       onmouseover="this.style.transform='scale(1.02)'; this.style.boxShadow='0 12px 32px rgba(0,0,0,0.2)';"
       onmouseout="this.style.transform='scale(1)'; this.style.boxShadow='0 18px 24px rgba(0,0,0,0.15)';"
  />
</p>

---

## What This Repository Does

Most machine learning models for materials property prediction are black boxes — they interpolate well but cannot explain *why* a material behaves the way it does. This repository takes a different approach.

It implements a fully **explainable AI (XAI)** pipeline that moves from high-dimensional DFT descriptor spaces to compact, physically interpretable symbolic equations of the form:

$$\Theta_D = f\ \left(G_{VRH},\ E,\ V_{\mathrm{atom}},\ \rho\right)$$

Every step — from feature selection to the final regression formula — is transparent, auditable, and grounded in condensed-matter physics. The framework is demonstrated on **Debye temperature** ($\Theta_D$) and extends naturally to **specific heat** ($C_p$) and **lattice thermal conductivity** ($\kappa$).


<p align="center">
  <img src="pipeline.png" 
       alt="PI-SR based Material Discovery"
       style="
         width: 99.5%;
         border-radius: 16px;
         opacity: 0.89;
         box-shadow: 0 8px 24px rgba(0,0,0,0.15);
         transition: transform 0.3s ease, box-shadow 0.3s ease;
       "
       onmouseover="this.style.transform='scale(1.02)'; this.style.boxShadow='0 12px 32px rgba(0,0,0,0.2)';"
       onmouseout="this.style.transform='scale(1)'; this.style.boxShadow='0 18px 24px rgba(0,0,0,0.15)';"
  />
</p>

---

## Three Pillars of the XAI Framework

### 1 — Dimensionality Reduction and Material Clustering with Physical Transparency
PLS (Partial Least Squares) and PCA (Principal Component Analysis) compress the high-dimensional chemical feature space into low-dimensional **latent representations** that retain physical meaning. PCA reveals how material families (oxides, carbides, metals, …) cluster in descriptor space; PLS identifies which combinations of descriptors carry the most variance in the target property.

### 2 — Symbolic Regression beyond Black-Box Models
[SISSO (Sure Independence Screening and Sparsifying Operator)](https://github.com/renwuli/SISSO) is used to search the space of mathematical expressions and return the **sparsest, most predictive analytical formula**. The result is not a neural network weight matrix — it is a human-readable equation that a physicist can interpret, test, and extend.

### 3 — Critical Regime Analysis (CRA)
Real materials do not behave uniformly across property space. CRA partitions the dataset into LOW / MID / HIGH regimes and computes **dominance scores** (standardised regression coefficients × incremental R²) to identify *which descriptor controls the property in which regime*. This directly answers the question: *"What should I tune to increase* $\Theta_D$ *in a high-stiffness carbide?"* -- Which is solved by our tunability analysis.

---

## Repository Structure

```
📁 Physics-Informed-Symbolic-Regression.../
│
├── 📁 data/                              # Shared raw datasets (Materials Project + AFLOW)
│
├── 📁 correlation-matrix-generator/      # Feature screening and Pearson correlation maps
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 pls_feature_selection/             # PLS latent-variable feature selection
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 sisso_symbolic_regression/         # SISSO descriptor construction and regression
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 pca-interpretable-clustering/      # PCA-based chemical class clustering
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 deep_learning/                     # DNN benchmark against SISSO descriptors
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 critical-regime-analysis/          # CRA dominance and tunability analysis
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 assets/
│   └── 🖼️  logo.png                       # Repository header image
│
├── 📁 new_predicted_materials/            # DFT input files, post-processing codes, and outputs
│   └── 📄 README.md                      ← configuration and usage
│
├── 📁 supporting_information/             # Supporting Excel files and figure for research paper
│   └── 📄 Experimental_Data_Figure_4.xlsx         ← Experimental data source and values
│   └── 📄 New_Material_Properties_Table_2.xlsx    ← Predicted compounds' properties
│   └── 📄 Thermal_Conductivity_SISSO_vs_Experiment_Table_S7.xlsx  ← κ: SISSO vs experiment
│   └── 🖼️ Interactive_PCA_Scatter_Figure_6c.html  ← Interactive PCA plot
│
├── 📄 LICENSE
└── 📄 README.md                          ← you are here
```

> **Each sub-folder has its own `README.md`** that documents input files, required library versions, step-by-step usage instructions, and a description of every output produced. Start there when working with any individual module.

---

## Pipeline at a Glance

```
Raw DFT Data  (Materials Project + AFLOW)
      |
      v
Correlation Matrix Generator
      |  Pearson screening — remove redundant / collinear features
      v
PLS Feature Selection
      |  Latent-variable regression — rank descriptors by target relevance
      v
SISSO Symbolic Regression
      |  Sparse expression search — output: analytical formula for Θ_D / Cp / κ
      v
Critical Regime Analysis
      |  Regime partitioning — dominance scoring — tunability mapping
      v
PCA Interpretable Clustering
      |  Chemical-class clustering in latent space — visualise family separation
      v
Interpretable Scaling Relations + Materials Design Rules
```
---

## Target Properties

| Property | Symbol | Unit | Source |
|---|---|---|---|
| Debye Temperature | $\Theta_D$ | K | Materials Project, AFLOW |
| Specific Heat (const. pressure) | $C_p$ | k_B/cell (fitted per atom, $C_p/N_A$) | AFLOW AGL |
| Lattice Thermal Conductivity | $\kappa$ | W/(m·K) | AFLOW AGL |

> **Specific heat.** $C_p$ per unit cell scales almost entirely with the number of atoms in the cell, so the manuscript equation is fitted to $C_p/N_A$. It supersedes the earlier per-cell equation; see [old and new equations](sisso_symbolic_regression/README.md#specific-heat-old-equation-superseded-and-new-equation).

The symbolic descriptors discovered for $\Theta_D$ are validated against DFT-computed values and assessed for transferability to $C_p$ and $\kappa$, demonstrating that the framework learns physically general latent structure rather than property-specific correlations.

---

## Key Descriptors

| Symbol | Quantity | Unit |
|---|---|---|
| $G_{VRH}$ | Shear Modulus (Voigt–Reuss–Hill) | GPa |
| $E$ | Young's Modulus (Voigt–Reuss–Hill) | GPa |
| $V_{\mathrm{atom}}$ | Volume per Atom | Å³/atom |
| $\rho$ | Mass Density | g/cm³ |
| $B_{VRH}$ | Bulk Modulus (Voigt–Reuss–Hill) | GPa |
| $\nu$ | Poisson's Ratio | — |
| $G/B$ | Pugh's Ratio | — |


---

## Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/Shaswat-qm-researcher/pisr-phonon-genesis.git
cd pisr-phonon-genesis
```

**2. Set up a Python environment**
```bash
conda create -n pisr_env python=3.12 anaconda
conda activate pisr_env
```

**3. Install dependencies for the module you want to run**

Each sub-folder contains its own `requirements.txt` and a `setup_env.py` one-command installer:
```bash
cd critical-regime-analysis      # or any other sub-folder
python setup_env.py
```

**4. Follow the sub-folder README**

Every module is self-contained with its own data inputs, prompts, and outputs. Read the `README.md` inside the relevant sub-folder before running any notebook.

---

## Data Sources

- **Materials Project** — A. Jain *et al.*, APL Materials **1**, 011002 (2013). [https://materialsproject.org](https://materialsproject.org)
- **AFLOW** — S. Curtarolo *et al.*, Computational Materials Science **58**, 218 (2012). [http://aflow.org](http://aflow.org)

---

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.

---

## Citation

If you use **pisr-phonon-genesis** in your research, please cite:

```bibtex
@article{pathak2026debye,
  title         = {Explainable Learning of Debye Temperature for Physics-Guided Materials Discovery},
  author        = {Pathak, Shaswat and Dwivedi, Vardhman and Linda, Albert and Bhowmick, Somnath},
  journal       = {arXiv preprint arXiv:2612.20764},
  year          = {2026},
  eprint        = {2612.20764},
  archivePrefix = {arXiv},
  primaryClass  = {cond-mat.mtrl-sci},
  url           = {https://arxiv.org/abs/2612.20764}
}
```
If you use data from the **Materials Project** or **AFLOW**, please also cite the corresponding references.

---
**Last Updated**: 28-12-2026
