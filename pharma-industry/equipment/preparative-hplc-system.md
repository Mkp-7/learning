# Preparative HPLC System: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 4 · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. The patent's conditions [1] are laboratory examples. Lilly's production system is not public.

---

## Contents

1. [Job](#1-job) · 2. [Place in the process](#2-place-in-the-process) · 3. [Anatomy and parts](#3-anatomy-and-parts) · 4. [Operating principle](#4-operating-principle) · 5. [One full run, step by step](#5-one-full-run-step-by-step) · 6. [Connections](#6-connections) · 7. [Instrumentation](#7-instrumentation) · 8. [Control](#8-control) · 9. [Cleaning, column care and maintenance](#9-cleaning-column-care-and-maintenance) · 10. [Qualification and rules](#10-qualification-and-rules) · 11. [Failure modes](#11-failure-modes) · 12. [Variants and scale](#12-variants-and-scale) · 13. [Glossary](#13-glossary) · 14. [Self-check](#14-self-check-questions) · 15. [Resources](#15-resources)

---

## 1. Job

Separate the wanted peptide from the **look-alike impurities** in the crude material, and collect only the pure part.

- **In:** crude peptide dissolved in a water-rich liquid; two solvents (water with 0.1% TFA, and acetonitrile with 0.1% TFA [1]).
- **Out:** collected fractions of purified peptide in dilute solution; and waste fractions containing everything else.

Preparative HPLC differs from the analytical HPLC used for testing in its aim: the purpose is to **purify usable quantities of material**, not to measure tiny samples. Preparative columns have internal diameters above 10 mm, and diameters range from about 5 cm up to more than 30 cm, with larger particles and high loading capacity. [2]

---

## 2. Place in the process

```mermaid
flowchart LR
    CR["Crude peptide<br/>from cleavage"] --> HP["PREPARATIVE HPLC<br/>this file"]
    HP --> AN["Analytical HPLC<br/>checks each fraction"]
    AN --> PO["Pool good fractions"]
    PO --> CO["Concentrate"]
    CO --> FD["Freeze dry"]
    HP -.-> WS["Waste fractions"]
```

---

## 3. Anatomy and parts

```
 Solvent A tank          Solvent B tank           Sample (crude) tank
 water + 0.1% TFA        acetonitrile + 0.1% TFA  dissolved crude peptide
   │                        │                          │
 [degasser/filter]       [degasser/filter]        [load pump]
   │                        │                          │
 [pump A] ─PT─┐          [pump B] ─PT─┐                │
              └────────┬──────────────┘                │
                    [mixer]  <── gradient made here     │
                       │                                │
                 [inlet valve selector] <───────────────┘
                       │
                 ┌─────┴─────┐
                 │  COLUMN   │  C18 beads, piston compresses the bed
                 └─────┬─────┘
                  [UV detector]──► signal to controller
                  [conductivity / pH optional]
                       │
              [fraction valve block] ──► F1  F2  F3 ... tanks     ──► waste
```
*PT = pressure transmitter. Layout simplified.*

### Part by part

| Part | What it is | How it works and where it connects | How it fails |
|---|---|---|---|
| **Solvent reservoirs** | Tanks for mobile phases, commonly water, buffers and acetonitrile [2] | Feed the pumps by gravity or transfer; kept covered and vented | Evaporation changes composition; wrong solvent loaded |
| **Degasser / inlet filter** | Removes dissolved gas and particles from the solvents [2] | Gas bubbles in a pump head cause flow errors; filters protect check valves | Bubbles, clogging |
| **Pumps** | High-pressure pumps; conventional HPLC operates from roughly 50–1400 bar [2] (preparative systems run lower pressures, typically a few tens of bar, general knowledge) | A **piston** or **diaphragm** moves in and out; **check valves** (one-way valves) make the flow go one way; speed sets the flow; two pumps (A and B) deliver the two solvents | Check-valve leak, seal wear, air lock, pulsation |
| **Pulse damper** | A chamber or flexible element after each pump | Smooths the surges of the piston strokes so detector baseline is steady (general knowledge) | Worn, causing noisy baseline |
| **Gradient mixer** | A static mixer or mixing chamber | Some pumps mix multiple solvents in changing ratios to create a composition gradient [2]; the mixer evens out the blend | Poor mixing causes wavy baselines |
| **Load / injection system** | A load pump or injector valve | Analytical injectors introduce microlitres [2]; preparative systems load large volumes with a pump | Carry-over, blockage |
| **Valve blocks** | Automated multi-port valves | Select solvents, route sample, select fraction tanks or waste | Stuck valves, dead volume |
| **Column** | A stainless steel (or similar) tube packed with **spherical silica particles**, commonly 1.5–50 µm (5 µm most common analytically) [2], with a **bonded C18 phase** (straight-chain alkyl groups) [2] | Liquid flows through the packed bed; separation happens here (Section 4). Large production columns often use **dynamic axial compression**: a piston presses the packed bed to keep it uniform (general knowledge) | Bed voids, channelling, fouling, high pressure |
| **Frits / end plates** | Porous plates at each end | Hold the bed in and spread the flow evenly | Clogging |
| **Column oven or jacket** | Temperature control | Newer instruments can control column temperature, which affects the separation [2] | Temperature drift |
| **UV detector** | Lamp, flow cell, photodiode (Section 7.3) | Measures how much light the liquid absorbs; peptide bonds absorb at short UV wavelengths (general knowledge) | Lamp ageing, cell fouling, bubbles |
| **Conductivity / pH cells (optional)** | Small in-line probes | Show buffer composition and pH | Fouling, calibration drift |
| **Pressure transmitters** | Diaphragm strain-gauge sensors | Pump and column pressures (Section 7.4) | Drift, damage by overpressure |
| **Fraction collector or valve block** | Multi-way valve to several tanks | Directs liquid to a numbered tank or waste at set times | Cross-contamination between fractions |
| **Controller and software** | PLC/DCS and chromatography software | Runs the method, records the chromatogram [2] | Software faults, data integrity issues |

---

## 4. Operating principle

### 4.1 Reversed-phase separation
Reversed-phase HPLC uses a **nonpolar (oily) stationary phase** and a **water-based, moderately polar mobile phase**. More hydrophobic (oily) molecules are retained longer. Adding more water increases retention; adding more organic solvent such as acetonitrile shortens it. [2]

For a peptide: the crude mixture goes on the column in a water-rich liquid and sticks to the C18 beads. As the acetonitrile percentage rises, molecules let go and travel on, **in order of how oily they are**. Impurities that differ by even one amino acid or a small chemical change come off at slightly different times, which is what the system exploits.

### 4.2 Gradient elution
A gradient starts with a weak (aqueous) mobile phase and steadily raises the organic fraction. [2] In the patent's laboratory example: a 3-minute hold at 10% acetonitrile, then a linear gradient from 20% to 55% acetonitrile over 23 minutes, with 0.1% TFA throughout, on a C18 column with 10 µm particles. [1]

- Slope = (55 − 20) ÷ 23 ≈ **1.5 percentage points of acetonitrile per minute** (calculated).
- **Why 0.1% TFA?** It acts as an **ion-pairing agent**, which sharpens the peptide peaks (general knowledge).

```
 % acetonitrile (B)                                 peak = product comes off
  55 |                          ╱                      ↓
     |                      ╱                         ╭╮
     |                  ╱                         ___╱  ╲___    <- detector signal
  20 |    ___________╱                  baseline ___╱        ╲____
  10 |___╱ hold                                
     └─────────────────────────────────────► time
```

### 4.3 Particle size and pressure
Smaller particles give better resolution but need higher pressure, because backpressure rises with the inverse square of particle diameter. [2] Example (calculated): halving the particle size from 10 µm to 5 µm raises backpressure about four times.

### 4.4 Scale and flow
Column cross-section sets how much flow it handles. Flow = linear velocity × cross-section area. *Illustrative:* a 30 cm diameter column has area π × 15² ≈ 707 cm². At a linear velocity of 30 cm/h, flow = 707 × 30 ≈ 21,200 cm³/h ≈ **21 L/h** (calculated example).

### 4.5 Loading
Overloading a column blurs the peaks and merges the product with its impurities; underloading wastes solvent and time. The load is chosen as a compromise (general knowledge).

---

## 5. One full run, step by step

| Step | What happens | Pumps | Valves | Watching |
|---|---|---|---|---|
| 1 | **Equilibrate:** pump starting solvent mix through the column until baseline and pressure are stable | A and B at start ratio (e.g. 90% A) | Flow to waste | UV baseline, pressure, conductivity |
| 2 | **Load:** crude solution pumped onto the column head | Load pump | Inlet selects sample | UV (a small rise as unretained material passes), pressure |
| 3 | **Wash/hold:** run low organic percentage to wash out unretained material [1] | A, B | To waste | UV |
| 4 | **Gradient:** raise %B on a schedule [1] | A and B ratio slides | To waste until the peak | UV rising |
| 5 | **Collect fractions:** valve block switches to tank F1, F2… when the UV peak is passing | A, B | Tank valves | UV against thresholds |
| 6 | **Strip and regenerate:** high %B to remove strongly held material | B high | To waste | UV, pressure |
| 7 | **Re-equilibrate** for the next cycle | A, B | To waste | UV, pressure |
| 8 | **Analyse** each fraction on analytical HPLC; pool those that meet the target | — | — | Lab results |

```mermaid
flowchart LR
    E["Equilibrate"] --> L["Load crude"] --> W["Wash"] --> G["Gradient"] --> F["Collect fractions"] --> S["Strip and regenerate"] --> R["Re-equilibrate"] --> E
```

Several injections ("cycles") are usually needed because one column cannot hold the whole batch.

---

## 6. Connections

```mermaid
flowchart TB
    PWR["Electric power, explosion-rated"] --> SYS(("HPLC SYSTEM"))
    AIR["Compressed air<br/>for valve actuators<br/>and column piston"] --> SYS
    SOLA["Solvent A tank"] --> SYS
    SOLB["Solvent B tank<br/>acetonitrile"] --> SYS
    CRUDE["Crude peptide solution"] --> SYS
    SYS --> FR["Fraction tanks"]
    SYS --> WS["Waste solvent collection"]
    SYS --> CTRL["Controller, screen,<br/>data system"]
    VENT["Ventilation, vapour control"] --- SYS
```

- **Utilities:** electricity, compressed air, solvent supply, ventilation, cooling if the column is temperature controlled.
- **Process lines:** solvent feeds to pumps, pump outlets to mixer, mixer to column, column to detector and valves, valves to tanks.
- **Signals:** detector, pressure, conductivity and pH sensors to the controller; pump speed and valve commands from the controller.

---

## 7. Instrumentation

### 7.1 Pump flow (pump speed and flow measurement)
The pump's stroke rate sets the flow. Flow is checked by calibration (collecting liquid for a timed period and weighing it, general knowledge) or by an in-line flow meter. The controller commands pump speed over an analog or digital link, and the actual speed is fed back.

### 7.2 Gradient: how the mixing percentage is made and shown
The method states the gradient as "%B versus time." For each moment, the controller computes pump A and pump B flows: for example at a total flow of 21 L/h and 30% B, pump B runs at 6.3 L/h and pump A at 14.7 L/h (calculated example). The screen shows the **programmed** %B alongside a measured value if a **conductivity** or **refractive-index** cell is used to confirm the actual composition (general knowledge).

### 7.3 UV detector, from light to number to action

**Station 1, physical quantity.** How much ultraviolet light the liquid in the flow cell absorbs.

**Station 2, sensing element.** A **lamp** (commonly deuterium) emits UV light. A grating or filter selects the wavelength. The light passes through the **flow cell** (a small channel with quartz windows through which the column outflow flows) and lands on a **photodiode**. [2][3] UV-Vis is the most common HPLC detector, and photodiode-array versions also record a spectrum. [2]

**Physics: the Beer–Lambert law.** Absorbance A = ε·l·c, where ε is the absorption coefficient of the molecule, l the path length through the sample, and c the concentration. [3] Absorbance comes from transmittance, T = I/I₀, as A = −log₁₀(T). [3] Example: if only 10% of the light gets through, T = 0.1 and A = 1.0; if 1% gets through, A = 2.0 (calculated).

**Limits.** The straight-line relationship breaks down at high concentration and with scattering (for example from bubbles or particles). A range of 0.2–0.5 absorbance is described as ideal for linearity. [3] This matters in **preparative** work, because the product peak can be very concentrated. The practical fixes (general knowledge) are a **very short path-length flow cell**, a **less sensitive wavelength** (for example detecting at 280 nm instead of the stronger 215 nm), or a diverted small stream.

**Station 3, conditioning.** The photodiode's tiny current is amplified; the electronics compare it with a reference (lamp intensity or the clean-solvent baseline) to remove lamp drift, and compute absorbance.

**Station 4, signal out.** A digital signal to the controller, or an analog signal such as 4–20 mA scaled to an absorbance range (for example 0–2 AU, where 1.0 AU = 12 mA).

**Stations 5–6, number in the controller.** Converted to counts, scaled to absorbance units, filtered, and stored as a tag, together with time.

**Station 7, screen.** The **chromatogram**: absorbance on the vertical axis against time or volume on the horizontal; a peak for each component. [2] The screen also shows the live number, the programmed gradient, and the fraction markers.

**Station 8, action.** Collection rules use thresholds. Example (illustrative): *start collecting when absorbance rises above 20% of the expected peak height; stop when it falls below 20% on the falling edge.* When the rule is met, the controller opens the valve to the product tank.

```mermaid
sequenceDiagram
    participant COL as Column
    participant FC as UV flow cell
    participant DET as Detector electronics
    participant PLC as Controller
    participant HMI as Screen
    participant FV as Fraction valves
    COL->>FC: liquid flows through, product peak arrives
    FC->>DET: less UV light reaches the photodiode
    DET->>PLC: absorbance 0.80 AU as digital or 4-20 mA
    PLC->>HMI: draw chromatogram point
    PLC->>PLC: absorbance above start threshold
    PLC->>FV: switch from waste to tank F3
    COL->>FC: peak passes
    PLC->>FV: absorbance below stop threshold, back to waste
```

**Calibration and checks.** Wavelength accuracy and detector response are checked with reference solutions (general knowledge). The US rule is that instruments and gauges must be calibrated on a written schedule and failing ones not used. [4]

### 7.4 Pressure transmitters (pump and column pressure), from diaphragm to alarm

**Station 2, sensing element.** A thin diaphragm flexes under pressure. In a piezoresistive sensor, gauges bonded to it change resistance as they strain and are connected as a **Wheatstone bridge**; in a capacitive sensor the diaphragm movement changes capacitance. [5]

**Station 3.** Excitation and amplification; the source's example sensor uses laser-trimmed resistors for temperature compensation and an amplifier whose gain is set by a resistor. [5]

**Station 4.** A transmitter standardises the output (4–20 mA is the usual industrial choice; the source does not state a specific output standard, so this is general knowledge).

**Stations 5–7.** Scaled to bar or kPa and displayed with trends and alarm limits.

**Station 8, action.** Example limits (illustrative): *high alarm* at 80% of the column's maximum pressure, *high-high trip* at 95%, which stops the pumps. A steadily rising pressure over many runs points to a fouled column inlet. A sudden drop means a leak or a pump problem.

*Worked example (illustrative):* a transmitter spans 0–40 bar as 4–20 mA. At 12 mA: (12 − 4) ÷ 16 × 40 = **20 bar**.

*Types:* gauge, absolute, differential. [5] Pump head pressure is gauge; the pressure drop across a column is the difference between inlet and outlet sensors.

### 7.5 Conductivity (optional) and pH
A conductivity cell measures how well the liquid carries current between electrodes, which depends on dissolved ions; it checks the buffer is right (general knowledge). A pH probe works as described for the bioreactor in file 03, Section 5.7.

### 7.6 Temperature
A temperature probe and jacket (or oven) hold the column at a set temperature, using the Pt100 chain from file 03, Section 5.6.

---

## 8. Control

- **The method** is the recipe: flows, %B versus time, hold times, load volume, collection thresholds, pressure limits. It is stored under version control and approved before use.
- **Loops:** pump speed control (flow), pressure limit protection, optional temperature control.
- **Interlocks (examples):** no run starts without a valid column ID and an in-date column test; pumps stop on high-high pressure; solvent tank low-level prevents running dry (which would damage pump seals); leak sensor in the skid drip tray trips the system.
- **Alarms:** high pressure, detector lamp off or low energy, bubble detection, flow deviation, tank levels.
- **How a change is made.** An operator can run the approved method but cannot change fixed parameters. Changing the gradient or thresholds means a **method revision** through change control, approved by quality, since the purification step defines the impurity profile of the drug substance. This reflects the rule that production procedures must be approved by the quality control unit and that any deviation must be recorded and justified. [6]
- **Records:** the chromatogram, method version, column ID and fraction results are kept as part of the batch record. [7]

---

## 9. Cleaning, column care and maintenance

- **Between runs:** a high-organic strip step. **Between campaigns:** cleaning in place with cleaning solutions compatible with the packing; columns are stored in a defined solvent.
- **pH limits matter.** Bonded silica phases can be damaged below about pH 2 and silica itself dissolves above about pH 8, while hybrid or polymer particles tolerate extreme pH. [2] Because the mobile phase here contains TFA, columns are chosen to tolerate low pH (general knowledge).
- **Column life:** monitored by pressure, peak shape and recovery; replaced or repacked when performance falls.
- **Maintenance:** pump seals and check valves, lamp replacement, flow cell cleaning, sensor calibration, valve service.
- **Solvent handling:** acetonitrile is flammable and toxic; large volumes need hazardous-area rated equipment, containment and solvent recovery (general knowledge).

---

## 10. Qualification and rules

- **Calibration** of pressure, flow, UV wavelength and absorbance, temperature: on a written schedule. [4]
- **System suitability** (general knowledge): before using the system for a batch, a standard is run to show retention, resolution and peak shape meet limits. This is the working proof that the system performs on the day.
- **IQ/OQ/PQ:** installed correctly, operates through its ranges, and performs consistently.
- **Laboratory-type controls on analysis of fractions:** methods must show accuracy, sensitivity, specificity and reproducibility, and lab records must be complete and reviewed by a second person. [4][8]
- **Batch records** include equipment used, results and who did and checked each step. [7]
- **Written procedures** are approved by the quality unit. [6]

---

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **High pressure** | Pressure climbs; alarm | Stop; check frits, inlet filter, column fouling |
| **Air in a pump** | Flow error, pressure fluctuates, noisy baseline | Purge; check degassing; investigate leaks |
| **Gradient error** | Peak at the wrong time | Check pump flow calibration, solvent composition |
| **Peak splitting or tailing** | Misshapen peaks | Column bed void or overloaded; test column |
| **UV lamp ageing or dirty cell** | Low light, noisy baseline | Replace lamp, clean cell |
| **Detector saturation** | Flat-topped product peak | Shorter path, other wavelength |
| **Carry-over** | Peaks in a blank run | Better wash, check valves |
| **Wrong fraction collected** | Fraction fails analysis | Review thresholds; do not pool; deviation |
| **Leak** | Drip tray alarm | Stop; fix; solvent hazard response |

---

## 12. Variants and scale

- **Analytical HPLC:** columns 2.1–4.6 mm internal diameter and 30–250 mm long; microlitre injections; used for testing, not purifying. [2]
- **Preparative HPLC:** >10 mm to over 30 cm columns. [2]
- **Ultra-high-pressure (UHPLC):** up to about 120 MPa with particles below 2 µm. [2]
- **Displacement chromatography:** mostly used preparatively, giving consecutive pure zones recovered at higher concentration. [2]
- **Multicolumn countercurrent solvent gradient purification (MCSGP):** used for longer peptides to raise yield without losing purity, because many by-products look like the target. [9]
- **Detectors beyond UV:** mass spectrometry, refractive index, charged aerosol, electrochemical. [2]

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **HPLC / RP-HPLC** | High-performance liquid chromatography / reversed-phase version [2] |
| **Mobile phase / stationary phase** | The moving liquid / the packed beads |
| **C18** | Octadecyl chains bonded to silica [2] |
| **Gradient** | Planned change in solvent composition [2] |
| **Eluent** | The liquid leaving the column |
| **Retention time** | How long a molecule takes to leave the column [2] |
| **Chromatogram** | Detector signal against time [2] |
| **Check valve** | One-way valve inside a pump head |
| **Backpressure** | Resistance to flow of a packed column [2] |
| **Flow cell** | Detector channel the liquid passes through |
| **Absorbance (AU)** | −log₁₀ of transmitted fraction of light [3] |
| **Fraction** | A portion of the outflow collected separately |
| **Pooling** | Combining fractions that meet the purity target |
| **System suitability** | A check that the system performs as required before use |

## 14. Self-check questions

1. In reversed-phase HPLC, which molecules leave the column first, and why does increasing acetonitrile move molecules along?
2. For the patent's gradient (20% to 55% over 23 minutes), what is the slope per minute?
3. Why does halving the particle size roughly quadruple the backpressure?
4. At 21 L/h total flow and 30% B, what are the flows from pump A and pump B?
5. Light transmission through the flow cell is 5%. What is the absorbance? Is this a good range for linearity?
6. Describe the path from the photodiode to a valve opening to a fraction tank.
7. A pressure transmitter spans 0–40 bar. What current means 30 bar?
8. Why can the product peak on a preparative system distort the detector reading, and what are two fixes?
9. What is system suitability and why is it run before the batch?

---

## 15. Resources

All pages read on 29 Nov 2026.

1. **US Patent 12,304,938 B2, "Processes and intermediates for preparing tirzepatide"** (Google Patents; excerpt read): C18 column, 0.1% TFA, 3-minute hold then 20–55% acetonitrile gradient over 23 minutes. Laboratory example. https://patents.google.com/patent/US12304938
2. **Wikipedia, "High-performance liquid chromatography"**: instrument components, pumps and pressure ranges, columns and particles, C18, reversed-phase principle, gradient elution, detectors, preparative differences, UHPLC, displacement chromatography. https://en.wikipedia.org/wiki/High-performance_liquid_chromatography
3. **Wikipedia, "Beer–Lambert law"**: A = ε·l·c, transmittance, linearity limits. https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law
4. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§§ 211.160 calibration; method accuracy requirements). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
5. **Wikipedia, "Pressure sensor"**: diaphragm, piezoresistive and capacitive sensing, bridge, types. https://en.wikipedia.org/wiki/Pressure_sensor
6. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§ 211.100). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
7. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (§§ 211.188, 211.194). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
8. **US eCFR, 21 CFR Part 211 Subpart J** (§ 211.194, laboratory records reviewed by a second person): same page as source 7.
9. **Wikipedia, "Peptide synthesis"**: MCSGP for long peptides. https://en.wikipedia.org/wiki/Peptide_synthesis

### General knowledge (verify before formal use)

- Production-scale design: preparative pressure ranges, dynamic axial compression columns, fraction valve blocks, pulse dampers, degassers' role, load pumps.
- Why TFA is used (ion pairing), UV wavelengths for peptides (about 215–220 nm; 280 nm), fixes for detector saturation, and flow/gradient arithmetic examples.
- The sensor-chain explanations beyond what the sources state: detector electronics, 4–20 mA scaling examples, conductivity-cell principle, alarm limit examples.
- Control and interlock examples, method change control, system suitability, IQ/OQ/PQ, cleaning and storage practice, solvent hazards.
- The patent describes laboratory conditions; Lilly's production system is not public.
