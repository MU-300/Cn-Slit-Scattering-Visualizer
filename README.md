**[Japanese Version (日本語) README_ja.md](./README_ja.md)**

# Cn-Slit-Scattering-Visualizer

* **Author:** Moriaki Mizuno (`MU-300`)
* **Framework:** Principal Ideal Cosmology
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
* **Disclaimer (No Warranty):**

> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.

## Scope & Axiomatic Boundaries

> **Axiomatic Foundation:**  
> This repository operates strictly within the metric-free framework of **Principal Ideal Cosmology**, anchored by the dual Zero Seat ($P_1 + P_2 + 0 = 1 + 0$, $P_1 P_2 = 0$) and discrete cyclic frame rates $C_n$. See [Scope & Axiomatic Boundaries (0. Axiom of the Zero Seat)](https://github.com/MU-300/MU-300/blob/main/README.md) for full definitions.

### 1. Axiom of Dimensionlessness & Metric-Free Formulation
All algebraic operations in this framework—specifically cyclic frame-rate rotation ($C_n$) and orthogonal projection ($P_1 + P_2 = 1$, $P_1 P_2 = 0$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.

### 2. Post-Hoc Nature of Physical Scales
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.

### 3. Criteria for Structural & Topological Evaluation
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ($P_1$) condensation ratios, and root-system partitions.
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $P_2$ and discrete interference/cancellation patterns under $C_n$ sampling.
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.

---

A standalone HTML5 Canvas visualization repository based on **Principal Ideal Cosmology** that dynamically illustrates in a web browser how **single-slit scattering/diffraction** and **2-node CHSH / Bell inequality correlations** emerge under a **discrete cyclic frame rate (Cₙ)** and **orthogonal projection (P₁ + P₂ = 1)**.

## Interactive Visualization Tools

Each tool is a single self-contained HTML file with no external library dependencies and runs directly in PC or tablet browsers (with Japanese/English toggle).

| File Name | Structure | What You Can Explore |
| :--- | :--- | :--- |
| **`cn_single_slit_visualizer.html`** | **1-Node (Spatial)** | [▶ Open Live Visualizer](https://mu-300.github.io/Cn-Slit-Scattering-Visualizer/cn_single_slit_visualizer.html) — Dynamic accumulation simulation of single-slit scattering across C₈ → C₁₆ → C₆₄. Observe how discrete steps converge toward a smooth sinc²-type diffraction profile as n increases. |
| **`cn_chsh_bell_visualizer.html`** | **2-Node (Correlation)** | [▶ Open Live Visualizer](https://mu-300.github.io/Cn-Slit-Scattering-Visualizer/cn_chsh_bell_visualizer.html) — Synchronized plots of the correlation E(θ) and CHSH parameter S(θ), showing reference lines for the classical/1-node bound (**S = 2.0**) and the quantum bound (**S = 2√2 ≈ 2.828**) to visualize the violation region (S > 2) where phase coherence persists. |

> **Note on C₈ Steps:** The coarse steps and slight peak reductions shown at C₈ and C₁₆ are **not** claims that such steps are directly observable in standard laboratory experiments. Experimental apparatuses capture the smooth output corresponding to the high gear-ratio limit (C₆₄ and beyond). These tools illustrate **how finite discrete frames converge toward smooth continuous curves (sinc² and S = 2√2)**.

## Comparison with Conventional Wave Optics

| Criterion | Conventional Wave Optics / Diffraction Integral / FDTD | This Approach (Cₙ Discrete Frame & Orthogonal Projection) |
| :--- | :--- | :--- |
| **Core Premise** | Requires continuous spacetime and metrics (distance, wavelength λ, time step Δt) | **Metric-free.** Relies solely on discrete cyclic frame progression Cₙ (θₖ₊₁ = θₖ + δₖ) |
| **Computation** | Evaluates time evolution of wave equations or continuous diffraction integrals (e.g., Fourier transforms) | Accumulates and averages profiles modulated at each discrete phase φ (Phase-Averaged Profile) |
| **Spatial Position** | Subdivides space into fine fixed grids for numerical accuracy | Rounds screen positions onto the observation window at step width δ = 2π / n (discrete sampling) |
| **Increasing Resolution** | Reduces mesh spacing and time step Δt (increasing computational cost) | Increases cyclic order n (C₈ → C₁₆ → C₆₄) to converge toward the continuous limit (sinc²) |
| **Compute Load / Runtime** | High (typically requires specialized libraries or numerical environments) | Extremely lightweight (runs in real time as a single dependency-free HTML file) |
| **Primary Verification Focus** | Exact numerical agreement with continuous experimental curves | Visualizing finite-n step artifacts, moiré fluctuations, and convergence to the continuous limit |

> **Methodological Difference:** Rather than sweeping a continuous space and angle θ externally as in conventional theory and experiment, this repository visualizes how interference fringes and convergence toward S = 2√2 emerge solely from **discrete frame progression (θₖ₊₁ = θₖ + δₖ, δₖ = 2π / n)**.

## How Particle Scattering Is Simulated with Cₙ

Instead of integrating particle trajectories in continuous spacetime or solving wave equations, this simulator generates scattering and correlation patterns through four discrete steps:

1. **Cyclic Phase Progression (Cₙ):** One full phase cycle is divided into n discrete frames, advancing step by step via θₖ₊₁ = θₖ + δₖ with constant angular step δₖ = 2π / n (45.0° for C₈, 22.5° for C₁₆, and 5.625° for C₆₄).
2. **Step-Width Rounding (1-Node):** At each discrete phase φ, screen positions are rounded (discretely sampled) at intervals corresponding to the step width δ = 2π / n, computing the phase-modulated single-slit diffraction (sinc²-type) intensity distribution.
3. **Phase Averaging & Hit Accumulation:** As the simulator cycles through the n discrete frames, each frame's distribution is summed to update the **Phase-Averaged Profile** on the right in real time. Simultaneously, individual red dots (particle hits) are sampled from the instantaneous probability distribution and accumulated on the left canvas.
4. **2-Node CHSH Evaluation:** Similarly, the 2-node simulator replaces continuous angle sweeps with discrete Cₙ frame progression, evaluating correlations E(θ) and S(θ) against the S = 2.0 (1-node / classical bound) and S = 2√2 ≈ 2.828 (2-node / quantum bound) reference lines.

> **Determinism of Discrete Phase & the Role of "Randomness"**
> * **Physical / Conceptual Interpretation:** The upper non-metric cyclic structure (Cₙ) is strictly deterministic, but the timing at which the lower observation window (P₁) detects each individual particle is **asynchronous** with respect to that cycle. Thus, even though the overall profile (average distribution) is fixed, individual hit locations appear as probabilistic fluctuations.
> * **Implementation Detail:** **Pseudo-random numbers** are used solely to emulate this asynchronous sampling when plotting individual red dots (particle hits) on the left canvas. The **Phase-Averaged Profile** on the right and the E(θ) and S(θ) curves in the CHSH visualizer contain zero random elements.
> * **Why Distance L, Wavelength λ, and Slit Width a Are Excluded:** In physical experiments, metric parameters (source-to-slit distance L, slit width a, and wavelength λ) ultimately enter the diffraction pattern as dimensionless ratios (phase-shift widths). Because this is a metric-free model, these quantities are not tracked separately; they are absorbed into the **discrete frame step width δ = 2π / n and the observation-window rounding ratio**. Distance and wavelength represent scales introduced *post hoc* when a yardstick is applied on the projected side (P₁), and are not prerequisites of the scattering structure itself.

## Position of This Simulation in the Projection Descent

The single-slit scattering and CHSH/Bell correlations in this repository connect directly to the **E₈ → H₄ → D₄ → F₄** projection descent architecture and the **C₈ → C₆₄** gear-ratio (frame-resolution) perspective:

* **Upper Side (Pre-Projection / Parent Gear):** The coarse discrete gear work such as C₈ (45.0° per step) and the underlying skeletal symmetry (e.g., 600-cell H₄ rotation) before fine subdivision. At this stage, no macroscopic physical "phenomenon" has yet emerged.
* **Lower Side (Post-Projection / Observed World):** After orthogonal projection (P₁ + P₂ = 1) rounds off redundant degrees of freedom and high gear-ratio subdivision (C₆₄, 5.625° per step and beyond) is applied, the output emerges as the **smooth continuous curves observed in experiments (sinc² diffraction fringes and S = 2√2 correlations)**.
* **1-Node vs. 2-Node Boundary:** A single observation window (1-node / P₁ only) corresponds to single-slit diffraction on the spatial side and the classical bound **|S| ≤ 2** on the correlation side. When two observation windows share phase coherence under P₁ + P₂ = 1 (2-node), S enters the violation region (**2 < |S| ≤ 2√2**).

> **Key Distinction:** The transition from C₈ to C₆₄ does **not** represent a change in root-system diagram type (such as D₄ or G₂) or algebraic hierarchy. It represents a change in **frame resolution (gear ratio)** under the same orthogonal projection **P₁ + P₂ = 1**.

## Related Repositories

* **[MU-300](https://github.com/MU-300)** — Principal Ideal Cosmology Portal
* **[Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer)** — Metric-free observation vantage points (D₄ triality folding and G₂ double-hexagon cutout on the 600-cell H₄)
* **[Non-Metric-Bell-and-Double-Slit](https://github.com/MU-300/Non-Metric-Bell-and-Double-Slit)** — Theory and white-paper repository

## License

This repository is released under the **CC0 1.0 Universal** (Public Domain) license.

## Contact

For questions, feedback, or technical discussion regarding this repository, please use **GitHub Issues**. Personal email inquiries and individual support requests are not accepted.
