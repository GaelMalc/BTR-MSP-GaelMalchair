# Benchmark Points & Primordial Black Hole Simulations

This repository contains the code used to compute the benchmark points (in the `benchmark` folder) and to run the primordial black hole (PBH) simulations (in the `PBHsim` folder).

## Benchmark points (`benchmark/`)

The `Benchmark.ipynb` notebook gathers all the benchmark points (GW170729, GW170814, GW170817 and GW170818) in a single Colab notebook. To run it:

1. Download the `.hdf5` data files `GW170729_GWTC-1.hdf5`, `GW170814_GWTC-1.hdf5` and `GW170818_GWTC-1.hdf5` from https://dcc.ligo.org/LIGO-P1800370/public (GW170817 needs no file: its parameters are written in the code).
2. Open the notebook in Colab.
3. Upload the three files to the Colab environment.
4. Run all cells.

## Primordial black hole simulations (`PBHsim/`)

This folder contains three Colab notebooks (`.ipynb`):

1. `AsteroidMassRangeWaveforms+Designs.ipynb`: SNR simulations and graphs for binary PBHs in the asteroid mass range, looped over luminosity distance, for three waveforms (IMRPhenomD, IMRPhenomHM and TaylorF2_RestrictedPN) and both Einstein Telescope designs (2L and triangle).
2. `IMRPhenomD+HM_ET2L+ETtriangle_SNR+Graph.ipynb`: SNR simulations and graphs for both waveforms and both Einstein Telescope designs, looped over the relevant mass range and redshift.
3. `CE+ET2L+ETtriangle.ipynb`: SNR simulations and graphs combining Cosmic Explorer with each of the two Einstein Telescope designs, for the IMRPhenomHM waveform only.

To run any of them, open it in Colab and run all cells.

---

Thank you for your interest in this project.
