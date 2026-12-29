# Eisenstein Matrix-Adic Solenoids, Non-Congruent Patterson Homometric Tiling Twins, Single-Radius Radial Unfolding, and the p-Independent Carry-Defect Commutator Law

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25768407.svg)](https://doi.org/10.5281/zenodo.25768407)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--2902--7856-A6CE39?logo=orcid)](https://orcid.org/0009-0003-2902-7856)
[![Paper License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey.svg)](LICENSE-PAPER.txt)
[![Code License: GPL v3](https://img.shields.io/badge/Code-GPLv3-blue.svg)](LICENSE)

**Author:** Ethan Louderback ([ORCID: 0009-0003-2902-7856](https://orcid.org/0009-0003-2902-7856))  
**Zenodo DOI:** [10.5281/zenodo.25768407](https://doi.org/10.5281/zenodo.25768407) ([Zenodo Record](https://zenodo.org/records/25768407))  
**MSC (2020):** Primary 37A44, 52C22, 42C40, 47B90; Secondary 11S80, 11R11, 20E08, 43A70, 46L05  
**Manuscript PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Parent Research Archive:** [`Elouderb/operator_theory` (`65939e6`)](https://github.com/Elouderb/operator_theory/tree/65939e6)

---

## Abstract

We establish a unified arithmetic, dynamical, geometric, and operator-theoretic framework linking expanding Eisenstein and matrix-adic solenoids, inverse geometry of self-affine digit tiles, S-integer loop pruning, projective-wheel time-reversal, and hybrid p-adic-Archimedean harmonic analysis. On the Eisenstein solenoid Sigma_beta (beta = 3 + omega, N(beta) = 7), we prove general C_6/C_4-DFT reconstruction laws from twisted loop counts and an exact gcd-Mobius orbit formula, classify a 20-entry norm-7 tile atlas, and construct primitive non-congruent Patterson homometric tiling twins D_A = {0, 1, 3, 6, 11, 12, 16} and D_B = {0, 1, 5, 10, 11, 13, 16} sharing all loop counts, diffraction moduli, and 56-neighbor boundary Hausdorff dimension 1.954984..., separated by |kappa_3| = 42 != 30.

We prove the *Universal Single-Radius Radial Patterson Unfolding Theorem*: for any single q in (0, infinity) \ {1} and finite nonempty D_1, D_2 subset Z_>=0, |P_D<sub>1</sub>(qe^itheta)|^2 = |P_D<sub>2</sub>(qe^itheta)|^2 <=> D_1 = D_2, alongside a sharp non-monic Blaschke counterexample, bispectrum extraction, and Rohlin collision-entropy conservation. On the two-prime solenoid X, we analyze the pure-rotation positive-entropy multiplier q = beta/beta&#772; (h_top = ln 7), prove homoclinic collapse, the Eisenstein LTE law, four expanding matrix-adic families, and dihedral projective-wheel time-reversal. Finally, via the Monna-Kozyrev unitary, we prove the exact *p-Independent Carry-Defect Commutator Law* (Hilbert-Schmidt norm sqrt(2(k + 1)), cycle r -> r + 2 mod (k + 1) for all p >= 2, k >= 2), complemented by hybrid unitary solenoids, SL_2 Weil reciprocity, and zero-ramification E_8/Lambda_24 adelic vacua.

---

## Repository Structure

```text
eisenstein-solenoids-patterson-twins-carry-commutators/
├── paper/             # Compiled PDF (paper/main.pdf) and complete LaTeX sources
├── verification/      # Deterministic Python verification scripts + run_all.py
├── lean/              # Backing Lean 4 / Mathlib modules (zero sorry, zero custom axioms)
├── LICENSE            # GNU GPL v3.0 (repository and verification scripts)
└── LICENSE-PAPER.txt  # CC-BY-4.0 (manuscript PDF and LaTeX source)
```

### Building the Paper from LaTeX

```bash
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Reproducing Computational Verification

All computer-assisted and numerical checks reported in the paper are reproduced
deterministically by the bundled standalone Python suites:

- `verification/verify_eisenstein_isospectral_tiles_neighbor_reconstruction_5d.py`
- `verification/verify_collision_free_unfolding_invertible_operator_collapse_5d.py`
- `verification/verify_two_prime_matrix_adic_solenoid_wheel_fusion_5d.py`
- `verification/verify_hybrid_padic_basebeta_adelic_hilbert_transforms_5d.py`

Run the full verification suite with:

```bash
python verification/run_all.py
```

(Requires Python 3.10+ with `mpmath`, `sympy`, and `numpy` as applicable.)

## Backing Lean 4 Modules

- `lean/Hyperops/Paper39EisensteinPattersonSolenoidHilbert5D.lean`

See [`lean/README.md`](lean/README.md) for instructions on building the complete
Lean 4 / Mathlib project at pinned commit `65939e6`.

---

## Licensing

- **Manuscript (`paper/main.pdf` and LaTeX sources):** Licensed under **CC-BY-4.0** (see [`LICENSE-PAPER.txt`](LICENSE-PAPER.txt)).
- **Companion Repository & Verification Code (`verification/`):** Licensed under **GNU GPL v3.0** (see [`LICENSE`](LICENSE)).
- **Lean 4 Modules (`lean/`):** Preserve upstream **Apache-2.0** headers for Mathlib4 compatibility (compatible with GPL-3.0).

---

## Citation

```bibtex
@misc{louderback2026_eisenstein_solenoids_patterson_twins_carry_commutators,
  author = {Louderback, Ethan},
  title  = {Eisenstein Matrix-Adic Solenoids, Non-Congruent Patterson Homometric Tiling Twins, Single-Radius Radial Unfolding, and the p-Independent Carry-Defect Commutator Law},
  year   = {2026},
  month  = {dec},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.25768407},
  url    = {https://github.com/Elouderb/eisenstein-solenoids-patterson-twins-carry-commutators},
  note   = {Zenodo Preprint (DOI: 10.5281/zenodo.25768407); ORCID: 0009-0003-2902-7856}
}
```
