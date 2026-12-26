# Mixing Elbow CFD: Effect of Mesh Adaption

CFD study of thermal mixing in a pipe elbow, where a fast hot jet from a small side inlet enters a slower cold main stream. Results are compared before and after mesh adaption.

The files were created with Ansys Fluent 2023 R1.

## Key results

- The mass-weighted average outlet temperature is 296.23 K both before and after adaption.
- The local outlet profile changes by up to about 1.8 K.
- The mass imbalance before adaption is about 0.0004% of the outlet flow.

## Problem definition

![Dimensions and boundary conditions](Data/Dimensions.png)

| Boundary | Diameter | Velocity | Temperature | Turbulence intensity |
|---|---|---|---|---|
| Cold inlet | 100 mm | 0.4 m/s | 20 °C (293.15 K) | 5% |
| Hot inlet | 25 mm | 1.2 m/s | 40 °C (313.15 K) | 5% |

## Fluid and assumptions
|Fluid| liquid water with constant properties (density 998.2 kg/m³, viscosity 1.003×10⁻³ Pa·s)|
|---|---|
|Reynolds number at the inlets| about 40,000 (cold) and 30,000 (hot)|

- ## Gravity and buoyancy   neglected -
- ## Adiabatic walls - 

## Geometry

![Mixing elbow geometry](Data/CAD.png)

The geometry was prepared in Ansys SpaceClaim 2023 R1, with these named selections:

| Named selection | Role |
|---|---|
| `Cold-inlet` | Main inlet |
| `Hot-inlet` | Small side inlet |
| `Outlet` | Flow exit |
| `Wall-elbow`, `Wall-inlet` | Pipe walls |
| `SymetryXYplane` | Symmetry plane, so only half of the pipe is solved |

## Mesh and adaption

![Polyhedral mesh before adaption](Data/Meshing.png)

The initial mesh uses polyhedral cells with layered cells along the walls. It was then refined with a curvature-based cell register, giving 46,986 cells and 97,162 nodes.

## Solver setup

- Ansys Fluent 2023 R1, 3D, double precision, pressure-based
- Turbulence model: SST k-omega, with the energy equation
- Hybrid initialization
- Convergence monitored with residuals and the mass-weighted average outlet temperature

## Convergence

![Residual history](Results/Residualhistory.png)

The run converged at iteration 156. The jump near iteration 87 is where the mesh was adapted and the solution continued. The final continuity residual is 7.3e-4 and all others are below 5e-6.

![Average outlet temperature before adaption](Results/plot-before.png)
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

![Outlet temperature profiles](Results/Plots-comparison.png)

| Outlet profile (z = 0) | Before | After |
|---|---|---|
| Peak temperature (K) | 299.56 | 300.17 |
| Temperature at x = 0.2 m (K) | 297.80 | 299.64 |

The two profiles differ by up to about 1.8 K, at the x = 0.2 m end of the outlet. The local profile is therefore sensitive to mesh resolution, even though the average is not.

## Temperature contours
| Before mesh adaptation | After mesh adaptation |
| :---: | :---: |
| ![Temperature before adaption](Results/Simulation_Animations/temperature_before-adaption.gif) |![Temperature after adaption](Results/Simulation_Animations/temperature_After_Adaption.gif) |
| ![Temperature before](Results/Temp-before.png) | ![Temperature after](Results/temp-after.png) |

The hot jet and the mixing layer look sharper after adaption.

## Velocity field
| Before mesh adaptation | After mesh adaptation |
| :---: | :---: |
| ![Velocity before adaption](Results/Simulation_Animations/velocity-before_adaption.gif) | ![Velocity after adaption](./Results/Simulation_Animations/velocity-after_adaption.gif) |
| ![Velocity contour](Results/Velocity-before.png) ![Velocity vectors](Results/Velocity-vectors.png) | ![Velocity contour](Results/velocity-after.png) |

## Dynamic head

Plotted from a custom field function ($\frac{1}{2}\rho V^2$). The highest values are localized in the hot jet, highlighting shear layers, mixing intensity, and mesh-adaptation gains.

| Before mesh adaptation | After mesh adaptation |
| :---: | :---: |
| ![Dynamic head before mesh adaptation](Results/Dynamic-head-before.png) | ![Dynamic head after mesh adaptation](Results/dynamic-head-after.png) |

- **Before adaptation:** coarser resolution in the mixing zone, with more diffused velocity/momentum gradients.
- **After adaptation:** sharper capture of the jet core, shear boundaries, and downstream recirculation losses.

## Repository structure

```
data/      outlet temperature profiles exported from Fluent
results/   contour animations and plots
```


## Limitations

A single adaption step does not prove mesh independence. The minimum temperature after adaption (292.94 K) is also slightly below the cold inlet value, a small numerical undershoot. A further refinement, with little change in the outlet profile, would be needed to show it.

## Author

Dhia elhak Herch, engineering student at INSAT, Tunis

[Linkedin](https://www.linkedin.com/in/dhia-elhak-herch/)
