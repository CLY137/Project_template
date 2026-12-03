# Project: Chiral Spin Chain with an inhomogeneous coupling

## Goal

The main objective of this project is to study the transition amplitude and correlation functions analytically and numerically in the (1+1)D Heisenberg chain deformed by the scalar chiral operator with an inhomogeneous coupling. We are looking for the analogue phenomena of black hole physics in our model.

## Project Structure & Module Organization

This repository is a starting point for chiral spin chain physics research in Python.
- `code/Mathematica code/` holds mathematica notebooks which carry out the symbolic computation.
- `code/Tensor_network_python/spin_chain_tools/` is the modular tensor-network package. code/Tensor_network_python/spin_chain_tools/USER_GUIDE.md is the documentation of user guidelines.
- `Note/` holds local research notes and is excluded from Git.
- `.venv/` is the local Python environment and is excluded from Git.
- `paper/` holds the major references for this project and is excluded from Git.
- `Agent_guide/Literature.md` is the guidelines for literature search. Read it before the literature search.

Place reusable numerical and lattice utilities under `code/`. Add automated tests under a root-level `tests/` directory as functionality develops. No tracked datasets, assets, or dependency manifest currently exist. Keep essential documentation in tracked files rather than only in `Note/`.

## Conventions

## Current status

**Last result:**

**Established:**
- The tensor network python module is established. We leave optimisation for future.

## Chat formatting (NON-NEGOTIABLE)

- For symbolic calculation, use wolfram plugin to double check if possible
- NEVER use phrases like ‘this becomes’ or ‘for consistency’ to skip steps. Either show the calculation or say ‘I don’t know.’

## Git


## Numerics
- Primary engine: Python 
- Mathematica (wolframscript): for symbolic verification only

