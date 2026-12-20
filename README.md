# Mechanical & Process Engineering Portfolio

**Aina Farourke** · Third-Year MEng Mechanical Engineering, Heriot-Watt University Malaysia · High Achiever’s Scholar · Former Linde Engineering Intern (ROC)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aina_Farourke-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aina-farourke-621bb6281/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## Overview

This repository hosts **public-safe engineering case studies** covering thermal equipment design, structural and contact finite element analysis (FEA), composite laminate failure assessment, mechanical CAD integration, and computational fluid dynamics (CFD).

---

## Selected Engineering Case Studies

| # | Project | Year | Key Verified Outcomes | Tools |
| :-: | :--- | :-: | :--- | :--- |
| 01 | [**Plate and Gasket Heat Exchanger Design**](projects/01-heat-exchanger-htri/README.md) | 2026 | Evaluated 3 commercial 316 SS configurations; selected design achieving **69.1°C** outlet (≥ 66°C min), **3.45 / 6.18 kPa** pressure drops (≤ 50 kPa limit), and **< 1%** manual vs. HTRI duty discrepancy. | `HTRI` `Heat Transfer` |
| 02 | [**Thick-Walled Cylinder Stress Analysis**](projects/02-thick-cylinder-abaqus/README.md) | 2025 | Evaluated hoop & radial stresses up to **70 bar** across 7 pressure levels and 4 mesh densities using strain gauges, Lamé’s equations, and Abaqus axisymmetric FEA; identified experimental/numerical discrepancies and reliability checks. | `Abaqus` `FEA` `Stress Analysis` |
| 03 | [**Spherical Indentation of Heterogeneous Materials**](projects/03-spherical-indentation-abaqus/README.md) | 2026 | Benchmarked elastic contact against Hertz theory (**0.35%** force, **2.16%** peak pressure deviation); quantified **~81%** apparent hardness increase for near-surface ceramic inclusions. | `Abaqus` `Contact Mechanics` |
| 04 | [**Composite Rear Wing Structural Assessment**](projects/04-composite-laminate-matlab/README.md) | 2026 | Designed an 8-ply carbon fibre–epoxy laminate using Classical Laminate Theory (max stress & Tsai–Hill); achieved **8.94** minimum reserve factor (vs. 1.50 requirement) with **0.30%** max analytical vs. MATLAB difference. | `MATLAB` `Composites` `CLT` |
| 05 | [**AWCS Blockage-Clearing Robot**](projects/05-awcs-robot-inventor/README.md) | — | Designed mechanical end effectors and mounting brackets in Autodesk Inventor; resolved cross-component dimensional incompatibilities during collaborative assembly integration. | `Autodesk Inventor` `CAD` |
| 06 | [**Computational Fluid Dynamics of a Flat Plate**](projects/06-flat-plate-cfd-ansys/README.md) | 2026 | Simulated drag and turbulent boundary layers across **7 inlet velocities (4–25 m/s)** and 3 mesh densities; medium mesh matched fine-mesh drag within **~3%**. | `ANSYS Fluent` `CFD` |

---

## Industrial Experience Summary (Public-Safe Overview)

**Engineering Intern – Performance Department · Linde (Remote Operations Centre, May 2026 – Sep 2026, 16 Weeks)**
- Expanded **PER Online** digital performance monitoring coverage from **0 to 20 industrial plants**.
- Independently interpreted HMIs, PFDs, and P&IDs to trace instrumentation inputs and derive missing temperature, pressure, and flow parameters via engineering calculations and mass-balance principles.
- Built and refined equipment regression models (compressors, turbine–booster systems, heat exchangers, reboilers, and cooling water systems) in `iHistorian` and `Microsoft Excel`, supporting scorecard/Power BI troubleshooting and regional site escalation.

---

## Repository Structure

```text
mechanical-engineering-portfolio/
├── README.md
├── LICENSE
└── projects/
    ├── 01-heat-exchanger-htri/
    ├── 02-thick-cylinder-abaqus/
    ├── 03-spherical-indentation-abaqus/
    ├── 04-composite-laminate-matlab/
    ├── 05-awcs-robot-inventor/
    └── 06-flat-plate-cfd-ansys/
```

---

## Confidentiality & Academic Integrity Notice

- **Zero proprietary industrial data:** No Linde plant data, instrumentation tag identifiers, HMI/P&ID screenshots, operating setpoints, or company HSE materials are stored or published here.
- **Public-safe academic summaries:** Coursework reports, student IDs, and unapproved team assets are kept private; each case study contains concise public-safe engineering summaries and verified outcomes only.
