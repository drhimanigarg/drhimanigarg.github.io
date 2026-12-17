---
layout: default
title: Research
permalink: /research/
---

# Research

My research sits at the intersection of turbulence physics and thermal energy engineering. The common thread is high-fidelity numerical simulation — Large Eddy Simulation (LES), Direct Numerical Simulation, and VOF multiphase modelling — used to answer questions that experiments alone cannot reach.

<nav class="jump-bar" aria-label="Research themes">
  <a class="jump-pill" href="#turbulent-heat-transfer-over-rough-and-additively-manufactured-surfaces">Rough surfaces</a>
  <a class="jump-pill" href="#internal-cooling-of-gas-turbine-blades">Matrix cooling</a>
  <a class="jump-pill" href="#elastic-turbulence-and-viscoelastic-flows">Elastic turbulence</a>
  <a class="jump-pill" href="#hydrogen-technologies-and-multiphase-flow">Hydrogen &amp; multiphase</a>
  <a class="jump-pill" href="#conjugate-heat-transfer-and-combustor-liner-cooling">Combustor CHT</a>
  <a class="jump-pill" href="#applied-thermal-engineering">Applied thermal</a>
</nav>

## Turbulent heat transfer over rough and additively manufactured surfaces

Additive manufacturing (3D printing) makes it possible to build heat-exchanging components with surface textures no conventional machining can produce — but the resulting roughness changes the turbulence, the drag, and the heat transfer in ways that are still poorly understood. Using LES and DNS, we quantify how roughness height, skewness, and topography shape the near-wall flow and the Nusselt number, including conjugate heat transfer effects and medium-to-high Prandtl number fluids. This work is carried out with industrial partners such as Siemens Energy and academic collaborators at Karlsruhe Institute of Technology (Germany), Atlantic Technological University (Ireland) and Osaka Metropolitan University (Japan).

![Overview of turbulent heat transfer over rough surfaces: roughness topography, temperature roughness function, and turbulent flow structure](/assets/img/roughness-overview.jpg)
*How roughness shapes turbulent heat transfer: surface topography, the temperature roughness function, and the near-wall flow structure.*

<video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-roughness.jpg" src="/assets/img/roughness-temperature-les.mp4"></video>
*Instantaneous temperature field from our Large Eddy Simulation of turbulent flow over a rough surface.*

**Our publications on this topic:**

- H. Garg, M. Kadivar, <em>Influence of roughness steepness on momentum and heat transfer in turbulent pipe flow across low-to-moderate Prandtl numbers</em>, Int. J. Heat Fluid Flow 122 (110820), 2026. <a href="https://doi.org/10.1016/j.ijheatfluidflow.2026.110820">Read the paper</a>
- Y. Kuwata, H. Garg, <em>DNS study on the effect of thermal boundary conditions in turbulent rough-wall channel flows</em>, J. Fluid Mech., accepted, 2026.
- H. Garg, <em>Numerical investigation of turbulent heat transfer over rough surfaces at medium–high Prandtl numbers</em>, J. Turbomachinery 148 (10), 101005, 2026. <a href="https://doi.org/10.1115/1.4072500">Read the paper</a>
- H. Garg, K.-J. Nogenmyr, A. Stroh, <em>Influence of surface roughness topography on heat transfer in turbulent flows</em>, 14th International Symposium on Turbulence and Shear Flow Phenomena (TSFP14), 2026.
- H. Garg, M. Kadivar, <em>LES investigations of heat transfer in a tube with irregular roughness at moderate Prandtl numbers</em>, Int. Commun. Heat Mass Transf. 169 (109931), 2025. <a href="https://www.sciencedirect.com/science/article/pii/S0735193325013570">Read the paper</a>
- H. Garg, C. Fureby, <em>Large-eddy simulations of separated flow and heat transfer in a rib-roughened channel</em>, Int. J. Thermofluids 29 (101332), 2025. <a href="https://doi.org/10.1016/j.ijft.2025.101332">Read the paper</a>
- H. Garg, L. Wang, M. Andersson, C. Fureby, <em>Large eddy simulations of fully-developed turbulent pipe flows at moderate-to-high Reynolds numbers</em>, Phys. Fluids 36 (4), 2024. <a href="https://doi.org/10.1063/5.0201967">Read the paper</a>
- M. Kadivar, H. Garg, <em>Turbulent heat transfer over roughness: a comprehensive review of theories and turbulent flow structure</em>, Int. J. Thermofluids 26, 2025. <a href="https://www.sciencedirect.com/science/article/pii/S2666202724004075">Read the paper</a>
- H. Garg, G. Sahut, E. Tuneskog, K. Nogenmyr, C. Fureby, <em>Large Eddy Simulations of flow over additively manufactured surfaces: impact of roughness and skewness on turbulent heat transfer</em>, Phys. Fluids 36 (8), 2024. <a href="https://pubs.aip.org/aip/pof/article/36/8/085143/3307738">Read the paper</a>
- H. Garg, L. Wang, C. Fureby, <em>Heat transfer enhancement with additively manufactured rough surfaces: insights from LES</em>, Phys. Fluids 36 (2), 2024. <a href="https://pubs.aip.org/aip/pof/article/36/2/025109/3261818">Read the paper</a>
- H. Garg, L. Wang, G. Sahut, C. Fureby, <em>Large Eddy Simulations of fully-developed turbulent flows over additively manufactured rough surfaces</em>, Phys. Fluids 35 (4), 2023. <a href="https://pubs.aip.org/aip/pof/article/35/4/045145/2885307">Read the paper</a>
- H. Garg, J. Klingmann, K. Nogenmyr, A. Marin, A. Stroh, Y. Kuwata, <em>Local impact of roughness topography on heat transfer in turbulent flow over rough surfaces</em>, Turbulence, Heat and Mass Transfer, Begell House, 2025. <a href="https://www.dl.begellhouse.com/references/1bb331655c289a0a,7224fbfa56c3c688,45d63d4302ad59ab.html?year=2025">Read the paper</a>

