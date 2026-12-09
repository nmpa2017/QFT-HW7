# HW7 Quest Log — COMPLETE

Due: Wed 9 Dec, 13:00

## Missions

- [x] **M1 — The photon's missing polarization**
  - Completed: transversality, normalization, and completeness relation.
  - Derived the longitudinal polarization expansion to first order in \(m\).
  - Derived the condition \(M^\mu p_\mu=0\).
  - Explained why this condition is required for a massless photon with only two physical states.

- [x] **M2 — An electron in motion**
  - Chosen parameters: \(k=2,\ \theta=30^\circ\).
  - Constructed \(p\cdot\sigma\) and \(p\cdot\bar\sigma\).
  - Constructed both spinors \(u_1\) and \(u_2\).
  - Verified the matrix square roots using `Simplify`.
  - Constructed Dirac adjoints.
  - Verified the Dirac equation for both spinors.
  - Verified covariant normalization: \(\bar u_1u_1=\bar u_2u_2=2m\).
  - Verified the spin sum: \(\sum_s u_s(p)\bar u_s(p)=\gamma^\mu p_\mu+m\).
  - Compared the photon polarization sum with the electron spin sum.

- [x] **M3 — The current test**
  - Identified coupling (a), the QED vertex, as the coupling satisfying the photon rule.
  - Computed \(q_\mu J^\mu\) for both candidate couplings and all four spin combinations in Mathematica.
  - Verified current conservation for coupling (a).
  - Proved current conservation by hand using the Dirac equation and its adjoint.
  - Verified gauge invariance of coupling (a).
  - Demonstrated that coupling (b) is not gauge invariant.
  - Explained the connection between current conservation, gauge invariance, and the two physical photon polarizations.

- [x] **M4 — Boss: Why \(g=2\)**
  - Predicted the Dirac value of the electron's gyromagnetic factor.
  - Verified the gamma-matrix identity in Mathematica:
    \[
    \gamma^\mu\gamma^\nu=g^{\mu\nu}-i\sigma^{\mu\nu}.
    \]
  - Derived the covariant-derivative commutator:
    \[
    [D_\mu,D_\nu]=-ieF_{\mu\nu}.
    \]
  - Derived the second-order Dirac equation:
    \[
    \left(D^2+m^2-\frac e2\sigma^{\mu\nu}F_{\mu\nu}\right)\psi=0.
    \]
  - Constructed the electromagnetic field-strength tensor with both indices lowered in Mathematica.
  - Verified the magnetic-field contraction:
    \[
    \frac12\sigma^{\mu\nu}F_{\mu\nu}=-B\Sigma_3.
    \]
  - Took the non-relativistic limit and obtained the spin-dependent magnetic interaction, yielding \(g=2\) for the electron.
  - Expanded the kinetic term in the symmetric gauge and verified that the orbital contribution gives \(g_L=1\).
  - Calculated the mass dimension of the Pauli interaction and established that it is a dimension-5, non-renormalizable operator.
  - Explained why gauge invariance alone does not determine \(g=2\), and why minimal coupling in the simplest renormalizable Dirac theory predicts it.

## XP

105 XP | Level 3 (5/40 toward Level 4)

## Badges

- [x] Mission 2: Electron in motion
- [x] Dirac equation verified
- [x] Spin sum verified
- [x] Mission 3: The current test
- [x] Current conservation verified
- [x] Gauge invariance verified
- [x] Mission 4: Why \(g=2\)
- [x] Gamma-matrix identity verified
- [x] Second-order Dirac equation derived
- [x] Magnetic-field contraction verified
- [x] Spin gyromagnetic factor derived
- [x] Orbital gyromagnetic factor derived
- [x] Pauli interaction dimension analyzed
- [x] Final conceptual explanation completed

## Open question

How does the Dirac adjoint ensure that the spinor bilinear is Lorentz invariant?

## Final Status

**All four missions completed. HW7 finished.**
