# PLS Feature Selection - Data Directory

## Overview

This directory contains input data for **Partial Least Squares Regression (PLS)** analysis to identify the most influential physical descriptors for predicting **Debye temperature ($Θ_D$)** and related thermodynamic and transport properties.

---

## Files Description

### **1. Training Data Files**

#### **MP_cleaned_dataset.csv**
- **Source**: Materials Project Database
- **Materials Count**: 6,432 crystalline compounds
- **ID Column**: `material_id` (e.g., `mp-24390`)
- **Target Property**: `DT` (Debye Temperature in K)
- **Features**: 31 columns including:
  - **Identifiers**: `material_id`, `formula`, `species`, `spacegroup`, `crystal_system` (⚠️ MUST DROP)
  - **Labels**: `is_stable`, `IS_METAL`, `is_magnetic`, `ordering` (⚠️ MUST DROP)
  - **Structural**: `NE`, `NA`, `V`, `VPA`, `D`
  - **Electronic**: `BGAP`, `EPA`, `FEPA`, `EFMR`
  - **Magnetic**: `TM`, `MSITE`
  - **Mechanical**: `BM`, `SM`, `YM`, `PR`, `PUGR`, `IPUGR`
  - **Vibrational**: `DT`, `vs`, `vl`, `vm`
  - **Label Source**: `debye_temperature_source` (⚠️ MUST DROP)

#### **MP_phonon_derived_dataset.csv**
- **Source**: Materials Project entries whose Debye temperature comes from phonon calculations (labelled `zenodo` in `debye_temperature_source`)
- **Entries**: 1,396
- **Target Property**: `DT` (Debye Temperature in K)
- **Features**: same 16 PLS inputs as `MP_cleaned_dataset.csv`; also `DT_SISSO` and `DT_Anderson` (predicted values, ⚠️ MUST DROP)
- **Used for**: Fig. S2; see the [results README](../results/README.md#phonon-derived-θ_d-fig-s2)

#### **AFLOW_cleaned_dataset.csv**
- **Source**: AFLOW Consortium Database
- **Materials Count**: 5,077 crystalline compounds
- **ID Column**: `auid` (e.g., `aflow:001a4bbb607a30b0`)
- **Target Property**: `DT_AGL` (Debye Temperature via AGL method in K). **OTHER** - `DT_A_AGL`, `Cp_NA_300`, `Cp_300`, `TEX_300`, `TC_300`
- **Features**: 33 columns including:
  - **Identifiers**: `auid`, `formula`, `species`, `spacegroup`, `crystal_system` (⚠️ MUST DROP)
  - **Structural**: `NE`, `NA`, `VPA`, `D`
  - **Electronic**: `BGAP`, `EPA`, `ASPIN`, `ENPA`
  - **Mechanical**: `BM`, `SM`, `YM`, `ANI`, `PR`, `PUGR`, `IPUGR`
  - **Vibrational**: `DT_AGL`, `vs`, `vl`, `vm`, `DT_A_AGL`
  - **Thermodynamic** (300K): `gruneisen`, `Cv_300`, `Cp_300`, `VIB_EN_300`, `VIB_FE_300`
  - **Derived**: `Cp_NA_300` = `Cp_300`/`NA` (k_B/atom), last column; target of the manuscript C_p analysis. Do not use `Cp_300` as an input for it
  - **Transport**: `TC_300`, `TEX_300`,


### **2. Metadata File**

#### **feature_descriptions.json**
- Comprehensive documentation of all 30+ features
- Simple lookup table: `{feature_name: {unit, example, type}}`
- Physical significance and units
- Usage guidelines and warnings
- Used programmatically for validation and plotting
- See full file above for complete details

---


### **Why Drop These Columns?**
1. **material_id / auid**: String identifiers - no numerical meaning
2. **formula**: Chemical formula strings - not ML-compatible
3. **Keeping them causes**: TypeError in sklearn, meaningless correlations

---

## Database Differences

| Feature | Materials Project | AFLOW | Notes |
|---------|-------------------|-------|-------|
| **ID Column** | `material_id` | `auid` | Both must be dropped |
| **Formula** | `formula` | `formula` | Both must be dropped |
| **Debye Temp** | `DT` | `DT_AGL` | Primary Target variable |
| **Fermi Energy** | `EFMR` | ❌ | MP-only |
| **Magnetization** | `TM` | `ASPIN` | Different conventions |
| **Magnetic Sites** | `MSITE` | ❌ | MP-only |
| **Cell Volume** | `V` | ❌ | MP-only (can derive from VPA×NA) |
| **Anisotropy** | ❌ | `ANI` | AFLOW-only |
| **Grüneisen γ** | ❌ | `gruneisen` | AFLOW-only (critical for α, κ) |
| **Heat Capacity cont. Volume** | ❌ | `Cv_300` | AFLOW-only |
| **Heat Capacity cont. Pressure** | ❌ | `Cp_300` | Per cell (k_B/cell) - AFLOW-only; superseded as a target |
| **Heat Capacity per atom** | ❌ | `Cp_NA_300` | Secondary Target - `Cp_300`/`NA` (k_B/atom) |
| **Thermal Exp.** | ❌ | `TEX_300` | AFLOW-only |
| **Thermal Cond.** | ❌ | `TC_300` | Secondary Target - AFLOW-only |
| **Vibrational Free Energy** | ❌ | `VIB_FE_300` | AFLOW-only |
| **Vibrational Entropy** | ❌ | `VIB_EN_300` | AFLOW-only |
---
