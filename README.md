# Silicon vs glass embedded bridges in an EMIB package

A coupled thermal and structural finite element study of embedded bridge dies in an EMIB-style package, run in Ansys Mechanical 2025 R2.

Georgia Tech ECE 8883 / MSE 4883 (Glass Core Packaging), Fall 2026. Team project: "Die Embedding Challenges for EMIB Advanced Packaging Technology."

## The question

High-performance CPUs, GPUs, SoCs and ASICs are moving to multiple chiplets on one package. Designs need heterogeneous dies on different process nodes, monolithic dies are reaching the reticle limit, and advanced-node silicon keeps getting more expensive. Chiplets only pay off if neighbouring dies can talk through dense, short wires. Intel's Embedded Multi-die Interconnect Bridge (EMIB) provides that wiring with a small silicon bridge die embedded in a cavity of the organic substrate, so silicon is used only where dense routing is needed.

Duan et al. (ECTC 2021) describe the manufacturing side of embedding these bridges: placement accuracy on large panels, warpage and void-free attach, die shift during lamination, and via-to-pad overlay. Their paper does not quantify what the bridge experiences once the package is running: its temperature and its thermomechanical stress under real die power. The paper lists glass-carrier die embedding as a direction for the technology, but it reports no data on how a glass bridge would behave in service.

This study asks one question. **How do bridge material, bridge thickness and microbump pitch change operating temperature and bridge stress?** We compare silicon and EN-A1 glass bridges at three thicknesses and three microbump pitches in a 130 W CPU, FPGA and five-tier DRAM package.

## Headline results

