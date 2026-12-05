# Stress-Driven Degradation of Lithium-Ion Battery Anode Materials

**An equilibrium-consistent elastic-plastic diffusion-induced-stress framework for graphite and silicon particles**

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-numerical%20computing-013243)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-scientific%20computing-8CAAE6)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-11557C)](https://matplotlib.org/)

## Publication

This research was published in connection with the **International Conference on Mechanical, Industrial and Energy Engineering (ICMIEE 2026)**, organized by **Khulna University of Engineering & Technology (KUET), Bangladesh**.

- **Paper title:** *Stress-Driven Degradation of Lithium-Ion Battery Anode Materials: An Equilibrium-Consistent Elastic-Plastic Diffusion-Induced-Stress Framework for Graphite and Silicon Particles*
- **Conference:** ICMIEE 2026, KUET
- **Paper ID:** ICMIEE26-0145
- **Authors:** Sajib Kumar Kar, Md. Jaminur Rahman Khalid, and R. C. Sarker
- **DOI / proceedings URL:** Not available at the time this repository was prepared.

The bibliographic details can be updated when the final proceedings record or DOI becomes available.

## Overview

This repository contains the Python implementation and computational results for a particle-scale investigation of diffusion-induced stress (DIS) and fracture screening in spherical graphite and silicon particles used as lithium-ion battery anodes.

During lithiation, non-uniform lithium concentration creates spatially varying chemical expansion. The resulting mismatch in deformation generates internal stresses. The study compares graphite, which is treated using linear elasticity, with silicon, for which the large lithiation-induced eigenstrain makes the raw small-strain elastic prediction internally inconsistent. To address this limitation within the framework of the study, an equilibrium-consistent elastic-perfectly-plastic Tresca core-shell correction is implemented for silicon.

The repository is intended to make the computational workflow, numerical verification, and plotted results accessible and reproducible.

## Modeling framework

The computational workflow consists of the following stages:

1. **Material properties:** Define particle geometry and material parameters for graphite and silicon.
2. **Lithium diffusion:** Solve Fick's second law in spherical coordinates using an implicit finite-volume method and backward-Euler time integration under a constant surface-flux (galvanostatic) condition.
3. **Linear-elastic stress:** Evaluate radial and tangential stress using the closed-form spherical-particle solution of Christensen and Newman.
4. **Elastic-plastic correction:** For silicon, apply an equilibrium-consistent Tresca core-shell formulation with an elastic core and a yielded plastic shell.
5. **Fracture screening:** Apply a Griffith-type surface-flaw criterion to estimate the critical particle radius.
6. **Numerical assessment:** Perform verification, C-rate sweeps, grid/time-step convergence checks, and parameter sensitivity analysis.

### Computational workflow

```text
Material parameters
       |
       v
Spherical lithium diffusion
(implicit finite-volume method)
       |
       v
Christensen-Newman elastic stress
       |
       v
Check elastic-model applicability
       |
       +------ Graphite: linear-elastic result
       |
       +------ Silicon: Tresca core-shell correction
                         |
                         v
               Griffith fracture screening
                         |
                         v
          Critical radius and sensitivity analysis
```

## Key findings reported in the study

The following values correspond to the modeled conditions stated in the paper and repository. Unless otherwise noted, the comparison is at **1C and SOC = 0.5**.

| Quantity | Graphite | Silicon |
|---|---:|---:|
| Particle radius used | 8 µm | 3 µm |
| Lithium diffusivity | 3.9 × 10⁻¹⁴ m²/s | 1.0 × 10⁻¹⁶ m²/s |
| Eigenstrain, Ω·cmax | ≈ 0.084 (≈ 8%) | ≈ 3.0 (≈ 300%) |
| Raw linear-elastic peak tangential stress | 18.16 MPa | 113.11 GPa (breakdown diagnostic) |
| Corrected elastic-plastic center peak | Not applicable | 2.42 GPa |
| Estimated critical radius, Rcrit | 28.1 µm | 331 nm |

For graphite, the modeled peak tangential stress is 18.16 MPa, and the estimated critical radius is 28.1 µm. The study compares this radius with the typical 5–15 µm commercial graphite particle-radius range considered in the manuscript.

For silicon, the raw linear-elastic prediction of 113.11 GPa exceeds the material's elastic modulus used in the model. It is therefore treated as an indication that the small-strain linear-elastic assumption is no longer appropriate for the modeled silicon eigenstrain, not as a physically credible stress value. The Tresca core-shell correction gives a center tensile stress of 2.42 GPa and an estimated critical radius of 331 nm.

The silicon critical-radius estimate is compared in the study with the experimentally reported 150–300 nm range. The sensitivity analysis identifies the assumed flaw-depth fraction as an important influence on the predicted critical radius.

## C-rate results

Peak tangential stress at SOC = 0.5. Silicon values are from the corrected core-shell model.

| C-rate | Graphite peak stress | Silicon center peak stress | Silicon plastic-shell ratio, rp/R |
|---:|---:|---:|---:|
| 0.5C | 9.08 MPa | 4.083 GPa | 0.363 |
| 1C | 18.16 MPa | 2.420 GPa | 0.521 |
| 2C | 36.32 MPa | 1.533 GPa | 0.648 |
| 3C | 54.42 MPa | 1.209 GPa | 0.706 |
| 5C | 89.13 MPa | 0.914 GPa | 0.766 |

## Figures

The six figures below are generated by `generate_result.py` and are also included in `results/figures/`.

### 1. Lithium concentration profiles

![Lithium concentration profiles in graphite and silicon](results/figures/fig1_concentration_profiles.png)

### 2. Diffusion-induced stress profiles

![Radial and tangential stress profiles](results/figures/fig2_stress_profiles.png)

### 3. Effect of C-rate on peak stress

![C-rate sweep of peak stress](results/figures/fig3_crate_sweep.png)

### 4. Critical particle radius

![Griffith-based critical particle radius](results/figures/fig4_critical_radius.png)

### 5. Numerical convergence

![Grid and time-step convergence](results/figures/fig5_convergence.png)

### 6. Parameter sensitivity

![Sensitivity of silicon critical radius](results/figures/fig6_sensitivity.png)

## Repository structure

```text
anode-dis-fracture/
├── anode_dis/
│   ├── __init__.py
│   ├── materials.py
│   ├── diffusion.py
│   ├── christensen_newman.py
│   ├── tresca.py
│   └── fracture.py
├── docs/
│   └── references.md
├── results/
│   └── figures/
│       ├── fig1_concentration_profiles.png
│       ├── fig2_stress_profiles.png
│       ├── fig3_crate_sweep.png
│       ├── fig4_critical_radius.png
│       ├── fig5_convergence.png
│       └── fig6_sensitivity.png
├── generate_result.py
├── verification.py
├── requirements.txt
├── CITATION.bib
├── .gitignore
└── README.md
```

## Installation

The project uses Python and the packages listed in `requirements.txt`.

```bash
python -m venv .venv
```

Activate the environment, then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Reproducing the results

Run these commands from the repository root:

```bash
python verification.py
python generate_result.py
```

- `verification.py` runs the numerical verification and regression checks. The current repository README reports **25/25 checks passing**.
- `generate_result.py` regenerates the six figures in `results/figures/`.

The figures are committed to the repository so readers can inspect the reported visual results without running the scripts first.

## Scope and limitations

The model is a particle-scale screening framework and should be interpreted within its stated assumptions:

- Material properties such as diffusivity, elastic modulus, Poisson's ratio, partial molar volume, fracture toughness, and yield stress are treated as constants.
- Chemical swelling is treated as isotropic; graphite anisotropy is not represented.
- Lithium transport is modeled using Fickian diffusion with a constant surface flux. The formulation does not impose a concentration-saturation limit at the particle surface.
- The stress framework uses small-strain theory. The very large raw silicon elastic stress is reported as a diagnostic of model breakdown, not as a physical prediction.
- The silicon plasticity treatment is an elastic-perfectly-plastic Tresca core-shell correction, not a full finite-deformation constitutive model.
- The Griffith calculation uses a surface-flaw criterion with the assumed flaw depth stated in the manuscript. The distinction between the location of peak tensile stress during lithiation and the surface-flaw assumption is discussed in the study.
- The critical-radius estimates are model-based screening results and should not be interpreted as universal material limits.

## References

The bibliography and a description of the references used directly in the implementation are provided in [`docs/references.md`](docs/references.md).

## Authors

- Sajib Kumar Kar
- Md. Jaminur Rahman Khalid
- R. C. Sarker

## Citation

If you use this research or adapt the computational implementation, please cite the conference paper:

Kar, S. K., Rahman Khalid, M. J., & Sarker, R. C. (2026). *Stress-Driven Degradation of Lithium-Ion Battery Anode Materials: An Equilibrium-Consistent Elastic-Plastic Diffusion-Induced-Stress Framework for Graphite and Silicon Particles*. Proceedings of the International Conference on Mechanical, Industrial and Energy Engineering (ICMIEE 2026), Khulna University of Engineering & Technology (KUET), Bangladesh. Paper ID: ICMIEE26-0145.

- **DOI:** Not available yet.
- **Proceedings URL:** Not available yet.
- **BibTeX:** See [`CITATION.bib`](CITATION.bib).

The proceedings link, page range, and DOI can be added when the official publication record becomes available.

## License and reuse

The manuscript identifies the paper under a Creative Commons Attribution 4.0 International License (CC BY 4.0). That statement applies to the paper as specified in the proceedings and does not, by itself, establish the software license for every code contribution in this repository. The software licensing and copyright notice should be confirmed with all relevant contributors before a separate code license is added.
