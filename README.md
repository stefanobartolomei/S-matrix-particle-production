# Abstract
We study particle production induced by gravitational inhomogeneities via the S-matrix formalism of quantum field theory (QFT). Our approach combines perturbative QFT around Minkowski spacetime with linearized gravity and background field methods, treating metric perturbations as external sources.

Extending previous literature (see [arXiv:2502.12249](https://arxiv.org/abs/2502.12249), [arXiv:2606.28297](https://arxiv.org/abs/2606.28297)), we consider massive and massless fields of various spins. We derive Bogoliubov coefficients and particle-production kernel functions using flat space QFT techniques, establishing the perturbative relation between Bogoliubov coefficients and vacuum-to-two-particle amplitudes induced by metric perturbations. Symmetry considerations yield selection rules for Bogoliubov coefficients, that substantially simplify these calculations. 

Within this perturbative framework, we provide a general expression for the number of produced particles. For stochastic backgrounds of scalar, vector and tensor gravitational perturbations, this expression depends on their unequal-frequency power spectrum and the corresponding production kernels.

# Repository contents

This repository contains Mathematica notebooks for the analytical calculations and consistency check described above.


1. [spin-J field massless](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/c12301b25dfff4ec73973361742b949b1cfb508d/spin-J%20field%20massless) and [spin-J field massive](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/8acdf91326464d2430862e71bf16bd37e245e2bc/spin-J%20field%20massive)
   These folders contain calculations of Bogoliubov coefficients for massless and massive fields of various spins, exploiting their relation to the vacuum-to-two-particle amplitude. The notebooks also verify the selection rules and derive the production kernel functions for the gravitational sources, parametrized in Newtonian gauge.
2. [spin-J field TT](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/161b4b61c57ea44bdd4e307241075bd7db6a15fb/spin-J%20field%20TT)
    This folder contains an independent derivation of the production kernels using the effective field method, providing a cross-check of the amplitude-based calculations.
3. [Definitions and Properties](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/6fd7b764d17b08465dd9066c2459eebdf92e46fe/Definitions%20and%20properties)
   This folder provide the definitions and conventions for spinors, polarization vectors and polarization tensors, used throughout the discussion. It also includes consistency checks of these objects and the identities used in the derivations.

