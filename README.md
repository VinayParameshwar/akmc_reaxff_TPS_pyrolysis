# Preparing a Reactive Force Field for the Potential Energy Surface Exploration of the Thermal Protection System

**Master's Thesis | TUM School of Engineering and Design – Chair of Thermodynamics**
Vinay Parameshwar | Technical University of Munich (TUM)

## Overview

Thermal protection systems (TPS) shield reentry vehicles from extreme aerodynamic heating, and the pyrolysis of their materials is governed by atomic-scale bond rearrangements. Many of these events occur on timescales that conventional molecular dynamics (MD) cannot easily reach.

This thesis applies **adaptive kinetic Monte Carlo (aKMC)** to explore the potential energy surface (PES) of TPS-relevant materials. The simulations couple the **eOn** long-timescale dynamics software with the **ReaxFF** reactive force field evaluated in **LAMMPS**. A central focus is preparing this setup for reliable PES exploration: how the numerical behaviour of the force field and the simulation settings affect structural optimisation, saddle point searches and state identification.

## Research Objectives

1. **Simulation framework**: Set up a coupled eOn / LAMMPS / ReaxFF workflow for off-lattice aKMC simulations of reactive carbon-based systems.
2. **PES preparation**: Assess the numerical suitability of ReaxFF for geometry optimisation and saddle point searches, and establish a systematic procedure for choosing convergence settings.
3. **PES exploration**: Apply aKMC to representative TPS model systems to search for thermally accessible processes.
4. **Analysis**: Develop post-processing tools to evaluate search outcomes, energy barriers and structural changes between states.

## Model Systems

| System | Relevance |
|---|---|
| Phenolic resin oligomer | Representative of the polymer matrix in ablative TPS materials |
| Oxygen-functionalised graphene sheet | Representative of a carbonaceous structure with oxygen functional groups |

## Methodology

<p align="center">
  <img src="images/AKMC_FlowChart2.png" alt="Flowchart of the adaptive kinetic Monte Carlo cycle with the dimer method for saddle point searches" width="550">
</p>

Starting from a local minimum, each aKMC cycle proceeds as follows:

1. **Random displacement**: The current state is perturbed to start a saddle point search.
2. **Dimer method**: A pair of images is created, then rotated and translated until the force convergence criterion is met.
3. **Saddle point validation**: Rejected searches restart from a new random displacement.
4. **Rate table**: Rates of validated processes are estimated with harmonic transition state theory (HTST).
5. **Confidence criterion**: Searches continue until the process table is considered sufficiently complete.
6. **KMC step**: A process is selected, the simulation clock advances and the cycle repeats from the new state.

Further aspects of the methodology:

- **Adaptive KMC**: The event catalogue is built on the fly, without a predefined lattice or reaction list.
- **Saddle point search**: Minimum-mode following with the dimer method requires no prior knowledge of the final state.
- **Optimiser study**: Comparison of L-BFGS, conjugate gradient (CG) and FIRE for minimisation on the ReaxFF PES.
- **PES smoothness**: Examination of ReaxFF bond-order cutoffs and their implications for optimisation, with reference to tapered formulations in the literature.

## eOn–LAMMPS Coupling

<p align="center">
  <img src="images/E-L_coupling.png" alt="Data exchange between the eOn aKMC framework, LAMMPS and the ReaxFF force field" width="850">
</p>

| Component | Role |
|---|---|
| **eOn** | Generates events, runs saddle point searches, builds the rate table and performs the aKMC step |
| **LAMMPS** | Receives atomic configurations from eOn and returns the potential energy and atomic forces |
| **ReaxFF** | Evaluates bond orders, energies and forces within LAMMPS |

During each search, eOn passes atomic configurations to LAMMPS, which evaluates them with ReaxFF and returns energies and forces.

## Analysis Tools

| Task | Description |
|---|---|
| Convergence analysis | Tracking force and energy behaviour across optimisers and convergence criteria |
| Search outcome analysis | Classifying saddle searches by success and failure mode |
| Process analysis | Evaluating energy barriers relative to the thermal energy |
| Structural analysis | Parsing eOn `.con` files, detecting bond changes with the minimum-image convention |
| Visualisation | Ball-and-stick rendering of atomic structures and publication-quality plots |

## Technologies Used

| Tool | Purpose |
|---|---|
| eOn | Adaptive kinetic Monte Carlo and saddle point searches |
| LAMMPS | Energy and force evaluation |
| ReaxFF | Reactive interatomic potential |
| Python | Output parsing, analysis and structure visualisation |
| MATLAB | Generation of pgfplots figures |
| LaTeX | Thesis writing and typesetting |
| Linux | Build and simulation environment |

## Thesis Structure

1. Introduction
2. Theoretical Background (from MD to accelerated MD to aKMC)
3. Simulation Methodology
4. Simulation Setup
5. Results and Discussion
6. Conclusions and Outlook

## Data Availability

Simulation results, production input files, force field parameter files and the thesis manuscript are not included in this repository. This README describes the scope and methodology of the work only.

## Skills Demonstrated

- Atomistic simulation and reactive force fields
- Long-timescale methods: adaptive kinetic Monte Carlo and transition state theory
- Numerical optimisation and saddle point search algorithms
- Compiling and integrating scientific software (eOn with LAMMPS) on Linux
- Data analysis and visualisation in Python and MATLAB
- Critical assessment of numerical accuracy and simulation reliability

## Key References

- A. C. T. van Duin, S. Dasgupta, F. Lorant, W. A. Goddard III, "ReaxFF: A Reactive Force Field for Hydrocarbons," *J. Phys. Chem. A* 105, 9396 (2001).
- G. Henkelman, H. Jónsson, "A dimer method for finding saddle points on high dimensional potential surfaces using only first derivatives," *J. Chem. Phys.* 111, 7010 (1999).
- G. Henkelman, H. Jónsson, "Long time scale kinetic Monte Carlo simulations without lattice approximation and predefined event table," *J. Chem. Phys.* 115, 9657 (2001).
- L. Xu, G. Henkelman, "Adaptive kinetic Monte Carlo for first-principles accelerated dynamics," *J. Chem. Phys.* 129, 114104 (2008).
- S. T. Chill et al., "EON: software for long time simulations of atomic scale systems," *Model. Simul. Mater. Sci. Eng.* 22, 055002 (2014).
- D. Furman, D. J. Wales, "Transforming the Accuracy and Numerical Stability of ReaxFF Reactive Force Fields," *J. Phys. Chem. Lett.* 10, 7215 (2019).

## Author

**Vinay Parameshwar**
GitHub: [github.com/VinayParameshwar](https://github.com/VinayParameshwar)
Institution: Technical University of Munich (TUM)

---

*Master's Thesis — TUM School of Engineering and Design, Chair of Thermodynamics*
