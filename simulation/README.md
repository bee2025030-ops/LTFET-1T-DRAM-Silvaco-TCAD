# Simulation Files

This directory contains the Silvaco ATLAS input decks developed for the simulation of an L-shaped Tunnel Field-Effect Transistor (LTFET)-based One-Transistor Dynamic Random Access Memory (1T DRAM) device.

The implementation is based on the research paper:

**L-Shaped Tunnel Field-Effect Transistor-Based 1T DRAM With Improved Read Current Ratio, Retention Time, and Sense Margin**

## File Description

| File | Description |
|---|---|
| `01_ltfet_structure.in` | Defines the device structure, material regions, doping profiles, mesh and electrodes. |
| `02_ltfet_transient.in` | Contains the simulation setup for studying transient memory operation. |
| `03_ltfet_retention.in` | Contains the simulation setup for investigating data retention characteristics. |

## Simulation Environment

- **TCAD Tool:** Silvaco ATLAS
- **Device:** L-shaped Tunnel Field-Effect Transistor (LTFET)
- **Memory Architecture:** One-Transistor Dynamic Random Access Memory (1T DRAM)
- **Storage Region:** Silicon-Germanium (SiGe)

## Execution

The input decks are intended to be executed using Silvaco DeckBuild with the ATLAS simulator.

Execute the decks in the appropriate order, beginning with the device structure definition, followed by the memory-operation and retention simulations.

## Objectives

The simulations aim to investigate:

- Device structure and electric-field distribution
- Memory write and read operations
- Read current characteristics
- Data retention behaviour
- Read current ratio and sense margin

## Note

The input decks represent a TCAD implementation based on the referenced research work. Simulation results and performance analysis will be added after successful execution and verification.