*More work on rough-wall turbulence is ongoing — stay tuned for upcoming results!*

## Internal cooling of gas turbine blades

Matrix (lattice-structured) cooling channels are a promising alternative to conventional rib-turbulated cooling passages in turbine blades: the crossing sub-channels continuously redirect and mix the coolant, enhancing heat transfer. We investigate turbulent heat transfer and pressure loss in these geometries using both LES and RANS, aiming at design rules for the next generation of efficient, durable turbine cooling. This project is part of the <a href="https://adtherm.se/">AdTherM competence centre</a>, in which I am one of the key actors of the matrix cooling activity, working in close collaboration with KTH Royal Institute of Technology (Prof. Mihai Mihaescu and PhD student Romain Seppey) and Siemens Energy AB.

![Heat transfer coefficient and pressure ratio along a matrix cooling channel: LES with four subgrid models compared with the experiments of Bunker at Re = 24100](/assets/img/matrix-htc-validation.jpg)
*Quantitative validation: heat transfer coefficient and pressure ratio along the matrix channel from our LES with four subgrid-scale models, compared with the experiments of Bunker (Re = 24 100).*

<video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-matrix.jpg" src="/assets/img/matrix-lambda2-les.mp4"></video>
*λ₂ vortical structures inside the matrix sub-channels, from our Large Eddy Simulations.*

The work has now also entered the laboratory: our experimental campaign has started, with a test rig up and running at Siemens Energy where we will conduct heat transfer measurements on different 3D-printed matrix cooling geometries, tightly coupled with high-fidelity simulations.

![The matrix cooling test rig at Siemens Energy](/assets/img/matrix-test-rig.jpg)
*The matrix cooling test rig, ready and running at Siemens Energy.*

**Our publications on this topic:**

- H. Garg, R. Seppey, M. Mihaescu, C. Fureby, <em>Turbulent Heat Transfer in Lattice-Structured Matrix Cooling Channels</em>, J. Turbomachinery 148 (12), 121005, 2026. <a href="https://doi.org/10.1115/1.4072655">Read the paper</a>
- R. Seppey, H. Garg, M. Mihaescu, <em>Numerical Investigation of Heat Transfer Rates and Pressure Drop in a Matrix Channel for Turbine Blade Internal Cooling</em>, GT2026-176392 (V005T15A010), Proceedings of ASME Turbo Expo 2026. <a href="https://doi.org/10.1115/GT2026-176392">Read the paper</a>
- E. Naversten, F. Maletzke, N. Rignell, H. Garg, <em>Steady-state RANS investigation of turbulent heat transfer in matrix cooling channels for gas turbine blades</em>, Case Studies in Thermal Engineering 82, 2026. <a href="https://www.sciencedirect.com/science/article/pii/S2214157X2600465X">Read the paper</a>

