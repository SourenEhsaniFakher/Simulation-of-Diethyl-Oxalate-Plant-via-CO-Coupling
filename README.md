# Diethyl Oxalate Production via CO Coupling

**Conceptual chemical process design | Aspen HYSYS**

This project investigates an alternative synthesis route for diethyl oxalate (DEO), a chemical intermediate used in pharmaceutical and materials-related applications, rather than conventional oxalic-acid esterification.

## Project highlights

- **Reaction pathway:** modeled CO and ethyl nitrite (EN) as primary feedstocks, with integrated NO recovery using ethanol and oxygen.
- **Flowsheet development:** constructed a process flow diagram (PFD) using Aspen HYSYS.
- **Unit operations:** modeled reactors, two-phase separators, distillation columns and heat exchangers.
- **Process integration:** evaluated the interaction of reaction, recovery and purification sections using material and energy balances.

## Repository contents

| File | Purpose |
| --- | --- |
| [DETOXA_HYSYS_Report.pdf](DETOXA_HYSYS_Report.pdf) | Simulation report, design context and reported results. |
| [DETOXA.hsc](DETOXA.hsc) | Native Aspen HYSYS flowsheet and simulation case. |
| [DETOXA.xml](DETOXA.xml) | XML simulation export. |

## How to explore the project

1. Start with the PDF report to understand the process boundaries and assumptions.
2. Open the HSC file in a compatible, licensed Aspen HYSYS installation.
3. Inspect the flowsheet and equipment models, stream properties and reported balances.
4. Review simulator convergence and compare the results with the accompanying report.

## Scope and limitations

The repository documents a conceptual simulation, not an operating procedure, industrial validation or a claim that the chemical route is newly discovered. Real-world scale-up would require further experimental validation, economic analysis and formal process-safety review. The case has not been independently re-run for this documentation update.

**Tools:** Aspen HYSYS · Process Design · Reaction Engineering · Unit Operations · Process Integration
