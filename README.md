# Multi-scale spatial organization in freely foraging marmosets

Analysis code accompanying:

> El Mahmoudi, N.\*, Lanzarini, F.\*, Ziaie Nezhad, F., Surendran, D., & Laurens, J. (2026).
> **Experience-dependent emergence of multi-scale spatial organization during foraging in freely moving marmosets.**
> *iScience.* DOI: *to be added*
>
> \* Co-first authors

Ernst Strüngmann Institute (ESI) of the Max Planck Society, Frankfurt am Main, Germany.

> **Note:** analysis notebooks will be added to this repository before the
> article's publication date. The DOI above always resolves to the most
> recent version.

## Overview

Analysis code characterizing how spatial organization emerges with repeated foraging
experience in two freely moving common marmosets (*Callithrix jacchus*) exploring a
semi-naturalistic, depletion-based environment.

## Data

Raw behavioral data are archived separately on
**[Mendeley Data](https://doi.org/10.17632/769d7jwchw.1)** (DOI: 10.17632/769d7jwchw.1).

Download the dataset into `data/` before running the notebooks. This folder is not
tracked in the repository.

## Contents

- `notebooks/` — Jupyter notebooks, numbered in the order they should be run
- `requirements.txt` — Python dependencies, installed with `pip install -r requirements.txt`

Analyses rely on NumPy, pandas, SciPy, scikit-learn, statsmodels and scikit-posthocs.
Behavioral events were annotated with [BORIS](https://www.boris.unito.it).

## License

MIT — see [LICENSE](LICENSE).

## Contact

Nada El Mahmoudi — <nada.elmahmoudi@gmail.com>