- **Glass bridges cut bridge stress.** In all nine matched pairs, an EN-A1 glass bridge lowers the mean tensile Y stress in bridge B1 by 36.9 to 40.3% and the tip-region mean maximum principal stress by 38.0 to 43.1% compared with silicon.
- **The thermal cost is small.** Glass raises the CPU peak temperature by only 0.11 to 0.35 °C, even though its assumed conductivity is about 150 times lower than silicon's. The CPU peak stays between 92.37 and 92.77 °C across all 18 cases.
- **Microbump pitch has almost no effect.** Going from 40 to 60 µm pitch changes the tip stress by at most 0.13 MPa and the CPU peak by at most 0.0016 °C.
- **Thicker bridges lower mean stress,** but we make no claim about the best thickness (see [Limitations](#limitations)).

![Bridge stress vs thickness](figures/fig1_bridge_stress.png)

*Figure 1. Bridge B1 stress against bridge thickness for silicon and glass. Each material has three nearly identical curves, one per microbump pitch. The 300 µm points come from runs in which the solver dropped some contact equations, so treat them with care.*

![Temperature vs thickness](figures/fig2_temperature.png)

*Figure 2. Peak CPU temperature and mean B1 temperature against bridge thickness. Note the narrow vertical scales. The full CPU peak range across all 18 cases is 0.40 °C.*

## Model setup

### Geometry

The package is reconstructed from the bridge-chip test vehicle in Yang Zhang's dissertation (Georgia Tech, 2017, Figure 32 and Table 5). The heatsink fin geometry and the build-up cap depth are our assumptions.

- 38 solid bodies in a 40 × 35 × 14.225 mm envelope. Every STEP file passes a check that no two solids overlap in volume ([geometry_checks.txt](inputs/geometry/geometry_checks.txt)).
- Organic substrate: 22.3 × 22.3 × 1.0 mm, with a build-up cap over the bridge pockets.
- Three bridges, each 7.0 × 2.3 mm in plan, linking CPU to FPGA (B1), CPU to DRAM (B2) and FPGA to DRAM (B3). The bridge top sits at 0.980 mm. The pocket floor moves down to 0.880, 0.780 or 0.680 mm for the 100, 200 or 300 µm bridge.
- Cooling stack: three TIM1 pads (25 µm), a 40 × 35 × 1 mm copper lid, a 30 µm TIM2 layer and an aluminium heatsink with a 2 mm base and ten 10 mm fins.

| Heat source | Footprint (mm) | Si thickness (µm) | Power (W) |
|---|---|--:|--:|
| CPU | 10 × 10 | 125 | 74.49 |
| FPGA | 10 × 10 | 125 | 44.80 |
| DRAM controller | 10 × 20 | 15 | 5.00 |
| DRAM cell tiers (4) | 10 × 20 each | 15 each | 1.46 each |
| **Total** | | | **130.13** |

### Materials

All solids use isotropic linear elasticity with a stress-free reference of 25 °C. The substrate and the wiring layers conduct heat differently in plane (kx, ky) and through thickness (kz).

| Material | Used for | E (GPa) | ν | CTE (ppm/K) | kx = ky (W/m·K) | kz (W/m·K) |
|---|---|--:|--:|--:|--:|--:|
| Silicon | Dies, and bridges in silicon cases | 129 | 0.28 | 3.2 | 149 | 149 |
| EN-A1 glass | Bridges in glass cases | 77 | 0.22 | 3.8 | 1 | 1 |
| Organic substrate | Substrate core | 20 | 0.30 | 16 | 30.4 | 0.38 |
| Build-up cap | Dielectric over the bridges | 7.5 | 0.30 | 30 | 0.3 | 0.3 |
| Effective BEOL | Die wiring layers | 65 | 0.28 | 12 | 61.17 | 1.62 |
| DRAM inter-tier bond | Between memory tiers | 10 | 0.30 | 25 | 0.9 | 0.9 |
| TIM gel | TIM1 and TIM2 | 0.00012 | 0.45 | 250 | 3 | 3 |
| Copper | Lid | 117 | 0.33 | 16.9 | 400 | 400 |
| Aluminium | Heatsink | 69 | 0.33 | 23.5 | 201 | 201 |
| Background attach (200 µm pitch) | Die attach outside the bridges | 8.85 | 0.321 | 24.91 | 0.957 | 2.757 |
| Dense attach, 40 µm pitch | Die-to-bridge pads | 13.30 | 0.326 | 24.41 | 1.324 | 12.504 |
| Dense attach, 50 µm pitch | Die-to-bridge pads | 11.39 | 0.324 | 24.62 | 1.150 | 8.327 |
| Dense attach, 60 µm pitch | Die-to-bridge pads | 10.36 | 0.323 | 24.74 | 1.067 | 6.057 |

The microbump layers are homogenised. A 20 µm copper bump on a square grid of pitch p gives a metal fraction f = (π/4)(20/p)². Bumps and underfill (60 and 0.9 W/m·K) conduct in parallel through thickness: kz = 0.9 + 59.1f. The in-plane value uses a cylinder-in-matrix estimate, and the elastic properties use linear mixtures: E = (8 + 27f) GPa, ν = 0.32 + 0.03f and CTE = (25 − 3f) ppm/K. The full table with body assignments is in [material_properties.csv](inputs/materials/material_properties.csv), and the Engineering Data library is in [EMIB study materials.xml](inputs/materials/EMIB%20study%20materials.xml).

### Loads and boundary conditions

- **Thermal (steady state).** Each of the seven powered regions is a 5 µm active layer under its silicon, with uniform volumetric heat generation totalling 130.13 W. Exposed heatsink fin and base faces exchange heat with 38 °C air at h = 659.5 W/m²·K. The substrate underside sees h = 311 W/m²·K at 38 °C. All other outer faces are adiabatic.
- **Structural (static).** The solved temperature field is imported into a linked static structural analysis that starts stress-free at 25 °C. Three underside corners of the substrate give a statically determinate support: (0, 0, 0) is fixed in X, Y and Z, (22.3, 0, 0) in Y and Z, and (0, 22.3, 0) in Z.
- **Interfaces.** All 78 body-to-body contacts are bonded, with Mechanical's program-controlled formulation.

### Mesh

- Bridges: swept linear hexahedra of 500 × 383 × 50 µm, giving 14 × 6 cells in plan and 2, 4 or 6 layers through 100, 200 or 300 µm.
- Organic substrate: tetrahedra around the pockets. Global target size: 1 mm.
- Cases A and B (200 µm): 17,258 solid elements and 28,887 nodes in total.

### Metrics

All stress and temperature metrics are reported on bridge B1, the CPU-to-FPGA bridge.

- **CPU peak:** the highest temperature in the CPU silicon and its powered layer.
- **B1 mean:** the volume-mean temperature of B1.
- **B1 mean σyy:** the volume-mean global Y normal stress over the whole of B1. Positive values are tensile.
- **B1 tip mean σ₁:** the mean maximum principal stress over the top 50 µm of a fixed 0.50 × 2.30 mm region at the end of B1 (six cells).

## Results for all 18 cases

Pairs are grouped by thickness and pitch, with silicon first. Each pair differs only in bridge material.

| Case | Bridge | Thickness (µm) | Pitch (µm) | CPU peak (°C) | B1 mean (°C) | B1 mean σyy (MPa) | B1 tip mean σ₁ (MPa) |
|---|---|--:|--:|--:|--:|--:|--:|
| F | Silicon | 100 | 40 | 92.64 | 86.10 | 49.82 | 64.14 |
| E | EN-A1 glass | 100 | 40 | 92.75 | 85.65 | 29.73 | 36.59 |
| P | Silicon | 100 | 50 | 92.64 | 86.07 | 49.78 | 64.12 |
| O | EN-A1 glass | 100 | 50 | 92.75 | 85.63 | 29.72 | 36.58 |
| L | Silicon | 100 | 60 | 92.64 | 86.05 | 49.78 | 64.12 |
| K | EN-A1 glass | 100 | 60 | 92.75 | 85.61 | 29.73 | 36.58 |
| A | Silicon | 200 | 40 | 92.51 | 85.32 | 34.60 | 58.66 |
| B | EN-A1 glass | 200 | 40 | 92.76 | 84.37 | 21.68 | 33.37 |
| J | Silicon | 200 | 50 | 92.51 | 85.29 | 34.54 | 58.62 |
| I | EN-A1 glass | 200 | 50 | 92.77 | 84.35 | 21.64 | 33.34 |
| H | Silicon | 200 | 60 | 92.51 | 85.26 | 34.51 | 58.61 |
| D | EN-A1 glass | 200 | 60 | 92.77 | 84.33 | 21.64 | 33.33 |
| G | Silicon | 300 | 40 | 92.37 | 84.58 | 27.29 | 58.89 |
| C | EN-A1 glass | 300 | 40 | 92.72 | 83.08 | 17.23 | 36.52 |
| R | Silicon | 300 | 50 | 92.37 | 84.54 | 27.22 | 58.83 |
| Q | EN-A1 glass | 300 | 50 | 92.72 | 83.05 | 17.19 | 36.45 |
| N | Silicon | 300 | 60 | 92.37 | 84.51 | 27.19 | 58.80 |
| M | EN-A1 glass | 300 | 60 | 92.72 | 83.03 | 17.17 | 36.40 |

The tables are generated from [results/summary_all_cases.csv](results/summary_all_cases.csv), which also lists bridge volume, element count, tip-gauge mesh sensitivity and solve time for every case.

## What the study taught us

1. **Bridge stress here comes from CTE mismatch, not from heat.** The bridge sits in an organic substrate with a CTE of about 16 ppm/K, under build-up and attach layers at 25 to 30 ppm/K. Silicon at 3.2 ppm/K is held in tension by that mismatch. EN-A1 glass has a similar CTE (3.8 ppm/K) but a much lower modulus (77 vs 129 GPa), so the same mismatch strain produces less stress. The lower modulus is the main reason glass wins, and the slightly closer CTE helps.
2. **A low-conductivity bridge costs little temperature when it is off the main heat path.** Almost all of the heat leaves upward through TIM1, the lid and the heatsink. The bridge sits under the die edges, below the die-attach layer. That is why a glass bridge with about 1/150 of silicon's conductivity raises the CPU peak by at most 0.35 °C. A thicker silicon bridge spreads heat slightly better, so the CPU peak falls with silicon thickness but not with glass thickness.
3. **At fixed power, microbump pitch is a wiring and assembly decision, not a thermal one.** Going from 40 to 60 µm pitch halves the dense-pad through-thickness conductivity (12.5 to 6.1 W/m·K). The pads are only 40 µm thick and cover a small area, so their thermal resistance is small next to the TIM and lid path. Pitch matters through routing density and, as Duan et al. show, through via-to-pad overlay margin during embedding.
4. **Averages hide edge effects.** Mean bridge stress falls steadily as the bridge gets thicker. The tip stress does not, because it is controlled by the bridge corner, where the dies, attach pads and pocket walls meet. A six-cell stress gauge is enough to compare materials but not enough to choose a thickness.
5. **Read the solver output, not just the contour plot.** Every run converged and every contour looked plausible. Only the MAPDL contact diagnostics showed overlapping bonded contacts, and dropped contact equations in the 300 µm runs. Checking geometry for volume overlaps, checking the summed heat input (130.13 W) and checking the contact report are now standard steps in our workflow.
6. **Homogenisation makes a package model solvable.** We modelled thousands of microbumps and the wiring layers as effective anisotropic materials derived from metal fraction. That kept each coupled solve to about three minutes and made an 18-case sweep practical. The cost is that nothing below the bump scale (individual joints, underfill fillets, BEOL cracks) is resolved.

## Limitations

- **Overlapping bonded contacts in all 18 runs.** The structural solver reported overlapping contact pairs and possible overconstraint in every case. The geometry has no volume overlaps, so the overlaps most likely come from shared faces between neighbouring contact regions. The material comparison uses identical contacts for silicon and glass, but absolute stress values carry this uncertainty.
- **Dropped contact equations in the 300 µm runs, so we make no best-thickness claim.** In all six 300 µm cases (C, G, M, N, Q and R), the solver built no contact equations for six side interfaces between the CPU attach layer and its dense pads (contact sets 97, 99, 101, 103, 105 and 107). The 300 µm tip stresses are therefore not reliable, and we do not claim an optimum thickness.
- **Assumed glass conductivity.** The EN-A1 glass thermal conductivity of 1 W/m·K is our assumption, not a datasheet value. The thermal penalty of glass scales with this number.
- **Idealised physics.** All materials are linear elastic and isotropic in stiffness. Power is uniform within each active layer. The model starts stress-free at 25 °C, so assembly residual stress, reflow history, warpage and viscoelastic underfill or TIM behaviour are not included. Fracture of the glass bridge cannot be judged without flaw-size and toughness data.
- **Coarse local mesh.** The bridges have two to six elements through thickness, and the tip gauge averages six cells. Its mesh sensitivity check (fine minus coarse sampling, under 0.1 MPa) covers sampling only, not a full mesh convergence study.
- **Reconstructed geometry.** The package follows Zhang (2017), but the fin geometry and cap depth are assumptions, and the cooling coefficients are calibrated values, not measured ones.

## Repository contents

```
inputs/
  cases.csv                      Case matrix A to R (material, thickness, pitch)
  geometry/                      STEP model for each bridge thickness, pocket sections, geometry checks
  materials/                     Ansys Engineering Data library (.xml) and property table (.csv)
mapdl/A ... R/
  thermal_ds.dat.gz              MAPDL input deck written by Mechanical, steady-state thermal
  structural_ds.dat.gz           MAPDL input deck written by Mechanical, static structural
results/
  summary_all_cases.csv          One row per case: inputs, temperatures, stresses, solve time
  native_results_long.csv        Same metrics in long format
  cases/A ... R/                 Per-case thermal, structural and tip-stress exports
  run_logs/                      Per-case Workbench and Mechanical run logs
figures/                         Figures 1 and 2 above, generated from summary_all_cases.csv
slides/EMIB_bridge_study_slides.pdf   Presentation of this study
```

The input decks are gzipped text and need no Ansys license to read (`zcat mapdl/A/thermal_ds.dat.gz | less`). To run one, decompress it and pass it to MAPDL 2025 R2. The solved Workbench projects and result files (about 280 MB per full set) are not stored here. They are available on request.

To reuse the model in Workbench, import `inputs/materials/EMIB study materials.xml` into Engineering Data, attach the STEP file for the thickness you want, and assign materials by body name as listed in `material_properties.csv`.

## References

1. G. Duan, Y. Kanaoka, R. McRee, B. Nie and R. Manepalli, "Die Embedding Challenges for EMIB Advanced Packaging Technology," *2021 IEEE 71st Electronic Components and Technology Conference (ECTC)*, 2021. doi:[10.1109/ECTC32696.2021.00012](https://doi.org/10.1109/ECTC32696.2021.00012)
2. Y. Zhang, *Thermal and Power Delivery Network Modeling for Emerging Microelectronic Integration Platforms*, Ph.D. dissertation, Georgia Institute of Technology, 2017.

No figures, tables or text from these works are reproduced in this repository.

## Team

This was a three-person team project for Georgia Tech ECE 8883 / MSE 4883 (Glass Core Packaging), Fall 2026, by Yiming Zhang, Zheng Yang and Varun Parekh. The team chose this topic from two candidate papers.

Varun Parekh led the simulation work. He built the CAD geometry, assembled the material properties, wrote the MAPDL input decks, ran the 18-case sweep, and did the post-processing and figures.

We used ChatGPT to assist in building the slide deck. All simulations are the team's own work.

Thanks to Prof. Mohan and TAs Sai and Chenhao for the course and for many useful discussions.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the authors.
