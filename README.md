# EHK: A Metric–Torsion Model for Geometric Dark Energy (v1.0)
## An Einstein–Cartan Cosmological Framework with Hyperbolic Saturation Attractors

**Author:** Mohamed Nour Kayad\*¹  
¹*Ministry of National Education and Vocational Training (MENFOP), Djibouti*  
**Date:** July 27, 2026  
**ORCID:** 0009-0002-1443-7599  
**E-mail:** mnkr20232030@gmail.com  
**Keywords:** Metric–torsion coupling; Einstein–Cartan gravity; dark energy; de Sitter attractor; cosmological saturation.  

---

## Abstract
This repository hosts the foundational analytical implementation of the **EHK geometrical cosmological framework**. In this setting, late-time cosmic acceleration naturally emerges from a dynamically coupled metric–torsion sector rather than an exogenous fluid. Spacetime torsion provides a regularizing relaxation channel that absorbs local geometric stress, while the metric sector drives the global background expansion.

By formulating an Einstein–Cartan-inspired action, we derive the generalized field equations and the modified Friedmann system. We state and prove three formal mathematical propositions establishing the strict boundedness of the Hubble rate, the global asymptotic stability of a de Sitter–like attractor, and the hyperbolic saturation of the effective dark-energy density.

---

## 1. Action Principles & Modified Friedmann Equations

The total effective geometry is governed by the minimal uncoupled action:
$$S_{\text{EHK}} = \int_{\mathcal{M}} d^4x \sqrt{-g} \left[ \frac{1}{2\kappa}\left(R + Q(T)\right) - \rho_{\text{kayad}}(a) \right]$$

Where $R$ is the torsionful Ricci scalar, $Q(T)$ represents the quadratic invariant built from the irreducible components of the torsion tensor, $\rho_{\text{kayad}}(a)$ is the geometric dark-energy density, and $\kappa = 8\pi G/c^4$. Metric and torsion variations yield respectively the generalized field transformations and the algebraic Cartan-type relations:
$$G_{\mu\nu}(g, T) = \kappa T^{\text{eff}}_{\mu\nu}, \quad C^\lambda_{\mu\nu} = \kappa \Sigma^\lambda_{\mu\nu}$$

On a spatially flat FLRW manifold, the system reduces to the modified background Friedmann pair:
$$H^2 = \frac{\kappa}{3}\rho_{\text{eff}} - \frac{k}{a^2}, \quad \dot{H} = -\frac{\kappa}{2}\left(\rho_{\text{eff}} + p_{\text{eff}}\right) + \mathcal{F}(\phi, \dot{\phi})$$

Where $\phi$ tracks the scalar torsion amplitude, $\mathcal{F}(\phi, \dot{\phi})$ collects the non-linear torsional feedback corrections to the acceleration equation, and the total energy budget expands as $\rho_{\text{eff}} = \rho_m + \rho_r + \rho_{\text{tor}} + \rho_{\text{kayad}}$.

---

## 2. Core Analytical Propositions & Proofs

### Proposition 1 (Boundedness of the Hubble Rate)
*If the torsion contribution $\rho_{\text{tor}}(t)$ is bounded and the geometric density $\rho_{\text{kayad}}(a)$ remains regular $\forall a > 0$, then the Hubble rate $H(t)$ remains strictly bounded across the entire cosmological history.*  
*Proof.* Standard energy conservation guarantees that $\rho_m$ and $\rho_r$ remain finite for finite values of the scale factor $a$. Since $\rho_{\text{tor}}$ is bounded and $\rho_{\text{kayad}}$ is regular by hypothesis, the total effective density $\rho_{\text{eff}}$ is bounded from above. The Friedmann equation implies that $H^2$ cannot diverge unless a metric singularity arises, which is forbidden by the structural smoothness of the ansatz.

### Proposition 2 (Asymptotic de Sitter Attractor)
*If the torsional feedback enters the acceleration equation as a negative feedback loop such that $\mathcal{F}(\phi, \dot{\phi}) \rightarrow 0$ as $t \rightarrow \infty$, then the EHK system possesses a stable de Sitter–like attractor.*  
*Proof.* In the asymptotic future limit ($t \rightarrow \infty$), matter and radiation fields redshift away ($\rho_m, \rho_r \rightarrow 0$) while the torsion sector saturates ($\dot{\rho}_{\text{tor}} \rightarrow 0$). Under the vanishing feedback hypothesis ($\mathcal{F} \rightarrow 0$), the acceleration equation forces $\dot{H} \rightarrow 0$. The Hubble rate converges to a stable positive constant $H(t) \rightarrow H_\infty = \sqrt{\frac{\kappa}{3}\rho^{\infty}_{\text{eff}}}$, driving an exponential expansion phase $a(t) \sim \exp(H_\infty t)$.

### Proposition 3 (Hyperbolic Monotone Saturation)
*If $\rho_{\text{kayad}}(a)$ saturates via a hyperbolic monotone profile, the model smoothly interpolates between a transient early-time power-law phase and a stable late-time de Sitter vacuum phase.*  
*Proof.* Consider the bounded monotone ansatz parameterized by $\rho_0, \alpha, \beta > 0$:
$$\rho_{\text{kayad}}(a) = \rho_0 \tanh\left(\alpha a^\beta\right)$$
In the early-universe limit where $a \ll (1/\alpha)^{1/\beta}$, the density reduces to a power-law drift $\rho_{\text{kayad}}(a) \sim \rho_0 \alpha a^\beta$, generating a transient dynamical regime. In the late-universe limit where $a \rightarrow \infty$, the profile saturates asymptotically $\rho_{\text{kayad}}(a) \rightarrow \rho_0$, locking the system into the stable de Sitter attractor validated by Proposition 2.

---

## 3. Structural Synthesis

| Analytical Element | Physical Function in the Architecture | Epistemic Model Status |
| :--- | :--- | :--- |
| **Metric Sector ($g_{\mu\nu}$)** | Organizes and enforces global geometric coherence | Dynamic variable of the background |
| **Torsion Sector ($T^\lambda_{\mu\nu}$)** | Acts as a relaxation channel regulating stress | Bounded algebraic source current |
| **Feedback $\mathcal{F}(\phi, \dot{\phi})$** | Self-regulates and caps the expansion rate | Bounded negative feedback attractor |
| **Density $\rho_{\text{kayad}}(a)$** | Emerges as a stable geometric residue | Bounded monotone hyperbolic profile |

---

## References
1. A. N. Ivanov and M. Wellenzohn, *Einstein–Cartan gravity with torsion field serving as origin for the cosmological constant or dark energy density*, Astrophys. J., 829(1), 47 (2016).
2. S. B. Medina, M. Nowakowski, and D. Batic, *Einstein–Cartan cosmologies*, arXiv:1812.04589 (2018).
3. A. M. Vicente, J. F. Jesus, and S. H. Pereira, *Kinematic reconstruction of torsion as dark energy in Friedmann cosmology*, arXiv:2402.00844 (2024).
4. M. Nour Kayad, *EHK: A Metric–Torsion Model for Geometric Dark Energy*, Core Einstein-Cartan Tract (2026).
