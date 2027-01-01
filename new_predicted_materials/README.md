# New Predicted Materials
---
This repository contains **ab initio validation data and related post-processing tools** for 23 inorganic compounds predicted to exhibit high Debye temperatures ($\Theta_D$), 21 of them dynamically stable. Two additional compounds from the arXiv version of the paper, Si₃N₄ and Cr₂N, are also included (see [Section 3](#3-predicted-compounds)). The candidate materials were identified using interpretable machine learning design rules derived from PLS, SISSO, CRA, and PCA analyses, and subsequently validated through first-principles density functional theory (DFT) calculations.

---
> **Note:** This is a sub-repository of the main project:  
> **[pisr-phonon-genesis](https://github.com/Shaswat-qm-researcher/pisr-phonon-genesis/)**

<p align="center">
  <img src="./WORKFLOW.png" alt="Workflow" width="700"/>
</p>

---
## Table of Contents

1. [Repository Structure](#1-repository-structure)
2. [Contents Overview](#2-contents-overview)
3. [Predicted Compounds](#3-predicted-compounds)
4. [Data Provenance](#4-data-provenance)
5. [Citation](#5-citation)

---

## 1. Repository Structure

```
NEW_PREDICTED_MATERIALS/
│
├── 📁 ab_initio_calculations_results/
├── 📁 python_postprocessing_codes/
└── 📄 predicted_structures_material_properties.xlsx
````

**→ Jump to:** 
[ab\_initio\_calculations\_results](./ab_initio_calculations_results/README.md) 
[python\_postprocessing\_codes](./python_postporcessing_codes/README.md)

---

## 2. Contents Overview

### [`ab_initio_calculations_results/`](./ab_initio_calculations_results/README.md)

 DFT input/output files for the 23 predicted compounds and the 2 additional compounds. One subfolder per structure (BeB₁₂N₂ has two), each containing the calculation modules below.

| Module | Contents |
|---|---|
| `oqmd_structures/` | Original POSCAR and INCAR from OQMD |
| `DFT_elastic_data/` | VASP inputs and output for elastic constant calculation |
| `phonopy_calculations/` or `DFPT_Phonopy_calculations/` | Force constants, k-path, DOS, thermal properties, and post-processing figures |
| `quasi_harmonic_data/` | Grüneisen parameter, thermal expansion and C_p vs T (dynamically stable compounds) |
| `electronic_band_structure/` | Electronic bands and DOS (10 compounds) |
| `thermal_conductivity_phono3py/` | Lattice thermal conductivity (TiBeC, Cr₂₃C₆, Be₁₇V₂, Mn₈CN₃) |

> **Note:** All compounds use the finite-displacement Phonopy method except `BeB12N2 (Triclinic)`, which uses DFPT due to its low P1 symmetry.


### [`python_postprocessing_codes/`](./python_postporcessing_codes/README.md)

Python scripts to generate phonon dispersion and specific heat ($C_v$) plots.

| Script | Output |
|---|---|
| [`install.py`](./python_postporcessing_codes/install.py) | Installs and verifies all dependencies |
| [`FORCE_CONT_PHONON_DISPERSION.py`](./python_postporcessing_codes/FORCE_CONT_PHONON_DISPERSION.py) | Computes phonon dispersion relations and atom-projected phonon density of states (PDOS) from the `FORCE_CONST` file, while enforcing symmetry constraints and acoustic sum rules. |
| [`cv_comparison_plot_phonopy_vs_SISSO.py`](./python_postporcessing_codes/cv_comparison_plot_phonopy_vs_SISSO.py) | $C_v$ vs $T$ comparison: Phonopy vs SISSO vs Fitted Debye integral |

### [`predicted_structures_material_properties.xlsx`](./predicted_structures_material_properties.xlsx)

DFT calculated property database. Rows 1–24 are the 23 predicted compounds (BeB₁₂N₂ appears twice, as trigonal and triclinic); rows 25–26 are the additional compounds Si₃N₄ and Cr₂N. The `Status` column marks dynamically unstable, known and additional entries.
Each row is one structure; columns include:

| Category | Properties |
|---|---|
| OQMD reference | Entry ID, Structure ID, space group, total energy, band gap, formation energy, energy above hull |
| DFT elastic constants | Full Cij tensor, Voigt/Reuss/Hill bulk modulus, Young's modulus, shear modulus, Poisson's ratio, Pugh ratio, Vickers hardness (Chen and Tian models), sound velocities |
| Phonopy thermodynamics | $C_v(T)$, $S(T)$, $E(T)$, $F(T)$ from $0–1000~\mathrm{K}$ |
| Debye temperatures | Anderson & SISSO-predicted (from elastic data) and Phonopy-fitted  |
---

## 3. Predicted Compounds

The screening gives 23 compounds on the OQMD convex hull (energy above hull = 0 eV/atom), all mechanically stable. **21 of the 23 are dynamically stable**; LiB₁₅ and Ti₆Be₂₃ are not. The table has 24 rows because BeB₁₂N₂ appears twice: the trigonal OQMD structure is dynamically unstable and relaxes to the stable triclinic structure. Values are $\Theta_D$ from SISSO and from Phonopy.

| # | Formula | Space Group | Crystal System | $\Theta_D^{\mathrm{SISSO}}~\mathrm{(K)}$ | $\Theta_D^{\mathrm{Phonopy}}~\mathrm{(K)}$ |
|---|---|---|---|---|---|
| 1 | [BeB₁₂N₂ (Trigonal)](./ab_initio_calculations_results/BeB12N2%20(Trigonal)/)* | R-3m | Trigonal | 1514.7 | 1513.0 |
| 2 | [BeB₁₂N₂ (Triclinic)](./ab_initio_calculations_results/BeB12N2%20(Triclinic)/) | P1 | Triclinic | 1437.7 | 1382.4 |
| 3 | [B₁₃CN](./ab_initio_calculations_results/B13CN/) | R3m | Trigonal | 1471.7 | 1373.0 |
| 4 | [BeB₂](./ab_initio_calculations_results/BeB2/) | Cmcm | Orthorhombic | 1407.6 | 1171.9 |
| 5 | [LiB₁₅](./ab_initio_calculations_results/LiB15/)* | Imma | Orthorhombic | 1324.6 | 1257.7 |
| 6 | [Be₁₇V₂](./ab_initio_calculations_results/Be17V2/) | R-3m | Trigonal | 1217.4 | 940.7 |
| 7 | [TiBeC](./ab_initio_calculations_results/TiBeC/) | P-6m2 | Hexagonal | 1096.7 | 970.9 |
| 8 | [CrN₂](./ab_initio_calculations_results/CrN2/) | P6₃/mmc | Hexagonal | 1062.7 | 1103.2 |
| 9 | [Be₃Cr₂B](./ab_initio_calculations_results/Be3Cr2B/) | Cmcm | Orthorhombic | 1038.9 | 879.0 |
| 10 | [Be₇Cr₄B](./ab_initio_calculations_results/Be7Cr4B/) | Amm2 | Orthorhombic | 1000.4 | 875.0 |
| 11 | [Mn₂BeB₂](./ab_initio_calculations_results/Mn2BeB2/) | P4/mbm | Tetragonal | 997.4 | 885.9 |
| 12 | [LiBeB](./ab_initio_calculations_results/LiBeB/) | P2₁/m | Monoclinic | 956.7 | 909.4 |
| 13 | [MnBe₂](./ab_initio_calculations_results/MnBe2/) | P6₃/mmc | Hexagonal | 939.4 | 850.3 |
| 14 | [Ti₆Be₂₃](./ab_initio_calculations_results/Ti6Be23/)* | Fm-3m | Cubic | 896.5 | 878.2 |
| 15 | [Ti₃C₂N](./ab_initio_calculations_results/Ti3C2N/) | P-3m1 | Trigonal | 894.6 | 811.9 |
| 16 | [Ti₆C₅](./ab_initio_calculations_results/Ti6C5/) | C2/m | Monoclinic | 860.0 | 801.7 |
| 17 | [Ti₆C₄N](./ab_initio_calculations_results/Ti6C4N/) | C2/m | Monoclinic | 855.0 | 806.6 |
| 18 | [Li₄BeN₂](./ab_initio_calculations_results/Li4BeN2/) | R-3m | Trigonal | 840.6 | 803.3 |
| 19 | [Li₄C₃](./ab_initio_calculations_results/Li4C3/) | C2/m | Monoclinic | 801.0 | 803.8 |
| 20 | [V₈CN₃](./ab_initio_calculations_results/V8CN3/) | P2 | Monoclinic | 748.7 | 697.1 |
| 21 | [BeV₃N](./ab_initio_calculations_results/BeV3N/) | Cmcm | Orthorhombic | 730.8 | 699.5 |
| 22 | [Mn₂Be](./ab_initio_calculations_results/Mn2Be/) | I4/mmm | Tetragonal | 699.8 | 632.9 |
| 23 | [Cr₂₃C₆](./ab_initio_calculations_results/Cr23C6/)† | Fm-3m | Cubic | 674.3 | 572.4 |
| 24 | [Mn₈CN₃](./ab_initio_calculations_results/Mn8CN3/) | P1 | Triclinic | 657.0 | 606.5 |

> \* Dynamically unstable (imaginary phonon modes).  
> † Experimentally known phase, included as a model system for low lattice thermal conductivity in a high-$\Theta_D$ compound, not as a new material.

### Additional compounds (arXiv version)

Si₃N₄ and Cr₂N were listed among the predicted compounds in the arXiv version of the paper. Both are well-known phases with established properties, so they are not counted among the 23 compounds and are not in Table 2 of the paper. Their DFT data are kept here for completeness.

| Formula | Space Group | Crystal System | $\Theta_D^{\mathrm{SISSO}}~\mathrm{(K)}$ | $\Theta_D^{\mathrm{Phonopy}}~\mathrm{(K)}$ |
|---|---|---|---|---|
| [Si₃N₄](./ab_initio_calculations_results/Si3N4/) | P6₃ | Hexagonal | 936.8 | 1111.8 |
| [Cr₂N](./ab_initio_calculations_results/Cr2N/) | P-31m | Trigonal | 712.2 | 634.8 |

Full elastic, thermodynamic, and structural data for all compounds are in [`predicted_structures_material_properties.xlsx`](./predicted_structures_material_properties.xlsx).

---

## 4. Data Provenance

| Source | Details |
|---|---|
| Crystal structures | [Open Quantum Materials Database (OQMD)](http://oqmd.org); Entry IDs listed in the xlsx |
| DFT code | VASP 5.x; PAW pseudopotentials (see [`psudo_potentials_details.csv`](./ab_initio_calculations_results/psudo_potentials_details.csv)) |
| Phonon code | [Phonopy](https://phonopy.github.io/phonopy/) 2.x; finite-displacement method (most compounds) or DFPT (BeB₁₂N₂ triclinic) |
| SISSO model | Parent repository — symbolic regression trained on DFT materials descriptors |

---

## 5. Citation

If you use this data, please cite:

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

