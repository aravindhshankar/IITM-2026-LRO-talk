# Nahum, arXiv:2506.21540 — facts for the talk

A. Nahum, "Continuous symmetry breaking in 1D spin chains and 1+1D field theory",
arXiv:2506.21540 (v2, 11 Nov 2026). PDF in project root (gitignored); full text extracted to
`notes/papers/nahum_2506.21540.txt`. Equation numbers are the paper's.
Cite on slides as: {\tiny\color{citegray} A.~Nahum, arXiv:2506.21540 (2025)}. Cite at least 3
times in the talk (user, 2026-12-08).

## Claim (abstract, Sec. I)
- 1D spin chains can break easy-plane U(1) (true LRO of (Sx,Sy)) at the transition between two
  QLRO phases, reached by tuning ONE parameter in a Hamiltonian with XXZ symmetry. Equivalently:
  bosons with particle-hole symmetry, an LRO transition point between two QLRO superfluids.
- Mechanism: start from the continuum theory of the isotropic Heisenberg FM, add generic
  easy-plane perturbations; RG flow to a critical point where LRO in (Sx,Sy) is enabled by
  coexisting critical fluctuations of Sz.
- Why the lore fails: Berry phases. They prevent the 1+1D system from mapping to a classical 2D
  spin model. Goldstone mode stays interacting even in the IR.
- Lore sources: quantum–classical correspondence + Hohenberg–Mermin–Wagner [1–9]; theorems based
  on the uncertainty principle forbid SSB in 1D ground states IF the conserved charge has a finite
  susceptibility (Pitaevskii–Stringari 1991, Shastry 1992, Momoi 1996); they prove no LRO in the
  Heisenberg AFM chain (Shastry). They don't apply here: the susceptibility is not finite.
- Known exceptions: isotropic Heisenberg FM (order parameter Σ S_i commutes with H, polarized
  ground states, no quantum fluctuations: "usually set aside as a special case", but Nahum uses it
  as the starting point). Frustration-free chains (Watanabe, Katsura, Lee PRL 133, 176001 (2024);
  Ogunnaike, Feldmeier, Lee PRL 131, 220403 (2023)): infinite fine-tuning, large GS degeneracy.
  Random-sign Heisenberg chain breaks SO(3) (Fava, Jacobsen, Nahum PNAS 121, e2401292121 (2024)).

## Berry phase, coherent-state path integral (Sec. II, App. A)
- Ref for the path integral: A. Auerbach, Interacting Electrons and Quantum Magnetism (Springer,
  1994) [Nahum cites the 2012 reprint]; Berry phases in Euclidean Lagrangians: E. Fradkin, Field
  Theories of Condensed Matter Physics (CUP, 2013).
- Insert resolutions of identity of spin coherent states |n⟩ in Tr e^{−βH} (App. A).
  Lattice: S = ∫dt Σ_j [ −iS(1−ψ_j) ∂_t θ_j − J S² n_j·n_{j+1} ]   (A1)
  n = (√(1−ψ²) cosθ, √(1−ψ²) sinθ, ψ), ψ = S^z/S.
  Continuum (Eq. 2): S = ∫dt dx [ −iS(1−ψ)∂_t θ − (JS²/2)(∇n)² ].
- The Berry term has a SINGLE time derivative and is imaginary: the key difference from
  Lorentz-invariant theories; it makes ψ (∝ S^z) canonically conjugate to θ.
- Quadratic expansion about an easy-plane ground state (ψ=0), D = JS (Eq. 3 / A7):
  S_G = S ∫dx dt [ iψ ∂_tθ + (D/2)((∇θ)² + (∇ψ)²) ]
  θ, ψ together = one "type-B" Goldstone mode (Watanabe, Annu. Rev. CMP 11, 169 (2020)).
  Coefficients exact for any S (spin-wave theory exact for the FM, Takahashi PRL 58, 168 (1987)).
- Propagator (App. A): ⟨θθ⟩(k,ω) = D k² / (ω² + D² k⁴) → integrating over ω and k: local
  fluctuations ⟨θ²⟩ FINITE, no IR divergence ⇒ LRO. Contrast Lorentz-invariant
  (∂_tθ)² + (∇θ)² → log divergence.
