# QS-STIN: Quantum-Safe Trust Architecture for Satellite–Terrestrial Integrated Networks
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24962729.svg)](https://doi.org/10.5281/zenodo.24962729)

Reproducible Python implementation of the QS-STIN demonstrator: SHA3-256 hash-chained ledger commitments, receiver-side tamper detection, an audit log for rejected blocks, and a bounded pair-specific trust score with decay and recovery, evaluated on public NASA Common Metadata Repository (CMR) records.

## Contents

| Path | Description |
|---|---|
| `QS_STIN_Simulation.ipynb` | Complete, executed notebook: configuration, primitives, online simulation, the five experiments, figures and result files. |
| `data/cmr_snapshot.json` | Snapshot of 20 CMR collection records (provider LPCLOUD) used for the reported results. |
| `outputs/results.json` | Every number reported in the evaluation. |
| `outputs/*.csv` | Pair trust, trust versus tamper rate, verification matrix, latency sweep. |
| `outputs/figures/` | All evaluation figures. |

## What the simulation does

Each transaction is one metadata exchange between a satellite-side provider and a terrestrial operator:

1. A CMR record is normalized, perturbed with simulated position and sensor fields, and hashed with SHA3-256.
2. The sender builds a block that links to the head of the operational ledger and commits its hash.
3. With a pair-specific probability, the block or its payload is tampered with after commitment.
4. The receiver recomputes both hashes and checks the link against its own replica of the ledger head.
5. A valid block extends the operational ledger; an invalid block is rejected and recorded in a separate hash-chained audit log.
6. The trust score of the pair increases by `beta` on a valid block and decreases by `alpha` on an invalid one, bounded to [0, 1].

## Experiments

| # | Experiment | Output |
|---|---|---|
| 1 | Per-pair trust, ledger and audit-log growth, storage (30 runs × 2000 transactions) | `Fig2`, `Fig7`, `Fig8`, `pair_trust.csv` |
| 2 | Trust versus tamper rate, with and without recovery; break-even rate `beta/(alpha+beta)` | `Fig3`, `trust_vs_rate.csv` |
| 3 | Recovery after a transient tampering burst | `Fig4` |
| 4 | Verification matrix: tampering classes detected by a plain log, a per-record hash and the hash-chained ledger | `verification_matrix.csv` |
| 5 | Commitment latency: measured processing time plus a LEO propagation-delay and link-outage model | `Fig5`, `Fig6`, `latency_sweep.csv` |

## Scope

The demonstrator provides tamper evidence and traceability. Commitments are not signed or keyed, so it does not provide non-repudiation or fair exchange; a block modified and re-hashed before its commitment reaches the receiver is not detected (last row of the verification matrix).

## Running

Open the notebook in Google Colab or Jupyter (Python 3.9+) and run all cells; it takes about one minute. Dependencies: `numpy`, `pandas`, `matplotlib` (`requests` only when `use_snapshot=False` to query CMR live). All experiments are seeded: trust, detection and growth results are reproduced exactly, while processing times depend on the machine.

## Data

NASA Common Metadata Repository, publicly accessible at https://cmr.earthdata.nasa.gov/.

## Citation

Archived release: https://doi.org/10.5281/zenodo.24962729 (see also `CITATION.cff`).

## License

MIT — see `LICENSE`.
