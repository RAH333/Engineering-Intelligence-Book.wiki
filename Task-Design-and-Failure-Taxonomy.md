# Task Design Pillars & Failure Mode Taxonomy

## 1. The `G1–G4` Hard-Task Skill Taxonomy
* **`G1` (Verification Trap):** Simplified textbook formulas mislead compared to faithful 3D physics (e.g., eccentric loading or torsional warping).
* **`G2` (Approach Limit):** Naive geometries cannot pass via simple thickness scaling; a superior structural cross-section (I-beam or hollow box) is required.
* **`G3` (Competing Tension):** Opposing physical limits (mass cap vs. deflection and modal frequency floors) conflict directly.
* **`G4` (Robustness):** The design must survive off-axis lateral loads (`±30%`) and orthotropic material properties rather than a single nominal load case.

## 2. Deterministic Grader Guardrails
* **Singularity Exclusion (`2.0 mm` Radius):** Exclude nodes within `2.0 mm` of rigid `*BOUNDARY` constraints when evaluating peak Von Mises stress to prevent artificial corner singularities from causing false failures.
* **Static Force Equilibrium:** Assert `|sum(R_i) + F_i| <= 0.01 * |F_i|` before trusting stress outputs.
* **No Prescription Hints:** Never mention ribs, fillets, wall thickness, or print orientation inside the functional task brief.

## 3. Four-Category Failure Mode Taxonomy (`E`, `I`, `C`, `S`)
When auditing failed AI trajectories, classify every root cause into one of four categories:
* **`E` — Engineering Failure by the AI:** Unit mismatches, applying isotropic strength to Z-axis FDM layer bending, false mesh convergence, or violated static equilibrium.
* **`I` — Instruction Problem:** Ambiguous prompt wording or undefined mass rules (CAD solid volume vs. partial slicer infill).
* **`C` — Checking Problem:** Grader accepts multi-solid `.step` files, omits deflection limits, or queries fragile hardcoded node IDs.
* **`S` — Software / Environment Failure:** Meshing engine inverted-element errors on valid geometry or container timeouts.