- z > 1 alone is NOT enough (Sec. VI): L = θ̇² + (∇²θ)² has z = 2 but no LRO (θ even floppier
  than z = 1). The Berry phase is essential.
- Total-derivative term −i2πS Σ_x m_x (A4) only affects the zero mode / vortex fugacity; vortices
  RG-irrelevant. FM needed so Berry phases don't cancel (AFM would not be a useful start, Sec. VI).

## Perturbing the isotropic ferromagnet (Sec. II, Fig. 1)
- H = −J Σ S_i·S_{i+1} + λ H′   (1), H′ breaks SO(3) → easy-plane O(2) = U(1) ⋊ Z2
  (π rotations reversing S^z), plus translation, reflection, time reversal.
- Induced potential V(ψ²) = λ⟨n|H′|n⟩/L ; illustrative V = λ2 ψ² + λ4 ψ⁴ + λ6 ψ⁶   (4).
- Fig. 1 (mean-field phase diagram, axes λ2/λ6 and λ4/λ6): three phases: QLRO; QLRO & ⟨S^z⟩≠0;
  ⟨S^z⟩≠0. Focus: the continuous transition at λ4 > 0, λ2 → 0 (blue vertical line), the
  "Q–QL transition", between θ-QLRO and θ-QLRO + ψ-LRO. (S^z) U(1) LRO on this line and at origin.
- Away from the line ψ is massive; integrating it out gives (∂_tθ)² → Lorentz invariant → QLRO.

## Critical theory (Sec. III)
- L′ = iψ ∂_tθ + ½(∇θ)² + ½(∇ψ)² + λ2 ψ² + λ4 ψ⁴   (6); transition at renormalized λ2 = 0.
- ψ = ∇h, integrate θ out → Lifshitz-like single-field theory (U(1) order parameter no longer
  explicit):  L″_crit = ½(∂_t h)² + ½(∇²h)² + λ4 (∇h)⁴   (7).
- Lifshitz refs [22–28]: Grinstein PRB 23, 4615 (1981); Fradkin, Huse, Moessner, Oganesyan,
  Sondhi PRB 69, 224415 (2004); Bervillier PLA 331, 110 (2004); Radzihovsky PRA 84, 023611 (2011);
  Hsu & Fradkin PRB 87, 235106 (2013); K. Yang PRL 93, 066401 (2004) (Ising transition of
  itinerant fermions via bosonization, same Lagrangian, U(1) connection not made); Kozii, Ruhman,
  Fu, Radzihovsky PRB 96, 094419 (2017).
- λ4 relevant at the Gaussian fixed point (Gaussian: Δθ = Δψ = 1/2, z = 2). Proposal: flow to
  an interacting fixed point; LRO in θ coexists with nontrivial fluctuations.
- First term of (7) not renormalized (Hohenberg–Halperin RMP 49, 435 (1977); Wiese RPP 85,
  086502 (2022)) ⇒ Δψ = (3−z)/2, Δθ = 1 − Δψ. LRO stable if Δθ > 0 at the fixed point:
  vortices irrelevant, ⟨δθ²⟩ finite.
- Evidence: ε = 2−d expansion (Eq. 8: ∂λ2 = (2 − λ4/3)λ2, ∂λ4 = ελ4 − λ4²), y2 = 2 − ε/3,
  corrections to z start at O(ε²); large N (Eq. 9, N coupled Heisenberg chains): Δ = 1/2, z = 2,
  y2 = 1. Simulations needed (→ Chepiga & Essler; our paper).
- Finite size: unique ground state + tower of states with E ∝ L^{−w}, w = 2z−1 heuristically
  (Anderson tower analogue).

## Multicritical points and lattice models (Sec. IV)
- Tune λ2 = λ4 = 0: leading interaction λ6 marginally irrelevant → Gaussian theory (3) → LRO
  simply. Unique GS with ⟨S^z⟩=0 (not equivalent to isotropic point: dangerously irrelevant).
