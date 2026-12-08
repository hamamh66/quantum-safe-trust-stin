# QS-STIN: Quantum-Safe Trust Architecture for Satellite–Terrestrial Integrated Networks
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24957133.svg)](https://doi.org/10.5281/zenodo.24957133)

Reproducible Python implementation of the QS-STIN simulation framework: quantum-safe (SHA3-256) ledger commitments, sender–receiver tamper detection, and evidence-based trust dynamics for multi-operator exchanges in satellite–terrestrial integrated networks (STINs).

## Contents

| File | Description |
|---|---|
| `QS_STIN_Simulation.ipynb` | Complete pipeline: NASA CMR metadata acquisition and normalization, controlled mutation, quantum-safe hashing, hash-chained block construction, attack injection, validity checking, trust update, metric logging, and generation of all figures and summary tables. |

## What the simulation does

Each step represents one metadata-exchange transaction between a satellite-side provider and a terrestrial operator:

1. Public Earth-observation metadata is retrieved from NASA's Common Metadata Repository (CMR) and normalized into a compact JSON record.
2. The record is hashed with SHA3-256 and committed to a new block that also carries the sender, receiver, timestamp, and the previous block hash.
3. With probability equal to the attack rate, a post-commitment field (for example, the receiver identity) is tampered with.
4. The receiver recomputes the block hash; a mismatch marks the block invalid.
5. The trust score is kept on valid blocks and decreased by a decay factor on invalid ones.

Logged metrics: trust evolution, attack flags, sender–receiver hash agreement, transaction latency, ledger growth, per-block storage, rolling trust variance and standard deviation, and their distributions.

## Running

Open the notebook in Google Colab or Jupyter (Python 3.9+) and run all cells. Dependencies: `requests`, `numpy`, `pandas`, `matplotlib`. Internet access is required for the NASA CMR queries.

## Data

NASA Common Metadata Repository, publicly accessible at https://cmr.earthdata.nasa.gov/.

## Citation

If you use this code, please cite the archived release: https://doi.org/10.5281/zenodo.24957133 (see also `CITATION.cff`).

## License

MIT — see `LICENSE`.
