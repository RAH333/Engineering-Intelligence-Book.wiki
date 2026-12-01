# Open-Source Simulation Stack & Unit Contract

To eliminate licensing bottlenecks across thousands of parallel reinforcement learning containers, all pipelines in this book use 100% open-source software:

## 1. End-to-End Tool Pipeline
1. **Parametric CAD (`CadQuery` / `FreeCAD`):** Generates B-Rep solids and exports ISO-10303-21 `.step` files. Asserts `shape.isValid()` and `len(shape.Solids()) == 1`.
2. **3D Meshing (`Gmsh`):** Generates 10-node quadratic tetrahedral meshes (`C3D10`, `Mesh.ElementOrder = 2`) to eliminate shear locking in bending, tagging boundary faces via `Physical Surface` groups.
3. **FEA Solver (`CalculiX ccx`):** Solves static (`*STATIC`), modal (`*FREQUENCY`), and orthotropic (`*ELASTIC, TYPE=ENGINEERING CONSTANTS`) mechanics from `.inp` decks.
4. **Automated Grader (`Python`):** Parses `.step` volume and `.dat`/`.frd` stress/displacement tensors independently of the agent's text claims.

## 2. Mandatory `N–mm–MPa–tonne/mm³` Unit Contract
Because `.step` files export coordinates in **millimeters**, all CalculiX material and load cards must adhere strictly to this consistent unit system:

| Quantity | Consistent FEA Unit | Aluminum 6061-T6 Example | AISI 1045 Steel Example |
| :--- | :--- | :--- | :--- |
| **Length** | `mm` | `180.0 mm` | `180.0 mm` |
| **Force** | `N` | `150.0 N` | `2400.0 N` |
| **Elastic Modulus (`E`)** | `MPa` (`N/mm²`) | `69000.0` | `205000.0` |
| **Yield Strength (`σ_y`)** | `MPa` (`N/mm²`) | `276.0` | `530.0` |
| **Density (`ρ`)** | `tonne/mm³` | `2.70e-9` | `7.85e-9` |

> **Warning:** Entering `E` in Pascals (`69e9`) or density in `kg/m³` (`2700`) alongside millimeter geometry produces `10^6x` stiffness errors and `10^12x` mass errors.
