# Particle production from gravitational inhomogeneities via the S-Matrix formalism

## Abstract
We study particle production induced by gravitational inhomogeneities via the S-matrix formalism of quantum field theory (QFT). Our approach combines perturbative QFT around Minkowski spacetime with linearized gravity and background field methods, treating metric perturbations as external sources.

Extending previous literature (see [arXiv:2502.12249](https://arxiv.org/abs/2502.12249), [arXiv:2606.28297](https://arxiv.org/abs/2606.28297)), we consider massive and massless fields of various spins. We derive Bogoliubov coefficients and particle-production kernel functions using flat space QFT techniques, establishing the perturbative relation between Bogoliubov coefficients and vacuum-to-two-particle amplitudes induced by metric perturbations. Symmetry considerations yield selection rules for Bogoliubov coefficients, that substantially simplify these calculations. 

Within this perturbative framework, we provide a general expression for the number of produced particles. For stochastic backgrounds of scalar, vector and tensor gravitational perturbations, this expression depends on their unequal-frequency power spectrum and the corresponding production kernels.

## Repository contents

This repository contains Mathematica (tested with Mathematica 15) notebooks for the analytical calculations and consistency check described above.

- [spin-J field massless](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/c12301b25dfff4ec73973361742b949b1cfb508d/spin-J%20field%20massless) and [spin-J field massive](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/8acdf91326464d2430862e71bf16bd37e245e2bc/spin-J%20field%20massive)
  
  These folders contain calculations of Bogoliubov coefficients for massless and massive fields of various spins, exploiting their relation to the vacuum-to-two-particle amplitude. The notebooks also verify the selection rules and derive the production kernel functions for the gravitational sources, parametrized in Newtonian gauge.
  
- [spin-J field TT](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/161b4b61c57ea44bdd4e307241075bd7db6a15fb/spin-J%20field%20TT)
  
  This folder contains an independent derivation of the production kernels using the effective field method, providing a cross-check of the amplitude-based calculations.

- [Definitions and Properties](https://github.com/stefanobartolomei/arxiv-S-matrix-particle-production/tree/6fd7b764d17b08465dd9066c2459eebdf92e46fe/Definitions%20and%20properties)
  
  This folder provides the definitions and conventions for spinors, polarization vectors and polarization tensors, used throughout the discussion. It also includes consistency checks of these objects and the identities used in the derivations.

## References

### Particle production from gravitational inhomogeneities

- R. Garani, M. Redi, and A. Tesi,
  *Particle production from inhomogeneities: general metric perturbations*,
  JHEP **08** (2025) 037.
  [arXiv:2502.12249](https://arxiv.org/abs/2502.12249)

- J. Cespedes and E. Verdaguer,
  *Particle Production in Inhomogeneous Cosmologies*,
  Phys. Rev. D **41** (1990) 1022.
  [DOI](https://doi.org/10.1103/PhysRevD.41.1022)

- A. Campos and E. Verdaguer,
  *Production of spin 1/2 particles in inhomogeneous cosmologies*,
  Phys. Rev. D **45** (1992) 4428–4438.
  [DOI](https://doi.org/10.1103/PhysRevD.45.4428)

- M. Redi and A. Tesi,
  *Particle Production from Inhomogeneities: the off-shell side of gravitational waves*,
  (2026).
  [arXiv:2606.28297](https://arxiv.org/abs/2606.28297)

### Theoretical background

- M. E. Peskin and D. V. Schroeder,
  *An Introduction to Quantum Field Theory*,
  Addison-Wesley (1995).
  [DOI](https://doi.org/10.1201/9780429503559)
  
- N. D. Birrell and P. C. W. Davies,
  *Quantum Fields in Curved Space*,
  Cambridge University Press (1982).
  [DOI](https://doi.org/10.1017/CBO9780511622632)

- J. Schwinger,
  *On gauge invariance and vacuum polarization*,
  Phys. Rev. **82** (1951) 664–679.
  [DOI](https://doi.org/10.1103/PhysRev.82.664)

- P. B. Pal,
  *Dirac, Majorana and Weyl fermions*,
  Am. J. Phys. **79** (2011) 485–498.
  [arXiv:1006.1718](https://arxiv.org/abs/1006.1718)

### Software

- Wolfram Research, Inc., *Mathematica*, Version 15.0,
  Champaign, IL (2026).
  [Website](https://www.wolfram.com/mathematica/).
  
- V. Shtabovenko, R. Mertig, and F. Orellana,
  *FeynCalc 10: Do multiloop integrals dream of computer codes?*,
  Comput. Phys. Commun. **306** (2025) 109357.
  [arXiv:2312.14089](https://arxiv.org/abs/2312.14089)


## Citation

If you use the code, notebooks, or results provided in this repository
in your research, please cite this work as follows:

> S. Bartolomei, *Particle Production from Gravitational Inhomogeneities via the S-Matrix Formalism*,
> GitHub repository (2026).
> https://github.com/stefanobartolomei/S-matrix-particle-production

### BibTeX

```bibtex
@misc{Bartolomei2026Smatrix,
  author       = {Bartolomei, Stefano},
  title        = {Particle Production from Gravitational Inhomogeneities via the S-Matrix Formalism},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/stefanobartolomei/S-matrix-particle-production}
}
```
