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

## Evidence
This case study summarises the final ENG215 group report. Original spreadsheets and full reports are retained privately pending publication permission and technical review. No independent Excel Solver rerun, equipment sizing verification or commissioning was performed for this portfolio.