*A lot more is coming on this topic — stay tuned!*

## Elastic turbulence and viscoelastic flows

At micro scales, inertia is too weak to generate turbulence — and yet, adding tiny amounts of elastic polymer to a liquid can drive the flow into *elastic turbulence*: a chaotic state at vanishing Reynolds number, powered entirely by the polymers' elasticity. It is a deceptively hard problem. The polymer conformation tensor couples nonlinearly to the flow, steep elastic stress gradients form near walls, and the numerics are notoriously stiff — which is exactly why so much remains to be discovered, from the fundamental statistics of these flows to their exploitation in real microfluidic devices.

This theme began with my PhD work, where I developed and used an in-house DNS solver to study how inertial particles move through elastic turbulence — the first study of its kind. The result is striking: instead of spreading uniformly, particles accumulate along thin filamentary structures of the flow, with maximum fractal clustering at Stokes numbers near unity.

![Fractal clustering of inertial particles in two-dimensional elastic turbulence, characterized by the correlation dimension](/assets/img/elastic-clustering.jpg)
*Particles accumulate along filaments: the correlation dimension D₂ reveals maximum fractal clustering at St ≈ 1. Points are particles; color is vorticity.*

<video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-elastic.jpg" src="/assets/img/elastic-particles-dns.mp4"></video>
*Inertial particles transported through elastic turbulence, from our in-house DNS solver.*

Particles of different inertia also unmix: species with different Stokes numbers segregate onto different flow structures, which we quantified through a segregation length — a behaviour with direct consequences for particle sorting in microfluidics.

![Segregation of particles with different Stokes numbers in elastic turbulence, quantified by an indicator function and segregation length](/assets/img/elastic-segregation.jpg)
*Two particle species with different inertia occupy measurably different regions of the flow — the basis for elasticity-driven particle sorting.*

More recently, my focus has turned to **serpentine micro-channels**, the standard geometry for triggering elastic instabilities through curvature. Comparing two- and three-dimensional simulations, we showed how velocity fluctuations and polymer stretching scale with the Weissenberg number, and how the third dimension changes the picture.

![Instantaneous snapshots of polymer conformation, strain rate, and vorticity in a 2D serpentine channel as the Weissenberg number increases from 0.01 to 20](/assets/img/elastic-serpentine-snapshots.jpg)
*From smooth to chaotic: polymer conformation, strain rate, and vorticity in a serpentine channel as the Weissenberg number grows from 0.01 to 20.*

![Scaling of velocity fluctuations and polymer conformation tensor trace with Weissenberg number, in 2D and 3D simulations](/assets/img/elastic-serpentine-scaling.jpg)
*Velocity fluctuations and polymer stretch versus Weissenberg number in 2D and 3D — from our Physical Review E (2024) paper.*

**We are currently working on mixing in microfluidics in the presence of strong curvature** — and there is a lot left to do in this field: three-dimensional effects, heat transfer enhancement, particle manipulation, and the route to practical lab-on-a-chip devices are all wide open. If these problems appeal to you, this is an excellent topic for a thesis project or collaboration.

**Our publications on this topic:**

- H. Garg, C. Fureby, <em>Comparison of viscoelastic flows in two- and three-dimensional serpentine channels</em>, Phys. Rev. E 109, 2024. <a href="https://journals.aps.org/pre/abstract/10.1103/PhysRevE.109.055108">Read the paper</a>
- H. Garg, L. Wang, <em>Enhanced heat transfer in a 2D serpentine micro-channel using elastic polymers</em>, Int. J. Thermofluids 23, 2024. <a href="https://www.sciencedirect.com/science/article/pii/S2666202724001666">Read the paper</a>
- H. Garg, E. Calzavarini, G. Mompean, S. Berti, <em>Statistical properties of two-dimensional elastic turbulence</em>, Phys. Rev. E 104, 2021. <a href="https://journals.aps.org/pre/abstract/10.1103/PhysRevE.104.035103">Read the paper</a>
- H. Garg, E. Calzavarini, G. Mompean, S. Berti, <em>Particle-laden two-dimensional elastic turbulence</em>, Eur. Phys. J. E 41, 2018. <a href="https://link.springer.com/article/10.1140/epje/i2018-11726-4">Read the paper</a>
- H. Garg, <em>Particle laden inhomogeneous elastic turbulence</em>, PhD thesis, Université de Lille, 2019. <a href="https://pepite-depot.univ-lille.fr/LIBRE/EDSPI/2019/50376-2019-Garg.pdf">Read the thesis</a>


