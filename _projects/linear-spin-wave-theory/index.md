---
title: "spintoolkit"
description: "Open-source Python package for two-dimensional spin models: classical ordered states, linear and nonlinear spin-wave theory, and neutron and topological observables."
categories: [Projects]
icon: fas fa-wave-square
tags: ["Spin-Wave Theory", "Magnon Spectra", "Python"]
link: "https://github.com/sungmin-park-dev/Linear-Spin-Wave-Theory"
github_repo: "sungmin-park-dev/Linear-Spin-Wave-Theory"
permalink: /projects/linear-spin-wave-theory/
order: 1
status: in-progress
project_type: software
---

## Overview

`spintoolkit` (package name `spin-toolkit`, MIT license) is a semiclassical
toolkit for two-dimensional spin models. A Hamiltonian is written once as a
`SpinModel`; the package finds classical ordered states and computes linear
spin-wave theory and its observables from the same definition. It grew out of
the spin-wave part of the
[Spin Supersolid in Triangular Lattice](/projects/spin-wave-theory/) project
and is in alpha (0.2.0), installed from GitHub.

## What it does

- Classical states: energy minimization on magnetic supercells,
  Luttinger–Tisza, Monte Carlo, Landau–Lifshitz and Langevin dynamics.
- Linear spin-wave theory for commensurate states and single-Q spirals, with
  a stability check at continuous momenta.
- Interacting spin waves: ground-state energy and magnon energies to order
  1/S, decay rates, and the dynamical structure factor including the
  two-magnon continuum.
- Observables: band structures, magnetization curves, thermodynamics,
  unpolarized neutron intensity, Berry curvature, Chern numbers and the
  magnon thermal Hall effect.
- Exact diagonalization of small clusters, used to check the spin-wave
  results.

## Validation

The test suite compares against closed-form results, exact diagonalization
and an earlier implementation. For the spin-1/2 triangular-lattice Heisenberg
antiferromagnet it gives a ground-state energy of −0.5388 J per spin, the
spin-wave value of Chubukov, Sachdev and Senthil (1994).

## Links

- [Repository](https://github.com/sungmin-park-dev/Linear-Spin-Wave-Theory)
