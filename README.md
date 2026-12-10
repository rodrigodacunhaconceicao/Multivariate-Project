# Multivariate Project

Academic multivariate analysis comparing EU countries across **young**, **middle-aged** and **old** age groups, using Python.

## Current work

The current analysis uses **dataset_2.xlt**. The two notebooks preserved here are earlier versions which still read four separate age-group datasets; they have not been adapted to the current single-dataset workflow.

## Files

- `dataset_2.xlt`: dataset used in the current work.
- `MultivariateProject.ipynb` and `MultivariateProjectv2.ipynb`: earlier exploratory notebooks.
- `dataset_18_24.xlt`, `dataset_25_49.xlt`, `dataset_50_65.xlt`, `dataset_65plus.xlt`: earlier inputs, retained to support those notebooks.
- `requirements.txt`: Python dependencies.

## Methods in the earlier notebooks

Descriptive statistics, missing-value inspection, KNN imputation, standardisation, correlation and partial correlation, KMO diagnostics, factor analysis, and varimax/quartimax rotations.

## Setup

Install dependencies with `python -m pip install -r requirements.txt`, then launch `jupyter lab` from the repository directory. The Excel reader engine must match the input file format.

The second notebook includes alternative variable-removal experiments: running all removal cells sequentially attempts to drop `voluntary_act%` twice. Select one experiment and restart the kernel before rerunning. Its current concatenation excludes the 65+ dataset. Dependencies are not fully version-locked; an end-to-end rerun has not been validated.

## Separate project

Parking Garage is an independent project in R. Its original report is in [parking-garage-occupancy-original](https://github.com/rodrigodacunhaconceicao/parking-garage-occupancy-original); the R/Quarto source is in [parking-occupancy-prediction](https://github.com/rodrigodacunhaconceicao/parking-occupancy-prediction).
