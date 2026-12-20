# Sanjana Rani

I’m an aerospace engineer focused on aerodynamics, computational fluid dynamics and experimental testing. I use Python and MATLAB to study how flow, loads and design choices affect aircraft and spacecraft.

[Résumé (PDF)](https://github.com/Sanjanakamboj/Resume/blob/main/Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/sanjana-rani/)

## Engineering projects

| Subject | What you’ll find | Start here |
| --- | --- | --- |
| [Computational fluid dynamics](https://github.com/Sanjanakamboj/CFD) | Cylinder wakes, airfoil stall, nozzle flow and pressure inference | [Wake modes](https://github.com/Sanjanakamboj/CFD#cylinder-wake-modes) |
| [Aerodynamics](https://github.com/Sanjanakamboj/Aerodynamics) | Wing theory, airfoil selection and boundary layers | [Formation flight](https://github.com/Sanjanakamboj/Aerodynamics#formation-flight) |
| [Propulsion](https://github.com/Sanjanakamboj/Propulsion) | Turbomachinery, electric flight and [valve reliability](https://github.com/Sanjanakamboj/Propulsion#propulsion-valve-failure-analysis) | [Axial turbine stage](https://github.com/Sanjanakamboj/Propulsion#axial-turbine-stage) |
| [Flight and sensing](https://github.com/Sanjanakamboj/Flight-and-Sensing) | Flight dynamics, navigation, attitude control and acoustics | [GPS outages](https://github.com/Sanjanakamboj/Flight-and-Sensing#gps-and-inertial-navigation) |
| [Mission design](https://github.com/Sanjanakamboj/Mission-Design) | Orbits, coverage, [power](https://github.com/Sanjanakamboj/Mission-Design#small-satellite-power-budget), [communications](https://github.com/Sanjanakamboj/Mission-Design#x-band-link-budget) and [thermal control](https://github.com/Sanjanakamboj/Mission-Design#spacecraft-thermal-balance) | [Earth to Mars](https://github.com/Sanjanakamboj/Mission-Design#earth-to-mars-transfer) |
| [Structures](https://github.com/Sanjanakamboj/Structures) | Composites, fatigue, buckling and [thermal protection](https://github.com/Sanjanakamboj/Structures#thermal-protection-materials) | [Wing spar sizing](https://github.com/Sanjanakamboj/Structures#wing-spar) |

## A closer look at the cylinder wake

At a Reynolds number of 100, vortices peel away from alternate sides of a cylinder. I used 2,000 velocity snapshots to study the repeating pattern. The first two modes captured **95.8% of the fluctuating kinetic energy** in the wake window.

<p align="center">
  <a href="https://github.com/Sanjanakamboj/CFD/blob/main/Cylinder%20wake%20POD-SPOD/figures/Re100_pod_modes.png"><img src="https://raw.githubusercontent.com/Sanjanakamboj/CFD/main/Cylinder%20wake%20POD-SPOD/figures/Re100_pod_modes.png" width="680" alt="Cylinder wake vorticity and the first six modes of the flow arranged in pairs."></a>
  <br>
  <em>The first pair captures alternating vortices. The higher modes show finer details.</em>
</p>

[Simulation and mode analysis](https://github.com/Sanjanakamboj/CFD/tree/main/Cylinder%20wake%20POD-SPOD) · [Stability analysis](https://github.com/Sanjanakamboj/CFD#stability-of-the-cylinder-wake) · [Pressure from sparse measurements](https://github.com/Sanjanakamboj/CFD#pressure-from-sparse-velocity-data)