## Hydrogen technologies and multiphase flow

Water management inside proton exchange membrane (PEM) fuel cells and bubble dynamics in alkaline electrolyzers are two-phase flow problems that decide the efficiency and lifetime of hydrogen energy devices. We perform pore-scale simulations of gas diffusion layers, dynamic contact angle modelling for droplet transport, and channel-scale two-phase studies. This theme is supported by the Hains Foundation project *Hydrogen as a Catalyst for Climate-Neutral Fuels*, and much of the PEM fuel cell work below formed the PhD thesis of my student <a href="https://portal.research.lu.se/en/persons/danan-yang/">Danan Yang</a>, who defended in August 2025.

<video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-pemfc.jpg" src="/assets/img/pemfc-water-generation.mp4"></video>
*Why water management matters: water is continuously generated inside an operating fuel cell — too little dries the membrane, too much floods the pores and blocks the reactant gas.*

![Computational geometry: gas channel and gas diffusion layer assembly, with stochastically reconstructed fibrous GDL microstructures of varying fiber diameter compared with the Freudenberg H2315 material](/assets/img/pemfc-gdl-geometry.jpg)
*Our computational playground: the gas channel–gas diffusion layer (GC–GDL) assembly, and stochastically reconstructed fibrous GDL microstructures with varying fiber diameter, compared against the real Freudenberg H2315 material.*

<div class="video-pair">
  <video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-pemfc-sim1.jpg" src="/assets/img/pemfc-gdl-sim1.mp4"></video>
  <video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-pemfc-sim2.jpg" src="/assets/img/pemfc-gdl-sim2.mp4"></video>
</div>
*Two-phase flow in GC–GDL assemblies: liquid water invading the fibrous gas diffusion layer and emerging into the gas channel, from our VOF simulations.*

**Our publications on this topic:**

- C. Antetomaso, S. S. Merola, M. Andersson, H. Garg, <em>Implementation of a force-balance-based dynamic contact angle model for multiple droplets in OpenFOAM</em>, Computers &amp; Fluids, submitted (SSRN preprint), 2026. <a href="https://doi.org/10.2139/ssrn.6920586">Read the preprint</a>
- D. Yang, H. Garg, M. Andersson, <em>A framework for stochastic reconstruction of gas diffusion layers with enhanced fiber morphology modulation and additive incorporation</em>, Mater. Today Commun. 53 (115303), 2026. <a href="https://www.sciencedirect.com/science/article/pii/S2352492826006926">Read the paper</a>
- D. Yang, M. Andersson, H. Garg, <em>Pore-scale numerical investigation of water-gas flow and heat transport in gas diffusion layers with varying fiber/additive content and hydrophobicity</em>, Int. J. Heat Mass Transf. 225, 2025. <a href="https://www.sciencedirect.com/science/article/pii/S0017931025011949">Read the paper</a>
- C. Rissler, H. Garg, M. Andersson, <em>Numerical modeling of two-phase flows in electrolyzer channels: towards optimized thermal and flow management</em>, MODVAL 2025.
- D. Yang, H. Garg, M. Andersson, <em>Water management in PEMFCs: volume of fluid modeling of two-phase flow in gas diffusion layers and the gas channels</em>, MODVAL 2025.
- D. Yang, P. Fortin, H. Garg, M. Andersson, <em>The influence of bipolar plate wettability on performance and durability of a proton exchange membrane fuel cell</em>, Int. J. Hydrogen Energy 95, 2024. <a href="https://www.sciencedirect.com/science/article/pii/S0360319924034700">Read the paper</a>
- D. Yang, M. Andersson, H. Garg, <em>Effect of fiber curvature on gas diffusion layer two-phase dynamics of proton exchange membrane fuel cells</em>, Int. J. Hydrogen Energy 85, 2024. <a href="https://www.sciencedirect.com/science/article/pii/S0360319924036966">Read the paper</a>
- D. Yang, S. Beale, H. Garg, M. Andersson, <em>Two-phase fluid dynamics in proton exchange membrane fuel cells: counter-flow liquid inlets and gas outlets at the electrolyte-cathode interface</em>, J. Electrochem. Soc. 171 (10), 2024. <a href="https://iopscience.iop.org/article/10.1149/1945-7111/ad7d3d">Read the paper</a>
- D. Yang, H. Garg, M. Andersson, <em>Numerical investigation on two-phase flow pressure drop in cathode channels of proton exchange membrane fuel cells</em>, ECS Trans. 114 (5), 2024. <a href="https://iopscience.iop.org/article/10.1149/11405.0577ecst">Read the paper</a>
- D. Yang, H. Garg, M. Andersson, <em>Numerical simulation of two-phase flow in gas diffusion layer and gas channel of proton exchange membrane fuel cells</em>, Int. J. Hydrogen Energy 48 (41), 2023. <a href="https://www.sciencedirect.com/science/article/pii/S0360319923000162">Read the paper</a>
- D. Yang, H. Garg, S. B. Beale, M. Andersson, <em>Numerical reconstruction of proton exchange membrane fuel cell gas diffusion layer</em>, ECS Trans. 112, 2023. <a href="https://iopscience.iop.org/article/10.1149/11204.0049ecst">Read the paper</a>