- Spin-1 chain (Eq. 10), S ≥ 1:
  H = −J Σ S_i·S_{i+1} + g1 Σ (S^z_i)² + g2 Σ (S^z_i)²(S^z_{i+1})²
  varying g1, g2 tunes λ2(g1,g2), λ4(g1,g2) → access the continuous Q–QL transition at λ4 > 0.
  At (g1,g2) = (0,0) V vanishes identically (isotropic point); phase diagram = Fig. 1 with λ6 → 0.
- Simpler alternative (footnote 18, Eq. 11): spin-1 XXZ with on-site anisotropy,
  H = −J Σ(SxSx + SySy + Δ SzSz) + g1 Σ (S^z)²; less clear (bare V quadratic).
- Numerical evidence in a spin-1 chain: N. Chepiga, F. Essler, arXiv:2609.31319 (2026).

## Less symmetry (Sec. V)
- U(1) with T: no new relevant couplings. Drop T: (∇ψ)(∇θ) redundant. Only U(1): odd powers of
  ψ; with two tuned parameters: critical END POINT of a first-order line inside the QLRO phase
  (liquid–gas analogue), relevant to bosons without particle-hole symmetry.

## Other
- Bosons: S^z ↔ density; FM side = phase separation into high/low density (predicted, seen in
  our Fig. S7). Cold atoms suggested.
- Footnote 21: mechanism could give 1D superconductivity in fermionic Hamiltonians (→ our paper).

## Radzihovsky citation for the talk (user, 2026-12-08)
Gaussian (mean-field) Lifshitz theory with U(1) LRO: L. Radzihovsky, A. Kuklov, N. Prokof'ev,
B. Svistunov, "Superfluid edge dislocation: transverse quantum fluid", PRL 131, 196001 (2023)
(ref. [19] of our paper: "The Gaussian limit of Eq. (1) also describes the transverse quantum
fluid of an ideal superfluid edge dislocation, where continuous climb symmetry forbids local
density interactions and permits U(1) LRO").

## Numerics on lattice models (read 2026-12-10, PDFs fetched from arXiv into the job tmp dir)
- Chepiga & Essler, arXiv:2609.31319 (SciPost submission): spin-1 chain (their Eq. 8, = Nahum Eq. 10)
  H = −J Σ S_j·S_{j+1} + g1 Σ (S^z_j)² + g2 Σ (S^z_j)²(S^z_{j+1})². DMRG phase diagram (Fig. 2): unmagnetized LL /
  magnetized LL / saturated FM; Nahum transition at g1c(g2). β ≈ 0.29 (ε: 0.28); K diverges from both sides;
  z_eff from finite-size gaps crosses at z ≈ 2 (Fig. 15b, g2 = 0.4; Fig. 16, g2 = 1); disagree with FCZ z = 1.51.
  Quote ε results (their Eq. 6–7, from FCZ): z = 2 − 2ε²/243 ≈ 1.99177, ν ≈ 0.558.
- Flores-Calderón & Zündel, arXiv:2511.09097: same spin-1 model (J = 1, g2 = 1), iDMRG: gc = −0.826 ± 0.005,
  β = 0.30; Fig. 1d: |⟨S^x_iS^x_0 + S^y_iS^y_0⟩| vs i at gc, χ = 100, saturates at ≈ 0.945: LRO
  (cropped: talk/figures/fcz_fig1d_xy.png). Two-loop ε expansion. Their dynamical estimate z = 1.50 ± 0.04, η = 1.04.
- Shimomura & Kawabata, arXiv:2610.06682: spin-1 (Eq. 21, J = g2 = 1) and spin-1/2 with four-site interaction
  (Eq. 22) H_{1/2} = −J Σ S_i·S_{i+1} + g1 Σ S^z_iS^z_{i+1} + g4 Σ S^z_iS^z_{i+1}S^z_{i+2}S^z_{i+3} (J = g4 = 1, tune g1;
  g1c = 0.3826). ν = 0.60 ± 0.02; z = 1.986 ± 0.005 (neutral gap), 1.955 ± 0.021 (longitudinal correlations); z < 2
  rules out frustration-free realizations. Fig. 6a: m⊥²(L) vs 1/L for spin-1/2 extrapolates to 0.212 ≠ 0
  (cropped: talk/figures/sk_fig6a_mperp.png).
