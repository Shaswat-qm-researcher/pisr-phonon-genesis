# SISSO Symbolic Regression and Post-processing

A comprehensive workflow repository for material property prediction using SISSO (Sure Independence Screening and Sparsifying Operator) with post-processing and material classification tools.

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![SISSO](https://img.shields.io/badge/SISSO-v3.5-green.svg)](https://github.com/rouyang2017/SISSO)

> **Note:** This is a sub-repository of the main project:  
> **[pisr-phonon-genesis](https://github.com/Shaswat-qm-researcher/pisr-phonon-genesis/)**

---

## Overview

This repository contains:
- **SISSO input files** (`train.dat`, `SISSO.in`) for each property run
- **SISSO output files** with best equations, SIS subspaces, and top-ranked models
- **Post-processing notebook** for evaluating SISSO equations, generating parity plots, and exporting results with conformal prediction intervals
- **Material classifier** for per-class and per-crystal-system performance breakdown

---

## Properties Analyzed

| Property | Symbol | Column | Dataset | Samples | Folder | In manuscript |
|---|---|---|---|---|---|---|
| Debye Temperature (phonopy + elastic) | $\Theta_D$ | `DT` | MP | 6,275 | `Debye_temperature_phonopy` | Comparison run |
| Debye Temperature (elastic only) | $\Theta_D$ | `DT` | MP | 6,275 | `Debye_temperature` | ✅ Yes (Eq. 5) |
| Specific Heat per atom (const. pressure, 300 K) | $C_p/N_A$ | `Cp_NA_300` | AFLOW | 5,077 | `Specific_heat_Cp_NA` | ✅ Yes |
| Specific Heat per cell (const. pressure, 300 K) | $C_p$ | `Cp_300` | AFLOW | 5,077 | `Specific_heat_at_constant_pressure` | ❌ Superseded |
| Lattice Thermal Conductivity (300 K) | $\kappa$ | `TC_300` | AFLOW | 5,077 | `Thermal_conductivity` | ✅ Yes |

> **Two Θ_D runs for MP:**  
> `Debye_temperature` is the **manuscript run** (Eq. 5). It is fitted to elastic-derived Debye temperatures and uses chemical formulae as sample identifiers. `Debye_temperature_phonopy` is a comparison run with mixed labels: 4,882 compounds from elastic (`sound_velocity_elastic`) and 1,394 from harmonic phonon calculations (`PDOS_phonopy`), with `material_id` (mp-xxxx) as the sample identifier. Both runs select the same descriptor. Post-processing and classifier results for MP evaluate Eq. 5 on the mixed dataset.
>
> **Fitted constants:** Eq. 5 in the manuscript has c₁ = 150.054 and c₀ = −0.691; the run provided here (6,275 samples) gives 150.081 and −0.762. The descriptor is the same, and the two equations differ by less than 0.25 K for every compound in the MP dataset.

---

## Specific Heat: Old Equation (Superseded) and New Equation

The first version of this repository fitted C_p **per unit cell**. That equation is **superseded**; its files are kept for reference. The manuscript uses an equation fitted to C_p **per atom** (C_p/N_A).

| | Equation (k_B units) | Status |
|---|---|---|
| Old | C_p = 3.761·N_A·ν·exp(G/B)·V_atom^(1/6) + 0.143 | ❌ Superseded |
| New | C_p/N_A = 3.311 − 0.0574·(1/V_atom)^(1/3)·(1/ρ)^(1/2)·(G+E)/G^(1/3) | ✅ Manuscript, Eq. 12 |

**Why C_p is fitted per atom**

- **Cell size dominates C_p per cell.** C_p per cell scales with the number of atoms: N_A alone gives R² = 0.97. The R² of 0.99 of the old fit falls to 0.62 when the same predictions are compared per atom.
- **Dependence on the unit cell.** In the old equation, the constant 0.143 is not multiplied by N_A, so the C_p per atom changes if the same crystal is described by a different unit cell.
- **Physics.** N_A only counts the 3N_A vibrational modes. It carries no information on how many of them are thermally excited at 300 K.
- **Independent data.** Against phonon-based DFT for 21 stable compounds, the maximum error is 69% for the old equation and 15% for the new one.

**Interpretation of the new equation**

- The first term is close to the Dulong–Petit limit (3 k_B per atom), and the second subtracts the modes not yet excited at 300 K, using the same stiffness, volume and density terms that control Θ_D.
- C_p per cell is N_A × (C_p/N_A), so the value per atom does not depend on the chosen cell.

| Test | Old equation | New equation |
|---|---|---|
| Per cell, AFLOW (5,077): R² / MAE | 0.990 / 1.10 k_B | **0.998 / 0.45 k_B** |
| Per atom, AFLOW (5,077): R² / MAE | 0.62 / 0.11 k_B | **0.86 / 0.05 k_B** |
| vs. phonon DFT (21 compounds): mean / max error | 18.8% / 69% | **5.1% / 15%** |

Compound-by-compound values of both equations: [`Cp_old_vs_new_comparison.xlsx`](SISSO_post_processing/results/Specific_heat_Cp_NA/Cp_old_vs_new_comparison.xlsx).

---

## Repository Structure

```
sisso_symbolic_regression/
│
├── SISSO_model_config/
│   ├── config and data - SISSO INPUT/
│   │   ├── Debye_temperature_phonopy/         # Comparison run — MP, mixed DT source
│   │   │   ├── SISSO.in    # 6,275 samples, 4 features: SM, YM, D, VPA
│   │   │   └── train.dat   # material_id | DT | SM | YM | D | VPA
│   │   ├── Debye_temperature/                 ★ MANUSCRIPT — Eq. 5, elastic DT
│   │   │   ├── SISSO.in    # 6,275 samples, 4 features: SM, YM, VPA, D
│   │   │   └── train.dat   # formula | DT | SM | YM | VPA | D
│   │   ├── Specific_heat_Cp_NA/               ★ MANUSCRIPT — C_p/N_A
│   │   │   ├── SISSO.in    # 5,077 samples, 5 features: SM, YM, EPA, D, VPA
│   │   │   └── train.dat   # formula | Cp_NA_300 | SM | YM | EPA | D | VPA
│   │   ├── Specific_heat_at_constant_pressure/   # Superseded — C_p per cell
│   │   │   ├── SISSO.in    # 5,077 samples, 5 features: NA, PR, PUGR, SM, VPA
│   │   │   └── train.dat   # formula | Cp_300 | NA | PR | PUGR | SM | VPA
│   │   └── Thermal_conductivity/
│   │       ├── SISSO.in    # 5,077 samples, 5 features: SM, YM, NA, NE, D
│   │       └── train.dat   # formula | TC_300 | SM | YM | NA | NE | D
│   │
│   └── model and equation - SISSO OUTPUT/
│       ├── Debye_temperature_phonopy/         # Comparison run
│       │   ├── SISSO.out                      # Best eq., RMSE = 22.44 K, MaxAE = 100.77 K
│       │   ├── SIS_subspaces/
│       │   │   ├── Uspace.expressions         # Top 200 SIS features (to be added)
│       │   │   └── Uspace.dat                 # Numerical feature matrix (to be added)
│       │   └── Models/
│       │       ├── top0100_D001               # Actual vs. predicted (to be added)
│       │       ├── top0100_D001_coeff         # Coefficients for top 100 models (to be added)
│       │       └── data_top1/
│       │           └── desc_D001.dat          # Descriptor values, best model (to be added)
│       ├── Debye_temperature/                 ★ MANUSCRIPT — Eq. 5
│       │   ├── SISSO.out                      # Best eq., RMSE = 1.72 K, MaxAE = 23.19 K
│       │   ├── SIS_subspaces/
│       │   └── Models/
│       ├── Specific_heat_Cp_NA/               ★ MANUSCRIPT — C_p/N_A
│       │   ├── SISSO.out                      # Best eq., RMSE = 0.104, MaxAE = 2.046 k_B/atom
│       │   ├── SIS_subspaces/
│       │   └── Models/
│       ├── Specific_heat_at_constant_pressure/   # Superseded — C_p per cell
│       │   ├── SISSO.out
│       │   ├── SIS_subspaces/
│       │   └── Models/
│       └── Thermal_conductivity/
│           ├── SISSO.out
│           ├── SIS_subspaces/
│           └── Models/
│
├── SISSO_post_processing/
│   ├── codes/
│   │   ├── SISSO_postprocessing.ipynb
│   │   ├── SISSO_postprocessing_input_data.xlsx  # One sheet per property run
│   │   ├── symbol_conversion.txt
│   │   ├── requirements.txt
│   │   └── README.md
│   └── results/
│       ├── Debye_temp_MP/                    # Eq. 5 on the mixed MP dataset
│       │   ├── Debye_temp_MP_prediction.pdf
│       │   └── Debye_temp_MP_results.xlsx
│       ├── Debye_temp_AFLOW/
│       │   ├── Debye_temp_AFLOW_predictions.pdf
│       │   └── Debye_temp_AFLOW_results.xlsx
│       ├── Specific_heat_Cp_NA/              ★ MANUSCRIPT
│       │   ├── Cp_NA_300K_AFLOW_prediction_plot.pdf
│       │   ├── Cp_NA_300K_AFLOW_results.xlsx
│       │   └── Cp_old_vs_new_comparison.xlsx
│       ├── Specific_heat/                    # Superseded — C_p per cell
│       │   ├── Cp_300K_AFLOW_prediction_plot.pdf
│       │   └── Cp_300K_AFLOW_results.xlsx
│       └── Lattice_therm_cond/
│           ├── Lattice_therm_cod_300K_AFLOW_predictions.pdf
│           └── Lattice_therm_cond_300K_AFLOW_results.xlsx
│
└── SISSO_material_class_performance/
    ├── codes/
    │   ├── material_classifier.py
    │   ├── example_notebook.ipynb
    │   ├── SISSO_material_classifier_input.xlsx
    │   ├── requirements.txt
    │   ├── environment.yml
    │   ├── run_hpc.sh
    │   └── README.md
    └── results/
        ├── Debye_temp_MP_classified_materials.xlsx     # Mixed DT source (phonopy + elastic)
        ├── Debye_temp_AFLOW_classified_materials.xlsx
        ├── Cp_NA_300K_AFLOW_classified_materials.xlsx  # New C_p equation (manuscript)
        ├── Cp_300K_AFLOW_classified_materials.xlsx     # Old C_p equation (superseded)
        └── Lattice_thermal_conductivity_300K_AFLOW_classified_materials.xlsx
```

---

## SISSO Results Summary

### Best Equations (from `SISSO.out`)

| Property | Folder | Descriptor | c₁ | c₀ | RMSE† | MaxAE† |
|---|---|---|---|---|---|---|
| Θ_D (MP, phonopy+elastic) | `Debye_temperature_phonopy` | `((SM+YM)/cbrt(VPA))/sqrt(YM×D)` | 149.743 | −6.478 | 22.44 | 100.77 |
| Θ_D (MP, elastic only) ★ | `Debye_temperature` | `((SM+YM)/cbrt(VPA))/sqrt(YM×D)` | 150.081 | −0.762 | 1.72 | 23.19 |
| C_p/N_A (AFLOW) ★ | `Specific_heat_Cp_NA` | `((SM+YM)/sqrt(D))/cbrt(SM×VPA)` | −0.05737 | 3.3113 | 0.104 | 2.05 |
| C_p per cell (AFLOW) — superseded | `Specific_heat_at_constant_pressure` | `(NA×PR×exp(PUGR))×cbrt(sqrt(VPA))` | 3.761 | 0.143 | 2.37 | 36.67 |
| κ (AFLOW) | `Thermal_conductivity` | `cbrt(SM×NA)/((NA/SM)×sqrt(D))` | 0.279 | −0.344 | 2.36 | 41.31 |

> †RMSE and MaxAE as printed in `SISSO.out`, in the units of the fitted target: K for Θ_D, k_B/atom for C_p/N_A, k_B/cell for C_p per cell, W/m·K for κ.

### Post-Processing Results (original units, with conformal prediction)

| Property | Dataset | N | R² | RMSE | MAE | Max Error | Coverage |
|---|---|---|---|---|---|---|---|
| Θ_D ★ | MP (phonopy+elastic) | 6,276 | 0.9825 | 23.12 K | 10.04 K | 97.20 K (Al₂O₃) | 95.0% |
| Θ_D | AFLOW | 5,077 | 0.9938 | 14.00 K | 10.21 K | 49.86 K (Eu₂F₈Mg₂) | 95.1% |
| C_p, new equation ★ | AFLOW | 5,077 | 0.9982 | 1.02 k_B/cell | 0.45 k_B/cell | 24.55 k_B/cell (O₈Pa₄) | 95.1% |
| C_p, old equation (superseded) | AFLOW | 5,077 | 0.9902 | 2.37 k_B/cell | 1.10 k_B/cell | 36.70 k_B/cell (Li₄₀Pb₁₂) | 95.1% |
| κ | AFLOW | 5,077 | 0.9456 | 2.36 W/m·K | 1.27 W/m·K | 41.35 W/m·K (N₄) | 95.1% |

★ = manuscript result

### Material Class Distribution — MP Θ_D (6,276 compounds, phonopy + elastic DT)

| Class | Count | Share |
|---|---|---|
| Transition Metal | 2,020 | 32.2% |
| Lanthanoid/Actinoid | 1,304 | 20.8% |
| Other | 771 | 12.3% |
| Oxide | 665 | 10.6% |
| Halide | 462 | 7.4% |
| Nitride | 294 | 4.7% |
| Boride | 234 | 3.7% |
| Carbide | 214 | 3.4% |

---

## Getting Started

### Prerequisites

- **SISSO v3.5**: Fortran compiler (gfortran ≥ 9 or ifort), LAPACK, OpenMP (optional)
- **Post-processing**: Python 3.12+, packages in `SISSO_post_processing/codes/requirements.txt`
- **Classifier**: Python 3.9+, packages in `SISSO_material_class_performance/codes/requirements.txt`

### Installation

```bash
# 1. Clone this repo
git clone https://github.com/Shaswat-qm-researcher/pisr-phonon-genesis.git

# 2. Build SISSO v3.5
git clone https://github.com/rouyang2017/SISSO.git
cd SISSO/src && make
cd ../..

# 3. Install post-processing dependencies
pip install -r SISSO_post_processing/codes/requirements.txt

# 4. Install classifier dependencies
pip install -r SISSO_material_class_performance/codes/requirements.txt
# or via conda:
conda env create -f SISSO_material_class_performance/codes/environment.yml
conda activate sisso_classifier
```

---

## Usage

### 1. Running SISSO

```bash
# Navigate to the target property input directory
# For the manuscript MP Θ_D run:
cd "SISSO_model_config/config and data - SISSO INPUT/Debye_temperature"

# Copy or symlink the SISSO executable
cp /path/to/SISSO/SISSO .

# Run — SISSO writes output to SISSO.out automatically
./SISSO
```

**Key `SISSO.in` parameters (shared across all runs):**

| Parameter | Value | Meaning |
|---|---|---|
| `ptype` | 1 | Regression |
| `desc_dim` | 1 | 1-D descriptor |
| `rung` | 3 | Feature-space tier (depth of expression tree) |
| `fcomplexity` | 7 | Max operators per feature |
| `nf_sis` | 200 | SIS-selected subspace size |
| `ops` | `(+)(-)(*)(/)(exp)(exp-)(^-1)(^2)(^3)(sqrt)(cbrt)(\|-\|)(^6)(sin)(cos)` | Operator set (the `Specific_heat_Cp_NA` run does not use `\|-\|`) |
| `method_so` | `L0` | Sparse regression method |
| `metric` | `RMSE` | Model selection metric |
| `nmodels` | 200 | Top models saved |

For the full parameter reference see the [SISSO guide](https://github.com/rouyang2017/SISSO).

### 2. Post-Processing

```bash
cd SISSO_post_processing/codes
jupyter notebook SISSO_postprocessing.ipynb
```

The notebook guides you through selecting the input data, entering the SISSO equation and coefficients from `SISSO.out`, validating on sample rows, and generating a parity plot (PDF) and results workbook (Excel).

### 3. Material Classifier

```bash
# Interactive
cd SISSO_material_class_performance/codes
python material_classifier.py

# Non-interactive / HPC batch
python material_classifier.py \
    --input  SISSO_material_classifier_input.xlsx \
    --output ../results \
    --column formula \
    --actual DT --predicted DT_SISSO \
    --prefix Debye_temp_MP

# HPC (SLURM)
sbatch run_hpc.sh
```

---

## Input File Formats

### `train.dat`

Space-separated, no header line, no missing values. First column: sample identifier. Second column: target property. Remaining columns: input descriptors.

| Property | Folder | Sample ID | Features (`nsf`) | Feature columns |
|---|---|---|---|---|
| Θ_D — MP (comparison) | `Debye_temperature_phonopy` | `material_id` (mp-xxxx) | 4 | `SM`, `YM`, `D`, `VPA` |
| Θ_D — MP ★ | `Debye_temperature` | formula | 4 | `SM`, `YM`, `VPA`, `D` |
| C_p/N_A — AFLOW ★ | `Specific_heat_Cp_NA` | formula | 5 | `SM`, `YM`, `EPA`, `D`, `VPA` |
| C_p per cell — AFLOW (superseded) | `Specific_heat_at_constant_pressure` | formula | 5 | `NA`, `PR`, `PUGR`, `SM`, `VPA` |
| κ — AFLOW | `Thermal_conductivity` | formula | 5 | `SM`, `YM`, `NA`, `NE`, `D` |

> **Note on column order:** SISSO assigns units by column position via `funit`. The two Θ_D runs have the same four features but in different orders (`SM YM D VPA` vs `SM YM VPA D`), resulting in different unit groupings. Always verify `funit` against the column order in `train.dat` before running.

### Post-processing input (`SISSO_postprocessing_input_data.xlsx`)

One sheet per property. Must contain a formula/ID column, the target property column, and the descriptor columns used in the SISSO equation. Available sheets:

| Sheet name | Target | Descriptor columns | DT source |
|---|---|---|---|
| `Debye_temperature_MP` | `DT` | `SM`, `YM`, `D`, `VPA` | Mixed (phonopy + elastic) |
| `Cp_NA (300 K)` ★ | `Cp_300` (per cell), `Cp_NA_300` (per atom) | `NA`, `SM`, `YM`, `D`, `VPA` | — |
| `Cp (300 K)` (superseded) | `Cp_300` | `NA`, `PR`, `PUGR`, `SM`, `VPA` | — |
| `thermal_conductivity (300 K)` | `TC_300` | `SM`, `YM`, `NA`, `NE`, `D` | — |

### Equation syntax (post-processing notebook)

```python
# Θ_D — MP and AFLOW (MANUSCRIPT, Eq. 5):
c0 + c1*((SM+YM)/VPA**(1/3)/((YM*D)**0.5))
# c0 = -0.691,  c1 = 150.054

# C_p — AFLOW, new equation (MANUSCRIPT, Eq. 12):
NA*(c0 + c1*(1/VPA)**(1/3)*(1/D)**(1/2)*(SM+YM)/SM**(1/3))
# c0 = 3.311318336,  c1 = -0.05737438281   (remove the leading NA* for C_p per atom)

# C_p — AFLOW, old equation (superseded):
c0 + c1*(NA*PR*exp(PUGR)*VPA**(1/6))
# c0 = 0.143,   c1 = 3.761

# κ — AFLOW:
c0 + c1*(SM**(4/3)*NA**(-2/3)*D**(-0.5))
# c0 = -0.344,  c1 = 0.279
```

Supported functions: `exp`, `sqrt`, `cbrt`, `log`, `log10`, `abs`, `sin`, `cos`, `tan`. Use `**` for exponentiation — `^` is **not** supported.

---

## Output Files

### SISSO outputs (`model and equation - SISSO OUTPUT/<property>/`)

| File | Contents |
|---|---|
| `SISSO.out` | Best descriptor expression, c₀, c₁, RMSE, MaxAE |
| `SIS_subspaces/Uspace.expressions` | Top 200 SIS-selected features with SIS scores |
| `SIS_subspaces/Uspace.dat` | Numerical values of those 200 features |
| `Models/top0100_D001` | Actual vs. predicted for top 100 1-D models |
| `Models/top0100_D001_coeff` | Coefficients for those 100 models |
| `Models/data_top1/desc_D001.dat` | Descriptor values for the best model |

> For `Debye_temperature_phonopy`, only `SISSO.out`, `SISSO.in`, and `train.dat` are currently committed. The `SIS_subspaces/` and `Models/` files will be added once available.

### Post-processing outputs (`SISSO_post_processing/results/<property>/`)

| File | Contents |
|---|---|
| `*_prediction.pdf` | Parity plot with R², RMSE, MAE, MaxError, and conformal bands |
| `*_results.xlsx` — Predictions sheet | All input columns + `SISSO_Prediction`, `Absolute_Error`, `Relative_Error_%`, `Conformal_Lower_Bound`, `Conformal_Upper_Bound`, `Inside_Conformal_Interval` |
| `*_results.xlsx` — Summary sheet | Property, equation, N, R², RMSE, MAE, MaxError (with formula), conformal q, coverage |

### Classifier outputs (`SISSO_material_class_performance/results/`)

Each `*_classified_materials.xlsx` contains four sheets:

| Sheet | Contents |
|---|---|
| `Classified_Data` | All original columns + `Class` column |
| `Summary_Class` | Count and percentage share per material class |
| `Perf_by_Class` | MAE, RMSE, MaxError, R² per class |
| `Perf_by_CrystalSystem` | Same metrics per crystal system |

---

## Troubleshooting

### SISSO

| Symptom | Fix |
|---|---|
| Linker error (LAPACK not found) | `export LDFLAGS="-llapack -lblas"` before `make` |
| Feature count mismatch | Verify `nsf` in `SISSO.in` equals the descriptor column count in `train.dat` (exclude sample ID and target) |
| Wrong `funit` grouping | `funit=(1:2)(3:3)(4:4)` means features 1–2 share units, feature 3 has its own, feature 4 has its own. Verify this matches your column order |
| `SISSO.out` is empty | Check the executable has run permission: `chmod +x SISSO` |
| `restart=1` hangs | Delete the `CONTINUE` file and set `restart=0` to start fresh |

### Post-processing notebook

| Symptom | Fix |
|---|---|
| Equation validation fails | Column names in the equation must match Excel column headers exactly (case-sensitive) |
| `KeyError` on column selection | Confirm the correct sheet is active; column names differ across property sheets |
| `Division by zero` or `NaN` | Check for zero or negative values in denominator / log / sqrt arguments |
| Plot labels show raw column names | Verify column names are listed in `symbol_conversion.txt` |

### Material classifier

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: openpyxl` | `pip install openpyxl` |
| `Cannot auto-detect formula column` | Add `--column <name>` flag or enter the column name at the interactive prompt |
| Unknown element warnings | Non-standard symbol in formula; token is skipped and compound may be classed `Unknown` |

---

## Citation

**This work:**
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

**SISSO method** (cite if using SISSO):
```bibtex
@article{ouyang2018sisso,
  title   = {SISSO: A compressed-sensing method for identifying the best
             low-dimensional descriptor in an immensity of offered candidates},
  author  = {Ouyang, Runhai and Curtarolo, Stefano and Ahmetcik, Emre and
             Scheffler, Matthias and Ghiringhelli, Luca M.},
  journal = {Physical Review Materials},
  volume  = {2},
  number  = {8},
  pages   = {083802},
  year    = {2018}
}
```

---

## Authors and Contact

**Shaswat Pathak**, **Vardhman Dwivedi**, **Albert Linda**, and **Somnath Bhowmick**

- **Email**: shaswatpathak.qm.researcher@gmail.com, bsomnath@iitk.ac.in
- **Institution**: Indian Institute of Technology Kanpur, Uttar Pradesh, 208016, India

---

## License

MIT License — see LICENSE file for details.

---

## Acknowledgments

- **[SISSO](https://github.com/rouyang2017/SISSO)**: Ouyang, R. et al. (2018). Physical Review Materials, 2(8), 083802.
- **[Materials Project](https://materialsproject.org)**: DFT-computed materials database.
- **[AFLOW Consortium](https://aflow.org)**: High-throughput materials data.

**Last Updated**: 28-12-2026
