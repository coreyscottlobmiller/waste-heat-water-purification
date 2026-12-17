# Waste Heat Recovery and Water Purification

**Corey Scott-Lobmiller | ENG215 Project 2 | Murdoch University | 2026**

Team conceptual design with James Liam Jones and William Nguyen; extension of the sodium silicate production model.

## Objective
Develop utility systems to supply electricity, process steam and freshwater for the proposed sodium silicate plant. Couple a Rankine-cycle steam power plant with a double-effect evaporation desalination system that uses recovered flue-gas heat.

## My contribution
The final group report explicitly attributes the water purification system to Corey Scott-Lobmiller. This includes its design basis, system boundaries, thermodynamic properties, mass and energy balances, degree-of-freedom analysis, Excel Solver model and final stream/results tables. The steam power plant is a complementary team subsystem, attributed to Liam in the system-boundaries section.

![Water purification process flow diagram](images/water-purification-flow.png)

## Reported conceptual model results

| Parameter | Reported value |
|---|---:|
| Freshwater production | 60,895.60 t/year |
| Seawater feed | 350,352.88 t/year |
| Concentrated brine (by difference) | 289,457.28 t/year |
| Freshwater recovery (calculated from reported flows) | 17.38% |
| Recovered heat in evaporator 1 | 7.29 MW |
| Condenser cooling duty | 1.35 MW |
| Reported total thermal requirement | 8.64 MW |
| Flue gas inlet / outlet | 773 / 473 K |
| Evaporator 1 / 2 pressures | 0.6 / 0.2 bar |
| Team steam power plant electrical output | 7.78 MW |

All values are model estimates, not measurements. The 84.4% heat-use ratio reported by the team is a ratio of recovered heat to the stated thermal requirement, not a verified plant efficiency or a directly comparable Rankine-cycle efficiency.

![Final stream table](images/final-stream-table.png)

## Engineering approach
- Define steady-state control volumes around each evaporator and condenser.
- Use thermodynamic property data and interpolation to estimate enthalpy and heat duties.
- Apply mass and energy conservation and specify the design using degree-of-freedom analysis.
- Implement the equations in Excel Solver and assess calculated stream flows.
- Evaluate heat recovery, brine discharge and integration with the steam plant.

![Original Excel Solver configuration](images/solver-model.png)

## Integration with the team power plant
![Steam power plant flow diagram](images/steam-power-plant.png)

The team recommended retaining the steam plant for electricity and process steam and using its hot flue gas to drive the water purification system. Neither system replaces the other.

See [engineering limitations](docs/limitations.md) and [reported output table](images/final-results-table.png).

## Workbook evidence — updated edition

The original workbook contains separate Steam Power Plant and Water Purification System tabs. The latter is the subsystem attributed to Corey in the final report.

![Original workbook process flow diagram](images/workbook-water-purification.png)

![Water recovery from saved mass flows](images/water-recovery.png)

| Workbook stream | Saved flow (t/y) |
|---|---:|
| Seawater feed (Q36) | 350,352.88 |
| E1 vapour (U7) | 42,844.36 |
| E1 brine (V27) | 307,508.52 |
| E2 vapour (AC7) | 18,051.24 |
| Final brine (Y31) | 289,457.28 |
| Total freshwater (AG19) | 60,895.60 |

### Technical verification

The saved overall water-system mass residual is approximately 8.5 × 10⁻¹⁰ t/y; the salt balance residual is approximately 0.00225 t/y. Freshwater recovery calculated from the saved feed and output is 17.38%. These checks do not establish thermal closure.

A separate arithmetic check using the saved stream enthalpies indicates an E1 duty of approximately 5.95 MW rather than the 7.29 MW fixed heat input, and an E2 brine-side duty of approximately 0.287 MW versus 3.12 MW available from E1 vapour condensation. These differences require further modelling. The team steam plant worksheet also has three saved #NAME? errors. See the [workbook audit](docs/workbook-audit.md) for the exact cells and assumptions.

### Worksheet extracts

- [Water purification: saved values and formula text](data/water-purification-cells.csv)
- [Steam power plant: saved values and formula text](data/steam-power-plant-cells.csv)
- [Water stream flow table](data/water-stream-flows.csv)
- [Water balance residuals](data/water-balance-residuals.csv)
- [Independent arithmetic checks](data/independent-arithmetic-checks.csv)

## Evidence
This case study summarises the final ENG215 group report. Native workbooks and full reports are retained privately pending publication permission and technical review. This updated portfolio includes traceable saved worksheet data and formula text. No independent Excel Solver rerun, equipment sizing verification or commissioning was performed for this portfolio.
