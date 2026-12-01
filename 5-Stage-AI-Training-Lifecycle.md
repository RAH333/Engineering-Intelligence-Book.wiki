# The Five-Stage Lifecycle of Engineering AI Models

Training a frontier AI agent capable of executing CAD and Finite Element Analysis (FEA) workflows requires five sequential stages:

## 1. Self-Supervised Pre-Training
* **Objective:** Next-token prediction across trillions of tokens of physics textbooks, engineering standards, scientific literature, and open-source code (`Python`, `C++`, `OpenCASCADE`, `CalculiX`).
* **Limitation:** Builds domain vocabulary and formula recall, but cannot reliably execute multi-step simulation pipelines without verification feedback.

## 2. Supervised Fine-Tuning (SFT) & Trajectory Cloning
* **Objective:** Behavioral cloning on expert-authored multi-turn trajectories (`Plan -> CadQuery Script -> Gmsh Mesh -> CalculiX Deck -> Log Inspection -> Self-Repair`).
* **Data Source:** High-rigor synthetic and SME-verified rollouts demonstrating proper tool-calling syntax and error recovery.

## 3. Preference Alignment (RLHF & DPO)
* **Objective:** Instilling human engineering judgment by ranking candidate designs—preferring smooth stress-relieving fillets (`r >= 2.0 mm`) and quadratic elements over sharp re-entrant corners and coarse meshes.

## 4. Reinforcement Learning with Verifiable Rewards (RLVR)
* **Objective:** Training inside sandboxed Linux containers where an automated Python verification rubric grades final `.step` and `.dat` outputs deterministically (`Reward = 1` if all physical constraints pass, `0` otherwise).
* **Core Algorithms:**
  * **Group Relative Policy Optimization (GRPO):** Samples `G` parallel attempts per task, scores each via the Python grader, and normalizes rewards within the group (`A_i = (r_i - mean) / std`) without needing a separate neural critic network.
  * **Process Reward Models (PRMs):** Scores every intermediate step (unit check, manifold STEP export, zero inverted mesh elements, static equilibrium) to prevent lucky guesses.

## 5. Test-Time Compute Scaling & `pass@k` Evaluation
* **Inference Scaling:** Allocating extended reasoning tokens at test time for hand-calculation sanity checks and mesh convergence studies before submitting.
* **`pass@k` Diagnostics:**
  * **`pass@1`:** Measures production first-try reliability.
  * **`pass@8` / `pass@16`:** Measures latent capability ceiling; `pass@16 = 0%` on an audited task confirms a genuinely "model-breaking" benchmark.
