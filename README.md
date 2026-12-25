# cfd-mixing-elbow
CFD study of thermal mixing in a pipe elbow, where a fast hot jet from a small side inlet enters a slower cold main stream. Results are compared before and after mesh adaption.

**Key results**

# Mixing Elbow CFD: Effect of Mesh Adaption

CFD study of thermal mixing in a pipe elbow using **Ansys Fluent 2023 R1**, comparing temperature, velocity, and conservation metrics before and after curvature-based mesh adaption.

**Author:** Dhia elhak Herch — Engineering student (IMI), INSAT, Tunis

## Key Results

- **Mass-weighted average outlet temperature:** `296.23 K` both before and after mesh adaption (matching the theoretical adiabatic mixing value from inlet mass flows).
- **Local outlet profile sensitivity:** Up to `~1.8 K` difference at the `x = 0.2 m` end of the `z = 0` outlet profile (`297.80 K` before vs. `299.64 K` after).
- **Peak outlet temperature (`z = 0`):** `299.56 K` before adaption vs. `300.17 K` after adaption.
- **Mass imbalance (before adaption):** `~0.0004%` of the outlet flow (`-6.7e-6 kg/s` net on a half-model outlet of `-1.8366 kg/s`).

## Problem Definition

### Geometry & Named Selections

Prepared in **Ansys SpaceClaim 2023 R1** with symmetry across the `XY` plane (half-model solved):

| Named Selection | Role |
| :--- | :--- |
| `Cold-inlet` | Main inlet |
| `Hot-inlet` | Small side inlet |
| `Outlet` | Flow exit |
| `Wall-elbow`, `Wall-inlet` | Pipe walls |
| `SymetryXYplane` | Symmetry plane |

### Boundary Conditions

| Boundary | Diameter | Velocity | Temperature | Turbulence Intensity |
| :--- | :--- | :--- | :--- | :--- |
| Cold inlet | `100 mm` | `0.4 m/s` | `20 °C` (`293.15 K`) | `5%` |
| Hot inlet | `25 mm` | `1.2 m/s` | `40 °C` (`313.15 K`) | `5%` |

## Mesh & Adaption

- **Initial mesh:** Polyhedral cells with prism/inflation layers along the walls, refined with a curvature-based cell register (**46,986 cells**, **97,162 nodes**).
- **Adaption effect:** Sharpens the hot jet and mixing layer in the contours and shifts local profile values without altering the bulk mass-weighted outlet average.

## Solver Setup

- **Solver:** Ansys Fluent 2023 R1, 3D, double precision, pressure-based
- **Physics:** Energy equation + **SST k-omega** turbulence model
- **Initialization:** Hybrid initialization
- **Convergence:** Converged at iteration **156** (mesh adaption jump near iteration **87**). Final continuity residual: `7.3e-4`; all other residuals `< 5e-6`.

### Conservation Checks (Before Adaption, Half Model)

| Boundary | Mass Flow Rate (`kg/s`) |
| :--- | :--- |
| Cold inlet | `1.5538` |
| Hot inlet | `0.2828` |
| Outlet | `-1.8366` |
| Net | `-6.7e-6` |

## Post-Processing & Visuals

- **Temperature contours & comparison:** Before vs. after adaption (sharper mixing layer after adaption).
- **Velocity field:** Contours and vectors before/after adaption.
- **Dynamic head:** Plotted from a custom field function in Fluent (highest values inside the hot jet).

## Repository Structure

```text
data/      # Outlet temperature profiles exported from Fluent
results/   # Contour animations and plots
scripts/   # Python script for the comparison plot