## Conjugate heat transfer and combustor liner cooling

Accurate prediction of flame–wall interactions and wall heat losses is critical for designing low-emission, durable gas turbine combustors, yet most combustor simulations still rely on simplified adiabatic or fixed-temperature wall assumptions. Using Large Eddy Simulation (LES) coupled with full three-dimensional Conjugate Heat Transfer (CHT) in OpenFOAM, we simultaneously resolve the unsteady reacting flow in the fluid and heat conduction within the solid walls to capture realistic wall temperature distributions and thermal feedback to the flame.

In a canonical rearward-facing step premixed propane–air combustor, we compared adiabatic, fixed-temperature, one-dimensional quasi-steady CHT (1D-CHT), and full 3D-CHT wall thermal models against experimental measurements. The results show that wall thermal treatment directly controls flame dynamics and global combustor performance: cooler, thermally coupled walls lower the temperature of recirculated hot products, suppress thermal thickening of the shear layer, enhance Kelvin–Helmholtz roll-up and flame wrinkling, and increase flame surface area by up to 47% and combustion efficiency by 32% compared with the adiabatic baseline. This work is carried out within the <a href="https://adtherm.se/">AdTherM competence centre</a> in collaboration with Siemens Energy AB, and forms part of the PhD project of <a href="https://portal.research.lu.se/en/persons/mattias-ly/">Mattias Ly</a> (co-supervised with Prof. Christer Fureby and Thommie Nilsson).

<video muted loop playsinline controls preload="metadata" data-autoplay poster="/assets/img/poster-cht.jpg" src="/assets/img/cht-combustor-les.mp4"></video>
*Large Eddy Simulation with full 3D conjugate heat transfer in the rearward-facing step combustor: solid wall temperature distribution coupled with the unsteady premixed flame (CH₂O isosurface).*

**Our publications on this topic:**

- M. Ly, T. Nilsson, H. Garg, D. Lörstad, C. Fureby, <em>Large Eddy Simulation of Conjugate Heat Transfer and Premixed Flame Dynamics in a Rearward-Facing Step Combustor</em>, GT2026-175582, Proceedings of ASME Turbo Expo 2026, Milan, Italy. <a href="https://doi.org/10.1115/GT2026-175582">Read the paper</a>

*More work on conjugate heat transfer and combustor liner cooling is ongoing — stay tuned for upcoming results!*

## Applied thermal engineering

Beyond fundamental studies, we apply CFD to practical energy systems: solar dryers for food preservation, cooling strategies for industrial processes (Crafoord and Kempe foundation projects), and cavitation in hydraulic machines.

---

## Funding

This research is supported by the Swedish Energy Agency, Vinnova, the Hains foundations, the Crafoord Foundation, Kempestiftelserna and the Royal Physiographic Society of Lund. See the <a href="{{ '/funding/' | relative_url }}">Funding page</a> for the full list of projects.
