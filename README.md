# C-H-F-Al-O-ReaxFF-force-field

Reactive force field (**ReaxFF**) parameter set for **C / H / F / Al / O** systems, developed to model condensed-phase **poly(vinylidene fluoride) (PVDF)** and chemical reaction mechanisms involving **aluminum (Al)**.

This repository accompanies the study:
> **"C/H/O/F/Al ReaxFF Force Field Development and Application to Study the Condensed-Phase Poly(vinylidene fluoride) and Reaction Mechanisms with Aluminum"**  
> Yawei Gao, Wenbo Zhu, Tao Wang, Dundar Yilmaz, et al., *The Journal of Physical Chemistry C*, Vol. 126, Issue 27 (2022).

---

## Overview

The **C/H/O/F/Al** ReaxFF parameterization targets reactive molecular dynamics (MD) simulations of fluorine-containing polymers and energetic/reactive metal interfaces, including:
- Structural, conformational, and condensed-phase properties of PVDF chains/phases.
- Bond breaking/formation and reactive pathways between PVDF / fluorinated species and aluminum.
- Multi-element interactions across **C**, **H**, **F**, **Al**, and **O**.

---
<!--
## Repository Contents

Update the filenames below to match the files in this repository:

- `[ffield_filename]` — ReaxFF force field parameter file (`C`, `H`, `F`, `Al`, `O`).
- `[control_filename]` — Example ReaxFF control / simulation settings file (e.g., charge equilibration / `ffield` control parameters).
- `examples/` — `[Optional: sample input structures (`.xyz` / data files) and run scripts for LAMMPS / ADF / AMS]`
- `LICENSE` — `[Specify repository license, e.g., MIT, BSD-3-Clause, or CC BY 4.0]`

---
-->
## Usage

### LAMMPS (`pair_style reaxff`)

Ensure your LAMMPS build includes the `REAXFF` package (`pair_style reaxff` / `pair_style reax/c` in legacy builds). A typical setup follows:

```lammps
units           real
atom_style      charge

read_data       [your_structure_file.data]

pair_style      reaxff [your_control_file] safezone 1.6 mincap 100
pair_coeff      * * [your_ffield_file] C H F Al O

neighbor        2.0 bin
neigh_modify    every 10 delay 0 check no

fix             1 all qeq/reaxff 1 0.0 10.0 1e-6 reaxff
