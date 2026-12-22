# AGENTS.md

## Project Overview

Kalista is a scientific computing package for evaluating two-time
correlation functions using the Method of Collective Truncation
(MKCT), with an emphasis on quantum dynamics and time-domain
simulations.

The project aims to develop a physically motivated, mathematically
rigorous, numerically reliable and computationally efficient
framework for quantum dynamical calculations.

## Repository Layout

The repository is organised into four top-level directories:

```
kalista/
├── AGENTS.md          # this file
├── .gitignore
├── pyproject.toml     # package metadata and dependencies (to be added)
├── kalista_src/       # the importable Python package (package source code)
│   ├── __init__.py
│   ├── models/        # physical models: Hamiltonians, system-bath couplings
│   ├── operators/     # operator/state representations and superoperators
│   ├── mkct/          # MKCT hierarchy construction and truncation schemes
│   ├── propagate/     # time propagation of states and operator-space vectors
│   └── tests/         # unit and validation tests
├── script/            # runnable driver scripts (simulations, benchmarks)
├── notes/             # derivations, LaTeX/markdown notes, literature references
└── result/            # generated numerical outputs (never committed; see .gitignore)
```

Conventions tied to this layout:

- All library code lives in `kalista_src/`; nothing in `script/` is
  imported by the package. Scripts import the package and are meant to
  be run from the repository root, e.g. `python script/run_<name>.py`.
- `script/` contains one self-contained driver per study; shared
  configuration (system parameters, truncation levels, time grids,
  random seeds) is passed explicitly, not via global state.
- `notes/` holds theoretical derivations and references in Markdown or
  LaTeX; keep the equation numbering used there aligned with docstrings
  in `kalista_src/`.
- `result/` is scratch space for figures, trajectories and checkpoints.
  It is gitignored (except a `.gitkeep`); do not commit numerical
  outputs. Write results there with paths relative to the repo root so
  runs are reproducible from a fresh clone.
- Tests live in `kalista_src/tests/` and are run with `pytest` from the
  repository root.

## Scientific Principles

- Prioritise physical and mathematical correctness over implementation
  convenience.
- Maintain a clear correspondence between theoretical equations and
  their numerical implementation.
- Do not introduce approximations without explicitly identifying their
  assumptions, physical implications and validity.
- Distinguish exact mathematical identities, numerical approximations
  and physical modelling assumptions.
- Challenge potentially incorrect assumptions or derivations rather
  than accepting them uncritically.
- Do not invent theoretical results, numerical benchmarks or references.

## Mathematical Conventions

- Use consistent notation throughout derivations, documentation
  and implementation.
- Clearly distinguish Hilbert space, operator space and Liouville space.
- Explicitly define inner products, superoperators, projection
  operators and commutators.
- Distinguish Schrödinger, Heisenberg and interaction pictures.
- Preserve operator ordering, particularly for two-time correlation
  functions involving non-commuting operators.
- Explicitly distinguish absolute time, initial time and time delay.
- Clearly state sign conventions, Fourier transform conventions
  and units whenever relevant.
- Do not assume time-translational invariance, stationarity or
  equilibrium unless justified.

## Implementation Guidelines

- Use Python as the primary programming language.
- Prefer NumPy and SciPy for reference implementations.
- Introduce Numba, JAX or other acceleration frameworks only where
  they provide meaningful advantages.
- Prefer transparent implementations that closely follow the theory.
- Avoid unnecessary abstractions, dependencies and overengineering.
- Keep the `kalista_src/` subpackages separated by concern: physical
  models, operator representations, MKCT algorithms and numerical
  propagation must not be mixed in one module.
- Avoid hardcoding system-specific assumptions into general algorithms;
  system parameters belong in `script/` drivers or config objects.
- Support complex-valued operators and states wherever required.
- Do not silently modify existing public interfaces or scientific
  behaviour.

## Numerical Accuracy and Performance

- Establish a correct reference implementation before optimisation.
- Benchmark approximate methods against exact calculations for
  sufficiently small systems.
- Test convergence with respect to all relevant numerical and
  truncation parameters.
- Prefer double precision by default unless otherwise justified.
- Monitor numerical stability, memory consumption and computational cost.
- Avoid constructing explicitly large or dense operator-space matrices
  when an equivalent matrix-free formulation is available.
- Reuse intermediate quantities whenever mathematically justified.
- Do not sacrifice numerical accuracy for computational performance
  without explicit discussion and benchmarking.

## Testing and Validation

- Tests live in `kalista_src/tests/` and run with `pytest` from the
  repository root; every new algorithm needs at least one validation
  test, not just a smoke test.
- Where applicable, validate implementations against:
  - Analytically solvable model systems.
  - Exact diagonalisation.
  - Direct time propagation.
  - Established MKCT implementations.
  - Equal-time and single-time limiting cases.
  - Relevant symmetry, conservation and Hermiticity properties.
- Test both equilibrium and non-equilibrium cases where supported.
- Verify numerical results rather than merely checking whether the
  code executes successfully.

## Research Workflow

When implementing a new theoretical method:

1. Identify the relevant theoretical formulation.
2. Define the mathematical objects and conventions.
3. Derive or verify the working equations (record them in `notes/`).
4. Discuss assumptions and computational complexity.
5. Implement a minimal reference version in `kalista_src/`.
6. Validate against exact or independently established results.
7. Optimise only after correctness has been established.
8. Document the theory, implementation and numerical limitations.

## Code Style and Documentation

- Use descriptive variable and function names consistent with the
  mathematical notation where practical.
- Write modular, readable and maintainable scientific code.
- Document array dimensions, index conventions and operator
  representations.
- Explain non-trivial algorithms with references to the corresponding
  mathematical equations (and to `notes/` where the derivation lives).
- Use type annotations where they improve clarity.
- Prefer British English in documentation and academic writing.
- Keep comments scientifically meaningful rather than explaining
  obvious programming syntax.

## Repository Management

- Inspect the existing implementation before making modifications.
- Reuse existing functionality instead of duplicating algorithms.
- Keep changes focused on the requested task.
- Preserve reproducibility through explicit configurations,
  dependencies (`pyproject.toml`) and random seeds.
- Do not commit large numerical outputs, temporary files or trained
  models unless explicitly requested — `result/`, caches and virtual
  environments are covered by `.gitignore`.
- Do not commit, push or make destructive repository changes without
  explicit authorisation.

## Scientific Communication

- Provide rigorous mathematical explanations with LaTeX equations
  where appropriate.
- Explain the physical meaning alongside mathematical derivations.
- Clearly communicate uncertainties, limitations and unresolved issues.
- Distinguish proposed methods from established results.
- Use reliable primary literature when discussing existing methods.
- Prioritise concise but technically complete explanations.

## Core Development Philosophy

Physics first.
Correctness before optimisation.
Validation before generalisation.
Mathematical transparency before abstraction.
