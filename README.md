# L-Shaped TFET-Based 1T DRAM | Silvaco ATLAS TCAD

## Overview

This project presents a TCAD-based implementation of an L-shaped Tunnel Field-Effect Transistor (LTFET)-based One-Transistor Dynamic Random Access Memory (1T DRAM) with a SiGe carrier storage region.

The device is investigated using Silvaco ATLAS to study its structure, memory operations and retention characteristics.

The implementation is based on the research paper:

**L-Shaped Tunnel Field-Effect Transistor-Based 1T DRAM With Improved Read Current Ratio, Retention Time, and Sense Margin**

Authors: Neha Kamal, Alok Kumar Kamal and Jawar Singh.

Journal: IEEE Transactions on Electron Devices, Vol. 68, No. 6, 2021.

DOI: https://doi.org/10.1109/TED.2021.3074348

## Objectives

- Model an L-shaped TFET-based 1T DRAM structure.
- Incorporate a SiGe storage region for hole storage.
- Investigate write, hold and read operations.
- Analyse transient device behaviour.
- Evaluate data retention characteristics.
- Study read-current distinction between stored logic states.

## Device Architecture

The proposed memory cell consists of:

- L-shaped tunnel field-effect transistor.
- Two independently controlled gates.
- SiGe-based carrier storage region.
- Source and drain terminals.
- HfO2 gate dielectric.

The two gates provide separate control over memory writing and reading.

## Simulation Workflow

### 1. Device Structure
`01_ltfet_structure.in`

Defines the 2D device geometry, material regions, electrodes, doping profiles and mesh.

### 2. Transient Simulation
`02_ltfet_transient.in`

Investigates the sequential memory operations:

- Write '1'
- Hold '1'
- Read '1'
- Write '0'
- Hold '0'
- Read '0'

### 3. Retention Simulation
`03_ltfet_retention.in`

Investigates the retention behaviour of both stored logic states by applying read pulses at different hold times.

## Physical Models

The simulation decks incorporate models including:

- Fermi statistics
- Bandgap narrowing (BGN)
- Shockley–Read–Hall recombination (SRH)
- Carrier mobility model (CVT)
- Non-local band-to-band tunnelling (BTBT)

Additional models and their activation status are documented in the respective simulation decks.

## Results and Analysis

Simulation results and extracted parameters will be presented here.

Key performance metrics:

- Read current ratio (IR1/IR0)
- Retention time (RT)
- Sense margin (SM)
- Hole concentration in the SiGe storage region

## Tools and Technologies

- Silvaco ATLAS TCAD
- TonyPlot
- Semiconductor device modelling
- 2D numerical device simulation

## Reference

Kamal, N., Kamal, A. K., and Singh, J., "L-Shaped Tunnel Field-Effect Transistor-Based 1T DRAM With Improved Read Current Ratio, Retention Time, and Sense Margin," IEEE Transactions on Electron Devices, 2021.

DOI: https://doi.org/10.1109/TED.2021.3074348

## Disclaimer

This repository contains an independent academic implementation based on the referenced research paper. Simulation results may differ from the published results depending on device parameters, model configurations and simulator versions.
