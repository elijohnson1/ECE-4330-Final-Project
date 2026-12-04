# ECE 4330 Final Project — E-Bike Accessory Buck Converter

Georgia Institute of Technology | Power Electronics | Fall 2026

**Team:** Henry Garcia, Eli Johnson, Devin Wint

## Overview
This project designs and simulates a 36 W asynchronous buck converter for an e-bike's 18 V accessory rail. Input-voltage feedforward sets the PWM duty cycle to D = 18/Vin. The final design uses a discrete high-side N-channel MOSFET and Schottky freewheeling diode. The design is simulation-verified as reported in the paper; physical hardware has not been validated.

## Final design
| Parameter | Value |
|---|---|
| Battery voltage | 21–29.4 V; nominal 24 V |
| Battery internal resistance | 50 mΩ |
| Output | 18 V nominal, 0.25–2 A |
| Switching frequency | 200 kHz |
| Inductor | 100 µH, 118 mΩ DCR |
| Output capacitor | 220 µF, 11 mΩ ESR |
| Load resistance | 9 Ω full load; 72 Ω light load |
| Duty cycle at 21 / 24 / 29.4 V | 85.71% / 75% / 61.22% |
| Ambient temperature | 50°C |
| Reported selected-parts cost | $11.07 |

The 200 kHz design was selected over 300 kHz to reduce switching and gate-drive losses. The asynchronous topology was selected over synchronous rectification to reduce cost and control complexity while meeting the efficiency targets.

## Repository contents
| File | Purpose |
|---|---|
| `Sim_200khz.plecs` | Ideal 200 kHz model, 100 µH |
| `Sim_300khz.plecs` | Ideal 300 kHz model, 68 µH |
| `Sim_200kHz_Real.plecs` | Nonideal final-design steady-state model |
| `LoadStepSim.plecs` | Nominal-input load-step test |
| `ThermalCircuit.plecs` | MOSFET and diode thermal model |
| `Project Work.pdf`, `Project Work Cont..pdf` | Supporting hand calculations |
| `Final Design Project Report.pdf` | Final IEEE-style report and verification tables |
| `BOM.csv` | Selected components, supplier and datasheet links, pricing evidence |
| `Final Design Checklist.pdf` | Appendix A verification checklist |
| `Eli Johnson - AI Log.pdf`, `Devin Wint - AI Log.pdf`, `AI Log Link` | AI-use records |
| PNG waveform and schematic files | Saved simulation evidence |

## Reproducing the simulations
1. Open the `.plecs` files in PLECS Standalone. Keep any required thermal descriptions available if PLECS requests them.
2. Run the ideal 200 kHz and 300 kHz models and inspect the scope after steady state. Confirm the PWM carrier frequency and L/C values.
3. Open `Sim_200kHz_Real.plecs`. Set `V_dc` to 21, 24 and 29.4 V in turn; for each input, set `R1` to 9 Ω and 72 Ω. Run all six combinations. Record average output voltage and peak-to-peak voltage/current ripple over complete switching periods after settling. Calculate efficiency from averaged input and output power, noting which losses the model includes.
4. Run `LoadStepSim.plecs` at 24 V. Verify the 72 Ω to 9 Ω and back transition around 0.800 and 0.810 s; record minimum and maximum output voltage.
5. Open `ThermalCircuit.plecs`; set `Tconst` to 50°C and run the input/load combinations needed to establish each semiconductor's worst case. Inspect the junction-temperature scope after settling. Confirm passive temperature ratings separately.
6. Compare results with Tables V–VIII in the report. Save any changed settings and new evidence. Cross-computer execution must be confirmed by the team.

## Reported verification results
| Metric | Result |
|---|---|
| Steady-state output voltage | 17.54–17.89 V |
| Worst-case output ripple | 3.9 mV peak-to-peak |
| Worst-case inductor ripple | 354.9 mA peak-to-peak |
| Load-step output range | 16.7005–18.7932 V |
| Predicted efficiency (full/light) | 97.31% / 95.95% |
| Simulated efficiency (full/light) | 97.84% / 98.66% |
| Reported simulated junction temperatures | MOSFET 58.73°C; diode 83.76°C |

## AI log index
Dates below distinguish known export dates from individual prompt dates. The verification column identifies corresponding engineering evidence; it certifies that every AI answer was independently checked. Team members confirmed the index against their work.

| Date | Tool / record | Significant use | Verification / evidence |
|---|---|---|---|
| Date not recorded | ChatGPT; Project Work p.7 | Preliminary load-step capacitor sizing | LC transient calculation, 220 µF selection and 24 V PLECS load-step test |
| 2026-12-04 (export date) | ChatGPT; Eli log p.1 | Convert equations into Word equation format | Compare equations and units against hand calculations and report; do not adopt erroneous ripple values |
| 2026-11-20 (conversation date) | ChatGPT; Eli log p.9 | MOSFET and diode voltage/current ratings and loss estimates | 1.5× voltage calculation, selected datasheets and report Sections II-D / III-A |
| 2026-11-20 (conversation date) | ChatGPT; Eli log p.9 onward | Inductor saturation versus heating current ratings | Compare peak/RMS calculations with Sunlord ratings; report Section II-D |
| 2026-11-20 (conversation date) | ChatGPT; Eli log | Output capacitor voltage rating and ESR ripple contribution | Compare capacitor datasheet and equation (11); PLECS output ripple |
| 2026-12-04 (export date) | ChatGPT; Eli log p.13 | Switching-frequency tradeoff and datasheet references | Report Tables I–III and cited manufacturer datasheets |
| 2026-12-04 | ChatGPT; final review conversation | Report review, BOM consolidation, checklist and README drafting | Compare generated documents against original handout, report, calculations and models; confirm unresolved items before submission |
| 2026-12-01 (conversation date) | ChatGPT; Devin Wint AI log | Heavy Design calculations | Compared what we learned in class to new topics, discussed component selection as well as PLECS guidance |
| 2026-12-04 (export date) | ChatGPT; Devin Wint AI Log | Individual entries pending team confirmation | Review shared conversation and add significant uses not already indexed |

The team is responsible for checking AI-assisted results against datasheets, hand calculations and simulations. See Section VIII of the report. Include the current review conversation in the final AI export.
The BOM covers the six selected design components; PCB, auxiliary power supplies, bootstrap/decoupling components and protection circuitry are not included in the reported cost.
