<h1 align="center">Magnetically Steered Cardiac Ablation</h1>

<p align="center"><strong>ECGR 3120 — Electromagnetic Fields and Waves</strong><br>University of North Carolina at Charlotte<br>Department of Electrical and Computer Engineering</p>

<p align="center">
  <img alt="Python 3.9+" src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white">
  <img alt="29 of 29 tests passed" src="https://img.shields.io/badge/Tests-29%2F29%20Passed-brightgreen">
  <img alt="Five milestones" src="https://img.shields.io/badge/Milestones-5%2F5-blue">
  <img alt="Recommended field 80 mT" src="https://img.shields.io/badge/Recommended%20Field-80%20mT-orange">
</p>

<p align="center"><a href="#project-milestones">Source code</a> · <a href="#getting-started">Run the project</a> · <a href="#simulation-results">Figures</a> · <a href="#design-recommendation">Recommendation</a></p>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Milestones](#project-milestones)
- [Getting Started](#getting-started)
- [Acceptance Tests](#acceptance-tests)
- [Running the Simulations](#running-the-simulations)
- [Project Structure](#project-structure)
- [Simulation Results](#simulation-results)
- [Design Comparison](#design-comparison)
- [Design Recommendation](#design-recommendation)
- [Validation and Limitations](#validation-and-limitations)
- [Project Deliverables](#project-deliverables)
- [Authors and Acknowledgments](#authors-and-acknowledgments)

## Project Overview

This project investigates the electromagnetic principles behind magnetically steered cardiac ablation using Python-based numerical simulations. A Helmholtz coil pair generates a magnetic field that interacts with a magnetic catheter tip. The model evaluates catheter steering, coil electrical and thermal requirements, mechanical loading, and electrical power deposition in tissue.

The objective is to compare magnetic field strengths of **40 mT, 80 mT, and 160 mT** and identify a balanced engineering design under the assumed constraints.

## Project Milestones

| Milestone | Topic | Source code | Simulation script | Output |
|:--:|:--|:--|:--|:--|
| 1 | Magnetostatics | [View module](emlab/magnetostatics.py) | [View script](scripts/m1_navigation_field.py) | [Results](results/m1_navigation_field.txt) · [Figure](figures/m1_navigation_field.png) |
| 2 | Magnetic steering | [View module](emlab/steering.py) | [View script](scripts/m2_steering.py) | [Results](results/m2_steering.txt) · [Figure](figures/m2_steering.png) |
| 3 | Coil design | [View module](emlab/thermal.py) | [View script](scripts/m3_coil_budget.py) | [Results](results/m3_coil_budget.txt) · [Figure](figures/m3_coil_budget.png) |
| 4 | Tissue conduction | [View module](emlab/conduction.py) | [View script](scripts/m4_tissue.py) | [Results](results/m4_tissue.txt) · [Figure](figures/m4_tissue.png) |
| 5 | System integration | Combined modules | [View script](scripts/m5_system.py) | [Results](results/m5_system.txt) · [Figure](figures/m5_system.png) |

## Getting Started

### Requirements

Python 3.9 or newer is specified in the course setup guide; Python 3.12 is recommended for a fresh installation. The project uses NumPy, SciPy, Matplotlib, and pytest.

1. Download this repository using **Code → Download ZIP**, then extract it.
2. Open the folder containing `check.py` and `requirements.txt` in Visual Studio Code or a terminal.
3. Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### Acceptance Tests

```bash
python scripts/m0_warmup.py
python -m pytest -q
```

Expected acceptance test result:

```text
............................. [100%]
29 passed
```

[View saved test results](results/test_results.txt) · [Browse acceptance tests](tests/)

The supplied `python check.py` command can also be used to check the implementation. On systems where Python is invoked as `python3` or `py`, substitute that command as appropriate.

### Running the Simulations

Run the following commands from the project root:

```bash
python scripts/m1_navigation_field.py
python scripts/m2_steering.py
python scripts/m3_coil_budget.py
python scripts/m4_tissue.py
python scripts/m5_system.py
```

Each script prints numerical results to the terminal and saves its plot in `figures/`. Existing figures may be overwritten when the simulations are rerun.

## Project Structure

```text
.
├── emlab/                 # Physics functions and supporting modules
│   ├── magnetostatics.py  # Magnetic field calculations
│   ├── steering.py        # Magnetic force and torque
│   ├── thermal.py         # Coil power, heating and mechanical loading
│   ├── conduction.py      # Tissue conduction and power deposition
│   ├── constants.py
│   ├── geometry.py
│   ├── plotting.py
│   ├── warmup.py
│   └── __init__.py
├── scripts/               # Executable milestone simulations
├── tests/                 # Acceptance tests
├── figures/               # Generated simulation plots
├── results/               # Reference numerical outputs
├── check.py
├── requirements.txt
└── README.md
```

## Simulation Results

### Milestone 1 — Magnetostatics

The Biot–Savart law is used to calculate the magnetic field of the Helmholtz coil pair. Numerical results are compared with the closed-form on-axis field, and segment convergence and field uniformity are evaluated.

- Numerical center field: **79.642 mT**
- Analytical center field: **79.641 mT**
- Relative error: approximately **0.001%**
- Field variation in the ±50 mm cube: **0.249%**

<p align="center">
  <img src="figures/m1_navigation_field.png" alt="Magnetostatics results" width="90%">
</p>
<p align="center"><em>Figure 1. Magnetostatics results.</em></p>

[Source code](emlab/magnetostatics.py) · [Simulation script](scripts/m1_navigation_field.py) · [Numerical results](results/m1_navigation_field.txt)

### Milestone 2 — Magnetic Steering

Magnetic torque (τ = m × B) competes with the catheter's restoring torque. Increasing field strength reduces steering error, although the catheter does not perfectly follow the commanded angle.

<p align="center">
  <img src="figures/m2_steering.png" alt="Magnetic steering results" width="90%">
</p>
<p align="center"><em>Figure 2. Magnetic steering results.</em></p>

[Source code](emlab/steering.py) · [Simulation script](scripts/m2_steering.py) · [Numerical results](results/m2_steering.txt)

### Milestone 3 — Coil Design

Coil resistance, Joule heating (P = I²R), temperature rise, and attractive force are evaluated. Increasing the field requires more current and substantially increases power dissipation and mechanical loading.

<p align="center">
  <img src="figures/m3_coil_budget.png" alt="Coil design results" width="90%">
</p>
<p align="center"><em>Figure 3. Coil design results.</em></p>

[Source code](emlab/thermal.py) · [Simulation script](scripts/m3_coil_budget.py) · [Numerical results](results/m3_coil_budget.txt)

### Milestone 4 — Tissue Conduction

Electrical conduction is modeled around the ablation electrode. Electric field and conductivity are used to calculate volumetric power density (q = σ|E|²), impedance, and a lesion volume proxy.

<p align="center">
  <img src="figures/m4_tissue.png" alt="Tissue conduction results" width="90%">
</p>
<p align="center"><em>Figure 4. Tissue conduction results.</em></p>

[Source code](emlab/conduction.py) · [Simulation script](scripts/m4_tissue.py) · [Numerical results](results/m4_tissue.txt)

### Milestone 5 — System Integration

The previous models are combined to compare steering performance, tissue power deposition, and coil requirements over commanded angles of 15° to 75°.

<p align="center">
  <img src="figures/m5_system.png" alt="System integration results" width="90%">
</p>
<p align="center"><em>Figure 5. System integration results.</em></p>

[Simulation script](scripts/m5_system.py) · [Numerical results](results/m5_system.txt)

## Design Comparison

| Parameter | 40 mT | 80 mT | 160 mT |
|:--|--:|--:|--:|
| Coil current (A) | 100.5 | 201.0 | 402.0 |
| Power per coil (kW) | 0.37 | 1.47 | 5.86 |
| Attractive force (N) | 174 | 697 | 2,789 |
| Steering error at 75° (degrees) | 51.6 | 38.2 | 24.9 |
| Minimum lesion volume proxy (mm³) | 257.0 | 310.5 | 343.1 |

### Design Recommendation

**80 mT is recommended among the three simulated configurations.** It exceeds the assumed minimum lesion volume proxy of 280 mm³ while reducing coil power and attractive force by approximately 75% relative to the 160 mT design. The two coils together dissipate approximately 2.94 kW, so cooling and mechanical support remain important design considerations.

## Validation and Limitations

All 29 supplied acceptance tests passed, and the five milestone figures were reproduced. Passing the tests verifies the implementation against the supplied checks; it does not establish clinical validity.

The model uses simplified coil geometry, catheter mechanics, tissue properties, and thermal assumptions. The lesion volume is a power-density proxy, not a prediction of actual tissue damage. The 280 mm³ threshold is an assumed engineering criterion, not a clinical requirement. The supplied conduction-model power-accounting limitation is discussed in the project report. Further thermal modeling and experimental validation would be required before clinical application.

## Project Deliverables

- [Final project report (PDF)](Cardiac_Ablation_Report.pdf) — replace this file with the final reformatted report.
- **YouTube demonstration:** pending upload. Replace this line with the video link or use the badge template below.
- [Acceptance test program](check.py) · [Test suite](tests/) · [Saved test results](results/test_results.txt)
- [Python dependencies](requirements.txt)

<!-- After uploading your video, uncomment the following line and replace YOUR_VIDEO_URL:
[![YouTube](https://img.shields.io/badge/YouTube-Watch%20Demonstration-red?logo=youtube)](YOUR_VIDEO_URL)
-->

## Authors and Acknowledgments

**Project team:** [Add your name and team members]

Course-provided starter code, simulation drivers, and acceptance tests form the foundation of this project. The completed mathematical implementations and resulting analysis are documented in the project report. Disclose any AI assistance in accordance with course requirements.
