# 2D Transient Thermal Simulation of a 46mm Lithium-Ion Cell (MATLAB)

## Overview
Scaling cylindrical lithium-ion cells to larger diameters (such as 46 mm formats) increases the radial conduction path from the wound electrode jellyroll to the outer cooled shell. Because radial thermal conductivity across layered electrodes is low (~1.2 W/m·K), high C-rate charging can trap heat at the center and create steep internal temperature gradients even when the outer casing appears cool.

This project uses MATLAB's **Partial Differential Equation (PDE) Toolbox** (`femodel`) to solve the 2D transient heat conduction equation across a cylindrical cell cross-section, quantifying core temperature rise and radial thermal gradients under varying C-rates and surface cooling conditions.

## Governing Physics & Assumptions
The simulation solves the 2D transient heat equation over space and time:

$$\rho c_p \frac{\partial T}{\partial t} = \nabla \cdot (k \nabla T) + \dot{q}_{\text{vol}}$$

* **Geometry:** 2D planar cross-section (46 mm outer diameter; 43 mm active core diameter with a 1.5 mm steel casing).
* **Heat Generation ($\dot{q}_{\text{vol}}$):** Uniform volumetric Joule heating ($I^2 R_{\text{int}} / V_{\text{core}}$) applied to the active core region.
* **Boundary Conditions:** Convective cooling ($-h(T - T_{\text{amb}})$) on the outer casing perimeter; thermal continuity enforced internally between core and shell.
* **Initial Condition:** Uniform ambient temperature ($25\ ^\circ\text{C}$) at $t = 0$.

## Key Parameters
| Parameter | Active Core | Outer Shell | Units |
| :--- | :---: | :---: | :---: |
| Outer Radius | 21.5 | 23.0 | mm |
| Thermal Conductivity ($k$) | 1.2 | 16.0 | W/(m·K) |
| Density ($\rho$) | 2100 | 7850 | kg/m³ |
| Specific Heat ($c_p$) | 950 | 500 | J/(kg·K) |

## Results
*(Upload your exported `pdeplot` figure to a `results/` folder and link it below)*

![Cell Temperature Contour](results/cell_temp_contour.png)

* **Radial Gradient:** Under 2C charging ($I = 50\text{ A}$) and moderate convective cooling ($h = 25\text{ W/m}^2\text{K}$), heat accumulates in the low-conductivity core faster than it conducts radially outward.
* **Cooling Sensitivity:** Increasing external convection ($h$) lowers outer shell temperature rapidly, but internal core temperature remains limited by radial conduction through the jellyroll.

## How to Run
1. Open MATLAB (requires **Partial Differential Equation Toolbox**).
2. Run `src/cell_pde_thermal.m` to generate the mesh, solve the transient thermal field over 30 minutes, and plot the temperature contour via `pdeplot`.

## Future Improvements
* Couple temperature-dependent internal resistance $R_{\text{int}}(T)$ and state-of-charge (SOC) profiles.
* Extend to 2D axisymmetric (`r, z`) geometry to capture axial heat rejection through cell tabs and base cooling plates.
