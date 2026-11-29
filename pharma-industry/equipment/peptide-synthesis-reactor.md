# Peptide Synthesis Reactor: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 2 · Written 29 Nov 2026 · Follows the standard in [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. **Important:** the patent [1] describes laboratory-scale examples. The exact reactor Lilly uses is not public, so this file describes how such reactors are typically built and run.

---

## Contents

1. [Job](#1-job)
2. [Place in the process](#2-place-in-the-process)
3. [Anatomy and parts](#3-anatomy-and-parts)
4. [Operating principle](#4-operating-principle)
5. [One full cycle, valve by valve](#5-one-full-cycle-valve-by-valve)
6. [Connections](#6-connections)
7. [Instrumentation: every sensor, physics to screen](#7-instrumentation)
8. [Control](#8-control)
9. [Cleaning, changeover and maintenance](#9-cleaning-changeover-and-maintenance)
10. [Qualification and rules](#10-qualification-and-rules)
11. [Failure modes](#11-failure-modes)
12. [Variants and scale](#12-variants-and-scale)
13. [Glossary](#13-glossary) · 14. [Self-check](#14-self-check-questions) · 15. [Resources](#15-resources)

---

## 1. Job

Build a peptide **one amino acid at a time while it is anchored to tiny plastic beads**, repeating a wash-and-react cycle until the chain is complete. The reactor holds the beads, accepts reagents and solvents in the right order, lets them react, then **drains the liquid away while keeping the beads in**.

- **In:** resin beads, protected amino acids, activating reagents, piperidine solution, wash solvents, nitrogen.
- **Out:** the finished peptide chain still attached to the beads, plus a large volume of used solvent (waste).

---

## 2. Place in the process

```mermaid
flowchart LR
    RM["Raw materials<br/>tested and released"] --> R["PEPTIDE SYNTHESIS<br/>REACTOR"]
    R --> CL["Cleavage and<br/>precipitation"]
    CL --> HP["Preparative HPLC"]
    R -.->|"used solvent"| W["Waste solvent<br/>collection"]
```

---

## 3. Anatomy and parts

```
   nitrogen ─► [N2 valve]          vent ─► [condenser] ─► scrubber / solvent recovery
        reagent feed lines ─┐        │            ┌─ pressure transmitter PT1
                            ▼        ▲            │   rupture disc / relief valve
   ┌────────────────────────────────────────────────────────────────────────┐
   │  top head: drive motor + shaft seal       ports: feed, vent, sampling,   │
   │                                            temperature well, sight glass │
   │  ┌──────────────────────────────────────────────────────────────────┐   │
   │  │  JACKET (heat-transfer fluid in/out)                               │   │
   │  │      ● ● ●  resin beads swollen in liquid  ● ●                     │   │
   │  │    agitator blades (or nitrogen bubbling)    TW: temperature probe │   │
   │  │  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ filter plate (porous) ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒     │   │
   │  └──────────────────────────────────────────────────────────────────┘   │
   └───────────────────────────┬────────────────────────────────────────────┘
        load cells (LC) under the legs ─┘     │ bottom outlet valve BV
                                                ▼
                         UV flow cell (AT1) ► drain valve ► waste receiver
                                           pressure transmitter PT2 (across filter)
```

### Part by part

| Part | What it is and what it is made of | How it works and how it connects | How it fails |
|---|---|---|---|
| **Vessel** | A closed cylinder built from corrosion-resistant material such as glass-lined steel, special nickel alloys, or steel with a fluoropolymer lining, because the reagents include strong acid and aggressive solvents | Holds the beads and liquid; sized so beads, which swell in solvent, still have room to move | Lining cracks, corrosion, seal leaks |
| **Resin beads** | Cross-linked polymer beads about 50–100 µm across [2] | They must swell in solvent because synthesis happens inside the swollen bead [2]; the patent swells resin in DCM, then DMF [1] | Poor swelling, clumping, bead breakage from over-stirring |
| **Jacket** | A hollow shell around the wall | Heat-transfer fluid circulates, supplied by a temperature control unit; sets reaction temperature | Fouling, leaks, slow response |
| **Filter plate (frit)** | A porous disc in the base | Pores are smaller than the beads, so liquid drains and beads stay; vacuum or nitrogen pressure pushes liquid through | Clogging by fine bead fragments, which raises pressure drop |
| **Agitator** | A shaft with blades driven by a motor, or a design that mixes by bubbling nitrogen or rocking | Keeps beads suspended so reagent reaches all the beads; gentle design avoids grinding them | Seal leak, bead damage, dead zones |
| **Shaft seal** | A mechanical seal, often double, with a barrier fluid | Keeps solvents in and air and moisture out where the shaft passes through the head | Wear, leakage |
| **Bottom outlet valve** | An automated valve, for example a diaphragm or ball type, with an air actuator | Opens to drain liquid through the filter; controller commands it open or closed and a **position switch** confirms it | Sticking, leak-by |
| **Charge vessels and metering pumps** | Separate tanks (piperidine solution, wash solvent, activated amino acid) with pumps or pressure transfer | Deliver exact amounts in order; **amounts are confirmed by weight (load cells) or flow meter** | Pump wear, line blockage, wrong tank connected |
| **Nitrogen and vacuum lines** | Piping with valves and regulators | Nitrogen keeps oxygen and moisture out, pushes liquid, and dries the beads; vacuum helps drain and dry | Pressure loss, contamination of nitrogen |
| **Vent condenser** | A cooled heat exchanger on the vent | Condenses solvent vapour so it drains back or goes to recovery | Blockage, insufficient cooling |
| **Relief devices** | Rupture disc and/or relief valve | Open at a preset pressure to protect the vessel | Wrong setting, blocked discharge |
| **Sampling port** | A sealed port | Lets a small bead sample be taken for a **test cleavage** and analysis during the synthesis | Contamination, leaks |
| **Sight glass and light** | Window and lamp | Operator can see the slurry | Fouling |
| **Waste receiver** | A closed, vented tank | Collects all used solvent safely | Overfilling, static discharge |
| **Grounding and explosion protection** | Earthing straps, rated motors and instruments | Flammable solvents (DCM, DMF, isopropanol, MTBE [1]) make static sparks a hazard, so equipment is rated for the hazardous area | Failure to ground |

---

## 4. Operating principle

### 4.1 The chemistry the reactor serves

Solid-phase peptide synthesis works from the C-terminus toward the N-terminus. Each cycle consists of N-terminal deprotection, washing, coupling of the next protected amino acid, and washing. [2] Waste and excess reagent are removed simply by washing and filtering, so **no chromatography is needed between steps**. [2] That is why the reactor is essentially a **filter with a stirrer**.

Per-step efficiency matters hugely. At 99% per coupling a 26-residue peptide yields about 77% crude, but at 95% only about 25%. [2] For tirzepatide's 39 residues, 0.99³⁹ is about 68% and 0.98³⁹ is about 45% (calculated), which is why long peptides are often built from fragments and joined. [1][2]

### 4.2 The reagents

- **Deprotection:** Fmoc is removed with **20–50% piperidine in DMF**; [2] the patent uses 20% piperidine in repeated treatments (for example 3 × 30 minutes). [1]
- **Coupling:** the next amino acid is activated with a coupling reagent. DIC with an additive such as Oxyma, or onium reagents such as HATU, are used. [1][2] Couplings typically use a 2- to 10-fold excess of amino acid. [2] The patent uses DIC/Oxyma with 30-minute pre-activation, or HATU with DIEA for about 3 hours. [1]
- **Washes:** DMF between steps; at the end DCM, isopropanol and MTBE, then vacuum drying at about 40 °C. [1]

### 4.3 Why swelling and mixing matter
The reaction occurs *inside* the swollen bead, so liquid must soak in and reagents must diffuse through the polymer. Poor mixing or inadequate wash leaves unreacted sites, which become the look-alike impurities discussed in file 04.

---

## 5. One full cycle, valve by valve

The controller runs a **recipe** made of phases. This table shows one cycle, with the state of each device. (Illustrative layout; real equipment differs.)

| Step | Action | N2 in | Feed pump | Agitator | Bottom valve BV | Vacuum / N2 push | Watching |
|---|---|---|---|---|---|---|---|
| 1 | Add deprotection solution (20% piperidine in DMF [1]) | closed | ON, to target weight | OFF | closed | – | Load cells (weight), temperature |
| 2 | React: mix | closed | OFF | ON | closed | – | Temperature; timer (for example 30 min [1]) |
| 3 | Drain | – | OFF | OFF | open | push or vacuum | UV absorbance on drain line, pressure PT2 |
| 4 | Repeat steps 1–3 until UV signal falls to baseline | | | | | | UV trace |
| 5 | Wash with DMF, several times (the patent uses 5 washes [1]) | closed | ON/OFF | ON during contact | open to drain after each | push | Weight, pressure |
| 6 | Add activated amino acid | closed | ON | OFF | closed | – | Weight |
| 7 | Couple: mix | closed | OFF | ON | closed | – | Temperature; timer (for example up to 3 h for HATU [1]) |
| 8 | Drain, wash with DMF | – | – | – | open | push | UV, pressure |
| 9 | Go to next amino acid | | | | | | Cycle counter |

### The cycle as a flow

```mermaid
flowchart TB
    A["Charge piperidine solution<br/>to target weight"] --> B["Mix and hold<br/>set time"]
    B --> C["Open bottom valve<br/>drain through filter"]
    C --> D{"UV absorbance<br/>back to baseline?"}
    D -->|"no"| A
    D -->|"yes"| E["DMF washes"]
    E --> F["Charge activated<br/>amino acid"]
    F --> G["Mix and hold<br/>coupling time"]
    G --> H["Drain and DMF washes"]
    H --> I{"Last amino<br/>acid done?"}
    I -->|"no"| A
    I -->|"yes"| J["Final wash DCM, isopropanol, MTBE<br/>vacuum dry about 40 C"]
```

---

## 6. Connections

```mermaid
flowchart TB
    TCU["Temperature control unit<br/>circulating fluid"] --> JK["Jacket"]
    N2["Nitrogen supply"] --> RX
    VAC["Vacuum system"] --> RX
    SOLV["Solvent tanks<br/>DMF, DCM, others"] --> PUMPS["Metering pumps"]
    REAG["Reagent tanks<br/>piperidine solution,<br/>activated amino acids"] --> PUMPS
    PUMPS --> RX(("REACTOR"))
    JK --- RX
    RX --> UV["UV flow cell on drain line"]
    UV --> WASTE["Waste receiver"]
    RX --> COND["Vent condenser"]
    COND --> SCR["Scrubber or solvent recovery"]
    AIR["Compressed air<br/>for valve actuators"] --> RX
    PWR["Power: motor, instruments,<br/>explosion-protected"] --> RX
```

- **Utilities:** electricity (explosion-rated), nitrogen, vacuum, cooling/heating fluid, compressed air for valves, ventilation. 
- **Process lines:** reagent and solvent feeds in, drain line out, vent line.
- **Signals:** instrument cables to the control cabinet; valve command and position-feedback signals; motor drive signals. All meet in the controller (file 00, Section 2).

---

## 7. Instrumentation

Each sensor follows the eight-station chain from the standard. Four sensors matter most here.

### 7.1 Temperature (Pt100 in a thermowell)

Works exactly as in [file 03, Section 5.6](../03-mab-end-to-end-process-and-bioreactor.md): platinum element in a thermowell → 3-wire connection → transmitter → 4–20 mA → controller → screen → PID → jacket fluid. **What is different here:** the liquid is a solvent slurry, the setpoint is usually near room temperature (around 20–30 °C) with controlled warming for difficult couplings, and the sensor lives in a hazardous area, so it must be explosion-protected (general knowledge).

### 7.2 Weight (load cells), to meter reagents and know how much liquid is in the vessel

**Station 1, physical quantity.** The weight of the reactor and its contents.

**Station 2, sensing element: the strain-gauge load cell.** A load deforms a metal spring element. Fine wire or foil gauges bonded to it stretch or compress, and their electrical resistance changes. [3] Typically four gauges are wired as a **Wheatstone bridge** (two in tension, two in compression), which is balanced at zero load and gives a small output voltage when loaded. [3]

**Station 3, signal conditioning.** The bridge is powered by a stable **excitation voltage** (10 V is typical). [3] Sensitivity is rated in **mV per volt** at full load, typically 1–3 mV/V. [3] A cell rated 2 mV/V excited at 10 V gives 20 mV at full load. (The source gives a 2.96 mV/V × 10 V = 29.6 mV example. [3]) Because the output is so small, an **amplifier** boosts it. Six-wire cells have extra "sense" leads that let the instrument correct for cable resistance changes with temperature. [3]

**Station 4, transmitter or digital card.** Several cells under the vessel legs go into a **junction box** that adds their signals; a weighing transmitter amplifies, filters and sends a digital or 4–20 mA signal.

**Station 5, conversion to a number.** An analog-to-digital converter turns the amplified voltage into a count.

**Station 6, scaling.** The controller converts counts to kilograms using the **tare** (empty weight) and **span** (a known test weight) set at calibration.

*Worked example (illustrative):* four cells each rated 500 kg, total capacity 2,000 kg, 2 mV/V, 10 V excitation → full-scale 20 mV. The empty reactor plus fittings weighs 800 kg and reads 8 mV (800/2000 × 20). Adding 150 kg of piperidine solution raises the reading by 1.5 mV, to 9.5 mV. The controller scales this to 950 kg gross, subtracts the tare, and shows **150 kg added**.

**Station 7, screen.** Shows net weight, target weight, and a bar that fills as the pump runs.

**Station 8, action.** The recipe says "add 150 kg": the controller starts the feed pump and **stops it at the target weight**. A little before the target it may slow the pump to avoid overshooting.

**Calibration.** Test weights are applied in increments, ascending and descending, and the process repeated; recalibration is typically every 12 to 24 months. [3] Errors come from temperature, mounting friction, side forces from rigid pipework (a classic problem, so connections use flexible hoses), overload, moisture in cable connections, and low-end nonlinearity. [3]

### 7.3 Pressure (transmitters PT1 on the vessel, PT2 across the filter)

**Station 1:** pressure of gas or liquid. **Station 2, sensing element:** a thin diaphragm flexes under pressure. In a piezoresistive sensor, gauges on the diaphragm change resistance as they strain, usually in a Wheatstone bridge; in a capacitive sensor the diaphragm movement changes capacitance. [4] **Station 3:** bridge excitation and amplification, with temperature compensation (laser-trimmed resistors in the example sensor). [4] **Station 4:** a transmitter standardises the output, commonly 4–20 mA (general knowledge; the source does not specify the output standard). **Stations 5–7:** as for temperature, scaled to bar or kPa, displayed with alarm limits. **Station 8:** for example, if the pressure drop across the filter plate rises above its limit, the recipe pauses or reduces nitrogen push, and a blockage alarm is raised; if vessel pressure exceeds the safety limit, gas feeds are cut off by an interlock, and the relief device is the last defence.

*Types:* gauge (relative to atmosphere), absolute, and differential (difference between two inputs). [4] The filter's pressure drop is measured with a differential sensor or two gauge sensors compared.

### 7.4 In-line UV on the drain line (AT1): has the deprotection finished?

When Fmoc is removed it leaves as a species that **absorbs UV light strongly**, so the UV absorbance of the draining liquid tells how much is still coming out. [2]

- **Station 2, sensing:** a lamp, a **flow cell** with quartz windows (the drain liquid flows through it) and a photodiode. Less light reaches the photodiode when more absorbing molecules are present. The relationship is the **Beer–Lambert law**, A = ε·l·c, with absorbance from transmittance A = −log₁₀(I/I₀). [5] The law is most reliable at modest absorbance (a range of about 0.2–0.5 is described as ideal for linearity) and fails at high concentrations. [5] For this reason, flow cells with short path lengths or diluted streams are used for strongly absorbing liquids (general knowledge).
- **Stations 3–6:** photodiode current → amplifier → absorbance value → digital or 4–20 mA signal → controller scaling (for example 0–2 AU mapped to 4–20 mA; 0.5 AU = 8 mA).
- **Station 7, screen:** an absorbance trace that peaks as the cap-removal products drain and then returns toward baseline.
- **Station 8, action:** the recipe's rule, such as "repeat deprotection until absorbance is below threshold on two consecutive drains," then moves on. Automated synthesizers use exactly this idea. [2]

(A deeper treatment of the UV detector itself is in [preparative-hplc-system.md](preparative-hplc-system.md).)

### 7.5 Other instruments

Agitator speed (tachometer on the drive), valve **position feedback** (limit switches), level switches in charge vessels and the waste tank, **gas detectors** for flammable vapour in the room, and oxygen sensors on the nitrogen blanket (general knowledge).

---

## 8. Control

- **Sequence control.** The batch recipe is divided into **phases** (charge, mix, drain, wash, couple…), each with defined inputs, a timer, and exit conditions. Standard batch-control practice organises recipes this way (general knowledge).
- **Loops.** Temperature PID on the jacket; weight-based dosing (open-loop pump with weight stop); pressure limit control on nitrogen push; agitator speed control through the drive.
- **Interlocks (examples).** Bottom valve cannot open while the feed pump runs; agitator cannot start with the resin level below the blades; feeds stop on high vessel pressure; drain stops on waste-receiver high level.
- **Alarms.** High and low temperature, high pressure, high pressure drop across the filter, UV signal failure (live-zero fault on the 4–20 mA line), valve position mismatch.
- **How a change is made.** The operator changes a recipe parameter (for example the number of deprotection repeats) only through a controlled change: a qualified person edits the recipe version, it is approved by quality, and the new version is loaded. The controller then follows the new values. This respects the rule that production procedures must be approved by the quality unit and deviations must be recorded and justified. [6]
- **Records.** Weights, times, temperatures and UV traces are stored in the historian and referenced in the batch record, which documents each significant step, the equipment used and who performed and checked it. [7]

---

## 9. Cleaning, changeover and maintenance

- **Between batches (general knowledge):** solvent rinses (including the same solvents used in the process), then appropriate cleaning agents, followed by verification (analysis of the final rinse or a swab). **Cleaning validation** shows that the method removes the previous product to a defined limit.
- **Dedicated product equipment** is common for potent peptides to reduce carry-over risk.
- **Maintenance:** seal replacement, frit inspection and cleaning, valve diaphragms, calibration of every instrument on a schedule (see Section 10).
- **Safety during maintenance:** purging flammable vapour with nitrogen, lock-out of energy sources, hazardous-area work rules.

---

## 10. Qualification and rules

- **Calibration.** Instruments and gauges must be calibrated on a written schedule, and any that fail their specifications may not be used. [8]
- **Written procedures and deviations.** Production and process control procedures must be written, approved by the quality control unit, followed and documented at the time; any deviation must be recorded and justified. [6]
- **Records.** Master and batch records, as described in file 02. [7]
- **Qualification stages (general knowledge):** *installation qualification* (it is built and connected as designed), *operational qualification* (it works across its operating ranges), and *performance qualification* (it works consistently making product). Each has a protocol and a signed report.
- **Facility rules.** Buildings must be suited to prevent mix-ups and contamination. (File 02 and 21 CFR 211 Subpart C.)

---

## 11. Failure modes

| Problem | What you see | What happens next |
|---|---|---|
| **Clogged filter plate** | Rising pressure drop at PT2, slow drain | Alarm; stop; investigate; may clean or replace the plate |
| **Incomplete deprotection** | UV trace fails to return to baseline | Recipe repeats deprotection; if it continues, a deviation is raised |
| **Poor coupling** | Test cleavage shows deletion sequences | Repeat coupling or adjust conditions through change control |
| **Weight sensor fault** | Reading frozen or erratic; mounting or cable fault | Dosing stops; verify with test weights; deviation |
| **Pump failure** | Weight rises slower than expected | Timeout alarm |
| **Solvent leak or flammable vapour** | Gas detector alarm | Emergency procedures; ventilation; shutdown |
| **Seal leak** | Solvent at the shaft, or air ingress | Shut down, replace seal |
| **Temperature excursion** | Alarm | Investigate impact on the batch |
| **Valve stuck** | Position feedback does not match command | Interlock halts the sequence |

---

## 12. Variants and scale

- **Benchtop automated synthesizers:** small reaction vessels with built-in reagent bottles; the patent's synthesizer method is of this type. [1]
- **Batch filter-reactors** (this file): pilot to production.
- **Continuous-flow SPPS:** reagents are pumped through a packed bed; cycle times of 30 seconds to 6 minutes are reported, with inline UV/Vis and variable-bed-flow designs that can detect on-resin aggregation. [2]
- **Scale limits:** stepwise synthesis is practical for roughly 2–40 residues, occasionally 50; longer peptides use segment condensation such as native chemical ligation. [2] Tirzepatide's 39 residues sit near the practical limit of stepwise assembly, consistent with the patent's fragment-based routes. [1]

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Frit / filter plate** | Porous plate that holds beads and lets liquid pass |
| **Swelling** | Beads soaking up solvent so reagents can get inside |
| **Deprotection / coupling** | Remove cap / attach next amino acid [2] |
| **Excitation voltage** | Voltage that powers a load-cell bridge [3] |
| **mV/V** | Load cell sensitivity per volt of excitation [3] |
| **Tare / span** | Zero offset / known-load calibration |
| **Differential pressure** | Pressure difference between two points [4] |
| **Beer–Lambert law** | Absorbance = ε × path length × concentration [5] |
| **Interlock** | Logic that blocks an unsafe action |
| **Phase / recipe** | Defined block of a batch sequence / the full sequence |
| **IQ/OQ/PQ** | Installation / operational / performance qualification |

## 14. Self-check questions

1. Why is a peptide synthesis reactor described as "a filter with a stirrer"?
2. Which part keeps the beads in while liquid drains, and what would signal that it is clogging?
3. A load cell rated 2 mV/V is excited at 10 V and carries half its rated load. What is its output?
4. Why do the vessel's load cells have flexible hoses attached to the vessel?
5. How does the UV signal decide whether to repeat the deprotection? What law links the signal to the amount of material?
6. Explain the difference between a gauge, absolute and differential pressure sensor and say which is used across the filter.
7. List four interlocks that protect this reactor.
8. Why does the efficiency per cycle matter so much for a 39-residue peptide?

---

## 15. Resources

All pages read on 29 Nov 2026.

1. **US Patent 12,304,938 B2, "Processes and intermediates for preparing tirzepatide"** (Google Patents; excerpt read): resins, 20% piperidine/DMF deprotection, DIC/Oxyma and HATU coupling, washing and drying steps, fragment-based routes. Laboratory-scale. https://patents.google.com/patent/US12304938
2. **Wikipedia, "Peptide synthesis"**: SPPS principles, resins, Fmoc/Boc chemistry, coupling reagents, UV monitoring, continuous-flow SPPS, practical size limits, yield examples. https://en.wikipedia.org/wiki/Peptide_synthesis
3. **Wikipedia, "Load cell"**: strain gauges, Wheatstone bridge, excitation, mV/V, wiring, calibration, errors. https://en.wikipedia.org/wiki/Load_cell
4. **Wikipedia, "Pressure sensor"**: piezoresistive and capacitive sensing, gauge, absolute and differential types, accuracy. https://en.wikipedia.org/wiki/Pressure_sensor
5. **Wikipedia, "Beer–Lambert law"**: A = ε·l·c, transmittance and limits. https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law
6. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§ 211.100). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
7. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (§ 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
8. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§ 211.160 calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- The exact construction, materials, sizes and operating values of commercial peptide synthesis reactors, and that Lilly's real reactor is not public.
- Descriptions of each part (frit, seals, condenser, relief devices, explosion protection), the valve table and recipe phases, interlocks and alarms, and the control and change process.
- Instrument details not covered by the sources: six-wire load-cell correction use in this setting, the numerical load-cell and UV-scaling examples, 4–20 mA output for pressure and weighing transmitters, gas and oxygen detectors.
- Cleaning, cleaning validation, dedicated equipment, and IQ/OQ/PQ.
