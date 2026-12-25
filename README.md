# Mixing Elbow CFD: Effect of Mesh Adaption

CFD study of thermal mixing in a pipe elbow, where a fast hot jet from a small side inlet enters a slower cold main stream. Results are compared before and after mesh adaption.

## Key results

- The mass-weighted average outlet temperature is 296.23 K both before and after adaption.
- The local outlet profile changes by up to about 1.8 K.
- The mass imbalance before adaption is about 0.0004% of the outlet flow.

## Problem definition

![Dimensions and boundary conditions](results/images/problem-definition.png)

| Boundary | Diameter | Velocity | Temperature | Turbulence intensity |
|---|---|---|---|---|
| Cold inlet | 100 mm | 0.4 m/s | 20 °C (293.15 K) | 5% |
| Hot inlet | 25 mm | 1.2 m/s | 40 °C (313.15 K) | 5% |

## Geometry

![Mixing elbow geometry](results/images/geometry.png)

The geometry was prepared in Ansys SpaceClaim 2023 R1, with these named selections:

| Named selection | Role |
|---|---|
| `Cold-inlet` | Main inlet |
| `Hot-inlet` | Small side inlet |
| `Outlet` | Flow exit |
| `Wall-elbow`, `Wall-inlet` | Pipe walls |
| `SymetryXYplane` | Symmetry plane, so only half of the pipe is solved |

## Mesh and adaption

![Polyhedral mesh before adaption](results/images/mesh.png)

The initial mesh uses polyhedral cells with layered cells along the walls. It was then refined with a curvature-based cell register, giving 46,986 cells and 97,162 nodes.

## Solver setup

- Ansys Fluent 2023 R1, 3D, double precision, pressure-based
- Turbulence model: SST k-omega, with the energy equation
- Hybrid initialization
- Convergence monitored with residuals and the mass-weighted average outlet temperature

## Convergence

![Residual history](results/images/residuals.png)

The run converged at iteration 156. The jump near iteration 87 is where the mesh was adapted and the solution continued. The final continuity residual is 7.3e-4 and all others are below 5e-6.

![Average outlet temperature before adaption](results/images/outlet-average.png)

The average outlet temperature levels off well before the end of the first run.

## Conservation checks (before adaption)

| Boundary | Mass flow rate (kg/s, half model) |
|---|---|
| Cold inlet | 1.5538 |
| Hot inlet | 0.2828 |
| Outlet | -1.8366 |
| Net | -6.7e-6 |

Mixing the two inlet mass flows at their temperatures gives 296.23 K (assuming constant specific heat and adiabatic walls), which matches the simulated outlet average.

## Outlet temperature

![Outlet temperature profiles](results/images/outlet_temperature.png)

| Outlet profile (z = 0) | Before | After |
|---|---|---|
| Peak temperature (K) | 299.56 | 300.17 |
| Temperature at x = 0.2 m (K) | 297.80 | 299.64 |

The two profiles differ by up to about 1.8 K, at the x = 0.2 m end of the outlet. The local profile is therefore sensitive to mesh resolution, even though the average is not.

## Temperature contours

**Before adaption**

![Temperature before adaption](results/images/temperature-before.gif)

**After adaption**

![Temperature after adaption](results/images/temperature-after.gif)

The hot jet and the mixing layer look sharper after adaption.

**Final contours, before and after**

![Temperature before](results/images/temperature-before.png)

![Temperature after](results/images/temperature-after.png)

## Velocity field

**Before adaption**

![Velocity before adaption](results/images/velocity-before.gif)

**After adaption**

![Velocity after adaption](results/images/velocity-after.gif)

**Before adaption: contours and vectors**

![Velocity contour](results/images/velocity-before.png)

![Velocity vectors](results/images/velocity-vectors.png)

## Dynamic head

![Dynamic head from a custom field function](results/images/dynamic-head.png)

Plotted from a custom field function. The highest values are in the hot jet.

## Repository structure

```
data/      outlet temperature profiles exported from Fluent
results/   contour animations and plots
scripts/   Python script for the comparison plot
```

To regenerate the plot: `pip install matplotlib`, then `python scripts/plot_outlet_temperature.py`.

## Limitations

A single adaption step does not prove mesh independence. The minimum temperature after adaption (292.94 K) is also slightly below the cold inlet value, a small numerical undershoot. A further refinement, with little change in the outlet profile, would be needed to show it.

## Author

Dhia elhak Herch, engineering student at INSAT, Tunis
