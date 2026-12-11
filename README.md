# Nanographene chain gaps from monomer contact vectors and trimer spectra

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25078851.svg)](https://doi.org/10.5281/zenodo.25078851)

This repository provides the code and data for computing the single-particle band gaps of alternating nanographene chains assembled from benzenoid monomers with two zero modes. It accompanies the article *When Dimer Spectra Fail: Recovering Nanographene Chain Gaps from Trimer Spectra*.

Two chains assembled from structurally identical dimers can have very different gaps. The missing information is the relative orientation of the zero-mode combinations engaged at the two contacts of each monomer. The notebook computes these contact vectors from the isolated monomer, predicts the chain gap in closed form, and compares the prediction with the direct gap of the full tight-binding chain. It also recovers the same information from the spectra of two complementary finite trimers.

## Contents

| Path | Description |
|---|---|
| `notebook/Nanographene_Chain_Junctions.ipynb` | Complete computation: model, monomer library, chain survey, analysis, figures, robustness certificate, finite-fragment recovery |
| `data/survey_chains.csv` | The 1411 surveyed chains with structural keys, predicted gaps, band edges and dimer levels |
| `data/matched_pairs.csv` | The 520 pairs of chains built from structurally identical dimers, with gap contrasts and certified bounds |
| `data/benchmarks.csv`, `data/provenance.csv` | Benchmark chains ([3]-triangulene, dibenzotriangulene, olympicene) and their provenance |
| `data/robust_design.csv`, `data/robust_design.json` | Continuous gap-contrast certificate under independent junction-strength scaling |
| `data/trimer_recovery.csv`, `data/trimer_recovery.json` | Gaps recovered from finite dimer and trimer spectra |
| `data/results.json`, `data/manifest.json` | Summary values; configuration, software versions and source hash of the run |
| `data/geometries/` | Coordinates of the benchmark chains and of the featured matched pairs (unit: C–C bond length) |

## Model

All structures are ideal planar subsets of one honeycomb lattice. The tight-binding Hamiltonian uses first-, second- and third-neighbour hoppings $t_1 = 2.8$ eV, $t_2 = 0.07$ eV and $t_3 = 0.42$ eV. The library contains all simply connected benzenoids with at most nine rings that have a sublattice imbalance of two and exactly two zero modes. All gaps are single-particle gaps; structural relaxation and interacting ground states are outside the scope of the computation.

## Running

The notebook runs in Jupyter or Google Colab with Python 3 and the packages in `requirements.txt`. A full run takes about ten minutes on two CPU cores. Section 8 (robustness certificate) and Section 9 (finite-fragment recovery) can be run on the archived tables in `data/` without repeating the survey: set `table_dir` to the `data` folder as described in those sections.

## Citation

If you use this code or data, please cite the archived release: Habib Hamam, *Nanographene chain gaps from monomer contact vectors and trimer spectra*, Zenodo, 2026, https://doi.org/10.5281/zenodo.25078851 (see also `CITATION.cff`).

## Licence

MIT; see `LICENSE`.
