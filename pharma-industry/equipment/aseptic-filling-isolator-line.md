# Isolator and Aseptic Filling Line: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 6 (also the final steps of the antibody process in file 03) · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. Lilly's actual filling line is not public. This file describes how aseptic filling lines in isolators are typically built and run, using the FDA aseptic processing guidance and EU/Health Canada Annex 1 as the rule sets.

**Note on the FDA guidance:** I could read only the first part of the guidance text (up to about 100,000 characters); the final part, which covers isolator details in its appendix, was not read. [1]

---

## Contents

1. [Job](#1-job) · 2. [Place in the process](#2-place-in-the-process) · 3. [Anatomy and parts](#3-anatomy-and-parts) · 4. [Operating principle](#4-operating-principle) · 5. [One full run, step by step](#5-one-full-run-step-by-step) · 6. [Connections](#6-connections) · 7. [Instrumentation](#7-instrumentation) · 8. [Control](#8-control) · 9. [Cleaning, decontamination and maintenance](#9-cleaning-decontamination-and-maintenance) · 10. [Qualification and rules](#10-qualification-and-rules) · 11. [Failure modes](#11-failure-modes) · 12. [Variants and scale](#12-variants-and-scale) · 13. [Glossary](#13-glossary) · 14. [Self-check](#14-self-check-questions) · 15. [Resources](#15-resources)

---

## 1. Job

Put an exact dose of **sterile liquid medicine** into sterile containers and seal them, **without letting a single microbe in**. A sterile injectable cannot be sterilised after filling in many cases (for example, proteins and peptides are heat-sensitive), so sterility depends on keeping the whole process clean from the sterilising filter to the sealed container. This is **aseptic processing**.

- **In:** sterile-filtered bulk solution; sterile empty containers (vials, syringes or cartridges) and stoppers.
- **Out:** filled, stoppered, sealed containers ready for inspection.

---

## 2. Place in the process

```mermaid
flowchart LR
    CP["Compounded solution"] --> SF["Sterilising filter<br/>0.2 micron"] --> FL["ISOLATOR AND<br/>FILLING LINE<br/>this file"] --> CR["Capping or crimping"] --> VI["Visual inspection"] --> AS["Pen assembly,<br/>label, pack"]
```

---

## 3. Anatomy and parts

```
              HEPA filter ceiling: unidirectional air flows DOWN (about 0.45 m/s [1])
        ┌───────────────────────────────────────────────────────────────────────────┐
        │ ░░░░░░░░░░░░░░░░░░░ HEPA filters ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
        │    ↓          ↓            ↓             ↓             ↓                  │
        │  [infeed]   [filling]    [stoppering]   [outfeed]                         │
  RTP ─►│ containers► needles ───► stopper ─────► to capping                        │
 port   │   on belt   ┌─pump─┐     placement                                        │
        │             │tube  │◄──── sterile filtered product line from outside      │
        │  ◯ glove    └──────┘                                         ◯ glove      │
        │  ports (sleeves with gloves for interventions)   checkweigher (load cell) │
        │ ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ low-level air return ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
        └───────────────────────────────────────────────────────────────────────────┘
        ▲ differential pressure sensor (DP): isolator is at higher pressure than the room
        ▲ particle counter probe at the filling point, microbial sampling ports
```
*Simplified; real lines vary by supplier and container.*

### Part by part

| Part | What it is | How it works and connects | How it fails |
|---|---|---|---|
| **Isolator enclosure** | A sealed chamber (stainless steel with glass or rigid panels), operated through gloves, containing the critical zone | Separates the product from the operators and the room; interventions are done through **glove ports**; isolators should be used where possible to reduce critical interventions into grade A [2] | Glove pinholes, seal leaks, panel cracks |
| **HEPA filter ceiling** | High-efficiency particulate air filters over the working zone | Air is blown through filters and moves **in one direction** (unidirectional) across the filling area, sweeping particles away; typical velocity 0.45 m/s with a ±20% range is cited; an intact HEPA filter retains at least 99.97% of particles larger than 0.3 µm [1] | Filter leak, blocked filter, uneven airflow |
| **Air handling unit and fans** | Fans, ducts, return air path | Circulate and condition air and keep pressure relationships; connected to the building's controls | Fan failure, damper drift |
| **Pressure control** | Dampers and sensors | The isolator is held at **positive pressure** relative to the surrounding room so air leaks outward rather than inward; the FDA guidance describes positive pressure differentials of roughly 10–15 Pa between rooms of different classification [1] | Differential lost, door left open |
| **Decontamination system** | Typically a vaporised hydrogen peroxide generator with injection and aeration lines (general knowledge) | Decontaminates the interior surfaces before production; the holding time for a decontaminated environment must be defined and validated [2] | Incomplete distribution, residue |
| **Transfer ports** | Rapid transfer ports (RTP), or a decontamination tunnel for passing in materials | Let sterile materials in without opening the isolator to the room; materials entering higher-classified areas should be disinfected or sterilised [1] | Door seal failure |
| **Infeed and conveyor** | Belt, star wheel or nests that carry containers | Moves containers to the fill station gently, without disturbing airflow | Jams, tipped containers |
| **Container preparation** (upstream) | Washers, depyrogenation tunnels (hot air) or pre-sterilised ready-to-use nests | Delivers clean, sterile, endotoxin-free containers | Poor depyrogenation |
| **Product line and filling pumps** | Sterilised tubing and **pumps**: peristaltic, rotary piston or time-pressure types (general knowledge) | Takes sterile-filtered product from the supply vessel and meters an exact dose; connections after the final sterilising filter should be aseptic, such as intrinsic sterile connection devices [2] | Dose drift, tubing wear, bubbles |
| **Filling needles / nozzles** | Stainless needles that dip into containers | Deliver the dose without splashing; often retract as filling proceeds | Dripping, clogging |
| **Stopper hopper and feeder** | Bowl with vibratory feed and a track | Delivers sterile stoppers to the placement unit | Jams, stopper damage |
| **Stoppering unit** | Mechanical or vacuum placement | Seats the stopper to close the container | Misplaced or skewed stoppers |
| **Checkweigher** | A weighing cell under a short conveyor (or sampling scale) | Weighs containers before and after fill; feeds back to the pump (Section 7.1) | Drift, vibration |
| **Capping / crimping** | Aluminium crimp or other closure, often just outside the isolator | Seals the stopper permanently | Loose caps |
| **Particle counter** | A laser light-scattering counter | Counts particles in the critical zone continuously (Section 7.3) | Probe blockage, drift |
| **Microbial monitors** | Settle plates, contact plates, active air samplers, glove prints | Show whether microbes are present [1] | Missed organisms, contamination from sampling |
| **Differential pressure sensors** | Diaphragm sensors with low range | Monitor the pressure difference between spaces (Section 7.2) | Drift |
| **Controller and screen** | PLC and HMI | Runs recipes, interlocks and alarms | Software faults |

---

## 4. Operating principle

### 4.1 Protect the critical zone
The **critical area** is where sterile product, containers and closures are exposed. The FDA guidance describes it as ISO 5 (formerly Class 100): no more than **3,520 particles per cubic metre** at 0.5 µm and larger, measured within about a foot of the work site, with unidirectional HEPA airflow sweeping particles away and normally no microbial contaminants in air monitoring. [1] Supporting areas next to the filling line should be at least ISO 7 (or ISO 6), or the whole filling room kept at ISO 5. [1]

### 4.2 Four protections working together
1. **Clean air**: HEPA-filtered, moving one way, at positive pressure. [1]
2. **Barrier**: the isolator walls and gloves keep people (the main source of contamination) away from open product. Minimise personnel entries, transfers and interventions; automation and sterilise-in-place can reduce manual manipulations. [1]
3. **Sterile surfaces**: everything product-contacting is sterilised (steam, hydrogen peroxide, or supplied sterile).
4. **Sterile product**: the product passes through a sterilising-grade filter just before filling.

### 4.3 Filling accuracy
Filling is a **volume** (or weight) control problem. The dose per container must be inside tolerance; the control loop is checkweigher → controller → pump setting.

### 4.4 The sterilising filter
Sterilising-grade membrane filters (0.2 µm) retain bacteria. The guidance recommends validating with a microbial challenge at worst-case conditions; *Brevundimonas diminuta* is a common challenge organism, with at least 10⁷ organisms per cm² of effective filter area. Integrity testing after filtration detects leaks or perforations, and a sterilising filter should generally be discarded after a single lot unless repeated use is justified. [1] Annex 1 adds that sterilising filters should be integrity-tested before use (**PUPSIT**, pre-use post-sterilisation integrity test) and after use. [2]

---

## 5. One full run, step by step

```mermaid
flowchart TB
    S1["1. Prepare and sterilise product path<br/>filters, tubing, pumps"] --> S2["2. Decontaminate isolator<br/>hold and aerate"]
    S2 --> S3["3. Bring in sterile containers<br/>stoppers and tools via transfer ports"]
    S3 --> S4["4. Check environment<br/>pressures, airflow, particle counts"]
    S4 --> S5["5. Set up and calibrate fill weight<br/>start filling"]
    S5 --> S6["6. Fill, stopper, check weights<br/>continuous monitoring"]
    S6 --> S7["7. Transfer out to capping<br/>and inspection"]
    S7 --> S8["8. End of run: line clearance,<br/>reconciliation, samples,<br/>clean down"]
```

| Step | What happens | What is watched |
|---|---|---|
| 1 | Product path sterilised or presterilised single-use assembly installed; sterilising filter integrity tested before use [2] | Filter test result |
| 2 | Isolator decontaminated, then aerated until residue is below limits | Cycle parameters, indicators |
| 3 | Containers, stoppers and tools passed in through transfer ports | Port interlocks, door status |
| 4 | Environmental readings must be in range before filling is allowed | Differential pressure, air velocity, non-viable particle counts |
| 5 | Pump set up; first containers weighed; settings trimmed | Checkweigher |
| 6 | Continuous fill with a weight check on every container or a statistically based sample; stopper placed; microbial and particle monitoring continues | Fill weights, pressures, particle counts, alarms |
| 7 | Filled containers leave through a controlled transfer to capping; partly stoppered product for freeze-drying is moved under grade A protection (not applicable to a liquid pen cartridge) [1][2] | Container integrity |
| 8 | Reconcile counts, remove leftovers, collect samples, clean | Records |

---

## 6. Connections

```mermaid
flowchart TB
    BULK["Bulk product tank<br/>with sterilising filter"] --> PIPE["Sterile product line"]
    PIPE --> ISO(("ISOLATOR AND<br/>FILLING LINE"))
    CONT["Sterile containers"] --> ISO
    STOP["Sterile stoppers"] --> ISO
    HEPA["HEPA air supply and return"] --> ISO
    DECON["Decontamination generator"] --> ISO
    PWR["Electric power"] --> ISO
    AIR["Compressed air filtered<br/>for valves and actuators"] --> ISO
    ISO --> OUT["Filled containers<br/>to capping"]
    ISO --> MON["Monitoring: pressure,<br/>particles, microbes"]
    MON --> PLC["Controller, screen,<br/>data records"]
```

- **Utilities:** electricity, HEPA-filtered air, compressed air (gases that touch sterile surfaces go through sterile membrane filters that are kept dry and integrity tested [1]), decontamination agent, cooling or heating if needed, vacuum for stoppering in some designs.
- **Process lines:** sterile product line from the filter; container and stopper paths.
- **Signals:** sensors and counters to the controller; pump and conveyor commands out.

---

## 7. Instrumentation

### 7.1 Fill weight (checkweigher with a load cell): from weight to pump adjustment

**Station 1:** the mass of a filled container (for example, 0.5 mL of an aqueous solution weighs roughly 0.5 g). **Station 2:** a small strain-gauge **load cell**. A load deforms its metal spring element, gauges bonded to it stretch or compress and change resistance, and these are connected in a Wheatstone bridge that is balanced at zero load. [3] **Station 3:** the bridge is powered by an excitation voltage (for example 10 V); output is rated in mV/V, typically 1 to 3 mV/V at full load. [3] **Station 4–6:** an amplifier and converter digitise the tiny voltage; the controller applies tare (empty container) and span (calibration with a certified test weight) to show grams, and filters out vibration. **Station 7:** the screen shows each container weight, a running trend, the target and limits. **Station 8, action:** a rule such as *"if the average of the last 10 containers drifts more than 1% from target, adjust the pump stroke by a small step; if any container is outside limits, reject it and alarm."* **Calibration:** test weights applied in increments, repeated, and the cell recalibrated typically every 12 to 24 months. [3]

*Worked example (illustrative):* target net weight 0.500 g, limits ±2%, i.e. 0.490–0.510 g. A container reads 0.512 g: it is rejected, the pump may be trimmed down by a small correction, and the event is logged.

### 7.2 Differential pressure (room-to-room and isolator-to-room)

**Station 1:** a small pressure difference, about 10–15 Pa. [1] **Station 2:** a sensitive **differential pressure sensor** with a thin diaphragm between two ports; pressure difference flexes the diaphragm, changing the resistance of strain gauges (piezoresistive) or the capacitance (capacitive). [4] **Station 3:** bridge and amplification with temperature compensation. [4] **Station 4:** a transmitter standardises the output (4–20 mA is common; the source does not specify output standards, so this is general knowledge). **Stations 5–7:** scaled to pascals, displayed with trend and alarm limits. FDA expects pressure differentials to be monitored continuously and alarms investigated. [1] **Station 8, action:** a fan speed or damper control loop holds the setpoint; if the differential falls below the alarm limit, filling is stopped or flagged, and an investigation follows.

*Worked example (illustrative):* a differential transmitter spans 0–50 Pa as 4–20 mA. A signal of 8 mA = (8 − 4)/16 × 50 = **12.5 Pa**. A reading of 6 mA is 6.25 Pa, which would trigger a low-pressure alarm if the limit were 10 Pa.

### 7.3 Particle counter (laser light scattering): from a particle to a count

**Station 1:** airborne particles in the critical zone. **Station 2, sensing:** a pump draws air at a known rate (for example 28.3 L/min, which is one cubic foot per minute, general knowledge) through a sampling probe into the counter. A **laser** beam crosses the sample stream; each particle that passes **scatters** light. A detector (photodiode) catches the flash, and **the brighter the flash, the bigger the particle** (general knowledge). **Station 3:** each pulse is measured and sorted by size into channels (≥0.5 µm, ≥5 µm). **Stations 4–6:** counts are totalled over the sampled volume and converted to **particles per cubic metre**. **Station 7:** shown against limits: the ISO 5 limit of 3,520 particles per cubic metre at ≥0.5 µm. [1] **Station 8:** a limit exceedance during filling triggers an alarm and an investigation; the sensor is continuously monitored during aseptic operations. [1] *Worked example:* if 2 counts of ≥0.5 µm particles are recorded in a one-minute sample of 28.3 L (0.0283 m³), the equivalent count is 2 ÷ 0.0283 ≈ **71 per cubic metre**, far below 3,520.

### 7.4 Airflow velocity and HEPA integrity
Airflow velocity is measured near the filters with an **anemometer** (hot-wire or similar) to confirm the typical 0.45 m/s ±20% range. [1] HEPA filters are **leak tested** at installation and at set intervals (the guidance suggests twice a year for the aseptic room): an aerosol is introduced upstream and the downstream side is scanned; a reading of 0.01% of the upstream challenge indicates a significant leak and calls for filter replacement or repair. [1]

### 7.5 Temperature and humidity
Standard sensors (the RTD chain in file 03, Section 5.6) monitor isolator temperature and humidity; they matter for operator comfort, gloves, and for decontamination cycle control (general knowledge).

### 7.6 Glove integrity
Gloves are inspected visually and tested for leaks (pressure-hold tests with a dedicated tester) at defined frequencies (general knowledge). Glove prints are taken for microbial monitoring: sample operators' gloves daily or per lot; don't sanitise gloves just before sampling. [1]

### 7.7 Other instruments
Stopper and container presence sensors (optical or proximity), pump position encoders, valve position switches, door interlocks, and decontamination sensors such as hydrogen peroxide concentration sensors (general knowledge).

---

## 8. Control

- **Recipe and format parts.** The line is configured for each container and fill size ("format parts" changed during changeover); the recipe sets fill volume, speed and limits.
- **Loops.** Pressure control (fans and dampers), airflow control, fill-weight feedback to the pump, temperature of the decontamination cycle.
- **Interlocks (examples).** Filling cannot start unless the isolator differential pressure is in range, the decontamination cycle is complete and aerated, the filter integrity test is recorded as passed, and doors and ports are closed. Door opening or glove-port interventions that breach the barrier are logged.
- **Alarms.** Low differential pressure, low airflow, particle limit exceeded, fill weight out of limit, pump failure, container jam, stopper hopper empty.
- **How a change is made.** An operator can adjust a fill-weight trim within approved limits as part of the procedure, but cannot change limits or recipe values; those need a controlled change approved by quality. Reflecting the rule that production procedures are approved by the quality control unit and deviations must be recorded and justified. [5]
- **Interventions.** Any stoppage that needs a hands-in-glove intervention must be defined and included in the **media fill** (aseptic process simulation). [2]
- **Records.** Pressures, counts, weights, alarms, who did what; all go to the batch record. [6]

---

## 9. Cleaning, decontamination and maintenance

- **Between runs:** the isolator is cleaned and its interior is decontaminated again before the next run, with defined hold times. [2]
- **Product path:** single-use sterile assemblies are discarded; stainless parts are cleaned and sterilised (steam).
- **Maintenance:** HEPA integrity tests twice a year in the aseptic room as suggested [1], gloves and sleeves replaced on schedule, pump tubing replacement, sensor calibration, door and port seals.
- **Personnel:** even with an isolator, people work close by. The guidance expects sterile, non-shedding gowns, qualification of gowning with microbial sampling, and minimal movement near the critical area. [1]
- **Drains:** drains are generally inappropriate in classified areas other than ISO 8. [1]

---

## 10. Qualification and rules

| Topic | Requirement or practice |
|---|---|
| **Aseptic process validation** | Written procedures for sterile drug products must include validation of all aseptic and sterilisation processes. [7] |
| **Facility air** | Aseptic processing: an air supply filtered through HEPA filters under positive pressure. [8] |
| **Media fills (process simulations)** | Initial qualification includes at least three consecutive successful runs; routine requalification is semi-annual; all personnel who enter the aseptic room participate at least once a year; incubate units at least 14 days at 20–35 °C; acceptance criteria depend on run size (for more than 10,000 units, one contaminated unit triggers an investigation and two trigger revalidation; under 5,000 units, one is cause for revalidation). [1] |
| **Environmental monitoring** | Continuous monitoring of pressures and conditions, investigation of excursions and adverse trends. [1] |
| **Sterilising filter** | Challenge validation, integrity test after use, and PUPSIT. [1][2] |
| **Closed systems** | Designed to reduce manual manipulation; connections after the sterilising filter should be aseptic; systems at risk of integrity loss should be in grade A. [2] |
| **Calibration** | Instruments calibrated on a written schedule; failing instruments not used. [9] |
| **Sterility and pyrogen tests** | Required for products purporting to be sterile or pyrogen-free. [9] |
| **Batch records** | Document significant steps and equipment; quality unit reviews before release. [6] |

---

## 11. Failure modes

| Problem | What you see | What happens next |
|---|---|---|
| **Low isolator pressure** | Differential alarm | Stop filling; assess product impact; investigate |
| **Glove leak** | Glove test fails or microbial hit | Quarantine affected product; replace glove; investigation |
| **Particle limit exceeded** | Counter alarm | Stop; assess; investigate source |
| **Fill weight drift** | Trend creeps toward limit | Pump trim; if not corrected, stop |
| **Needle drip or bubbles** | Weight scatter | Adjust, replace tubing |
| **Container jam** | Line stops | Intervention through gloves (included in media fill) [2] |
| **Failed filter integrity test** | Test fails before or after use | Do not use, or do not release product; investigation |
| **Media fill contamination** | Growth in incubated units | Investigation and revalidation per criteria [1] |
| **Decontamination cycle abort** | Cycle alarm | Repeat; production waits |
| **Sensor drift** | Calibration check fails | Impact assessment of readings since last good calibration |

---

## 12. Variants and scale

- **Isolator versus restricted-access barrier system (RABS):** RABS uses a rigid barrier with gloves but with a less closed environment than an isolator; the FDA guidance text I read did not cover RABS, [1] and Annex 1 refers to RABS and isolators together. [2] Isolators are generally considered to give a stronger separation (general knowledge).
- **Blow-fill-seal:** the machine forms, fills and seals plastic containers in one aseptic operation; aseptic BFS requires grade A critical zones. [2]
- **Single-use, closed filling systems** with pre-sterilised assemblies reduce cleaning and open manipulation. [2]
- **Speed and scale:** from small clinical lines (hundreds of units per hour) to commercial lines of many thousand containers per hour (general knowledge).
- **Prefilled syringes, cartridges and vials** differ in stopper handling (plunger insertion versus stopper seating). The tirzepatide label specifies pens and vials, [10] but does not state the primary container type inside the pen.

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Aseptic processing** | Handling sterile product so it stays sterile |
| **Isolator** | Sealed barrier enclosure with glove ports |
| **RABS** | Restricted-access barrier system |
| **Critical area / ISO 5** | The area where sterile product is exposed; ≤3,520 particles/m³ at ≥0.5 µm [1] |
| **HEPA** | High-efficiency particulate air filter, ≥99.97% at 0.3 µm [1] |
| **Unidirectional airflow** | Air moving in parallel streams in one direction [1] |
| **Positive pressure differential** | Higher pressure in the cleaner space [1] |
| **PUPSIT** | Pre-use post-sterilisation integrity test for sterilising filters [2] |
| **Media fill** | Process simulation using growth medium instead of product [1] |
| **Checkweigher** | Scale that weighs each filled container |
| **Load cell** | Strain-gauge weight sensor [3] |
| **Differential pressure** | Pressure difference between two spaces [4] |
| **Light scattering** | How a particle flashes in a laser beam to be counted |
| **Grade A** | EU/Annex 1 highest cleanliness grade for critical zones [2] |
| **Bioburden** | Number of microbes present before sterilisation |

## 14. Self-check questions

1. Why can't many injectable medicines be sterilised after filling, and what does aseptic processing do instead?
2. What are the four protections that work together to keep the critical zone clean?
3. State the particle limit for the critical area and convert a sample result of 2 particles in 28.3 L to per cubic metre.
4. Why is the isolator kept at a higher pressure than the room? A transmitter spans 0–50 Pa as 4–20 mA and reads 8 mA. What is the pressure?
5. Trace a fill weight from the load cell to a pump adjustment.
6. What is PUPSIT, and what does a media fill prove?
7. How many consecutive successful media fills are needed for initial qualification, how long are units incubated, and how often is requalification?
8. Why do interventions through glove ports have to be included in the media fill?
9. What would you check first if the particle counter alarms during filling?

---

## 15. Resources

All pages read on 29 Nov 2026.

1. **US FDA, "Guidance for Industry: Sterile Drug Products Produced by Aseptic Processing: Current Good Manufacturing Practice"** (first ~100,000 characters read): ISO 5 critical area limit, airflow velocity, air classifications and pressure differentials, HEPA retention and leak testing, filling-line design, media fill criteria, environmental monitoring, sterilising filters, gowning. The later part, including the isolator appendix, was not read. https://www.fda.gov/media/71026/download
2. **Health Canada, GMP Guidelines Annex 1 (Manufacture of sterile drugs), "Production and specific technologies"**: lyophiliser, isolator, blow-fill-seal, closed systems, aseptic connections, PUPSIT, interventions and aseptic process simulation. https://www.canada.ca/en/health-canada/services/drugs-health-products/compliance-enforcement/good-manufacturing-practices/guidance-documents/gmp-guidelines-annex-1-manufacture-sterile-drugs-0119/production-specific-technologies.html
3. **Wikipedia, "Load cell"**: strain-gauge principle, Wheatstone bridge, excitation, mV/V, calibration intervals and errors. https://en.wikipedia.org/wiki/Load_cell
4. **Wikipedia, "Pressure sensor"**: piezoresistive and capacitive sensing, differential type, temperature compensation. https://en.wikipedia.org/wiki/Pressure_sensor
5. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§ 211.100). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
6. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (§§ 211.188, 211.192). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
7. **US eCFR, 21 CFR Part 211 Subpart F** again, for § 211.113 ("validation of all aseptic and sterilization processes"): same page as source 5.
8. **US eCFR, 21 CFR Part 211 Subpart C, "Buildings and Facilities"** (§ 211.42 HEPA-filtered, positive pressure air for aseptic processing). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-C
9. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§§ 211.160, 211.167). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
10. **US FDA, Mounjaro prescribing information** (presentations: single-dose pen, vial, KwikPen). https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf

### General knowledge (verify before formal use)

- Typical isolator construction, hydrogen peroxide decontamination, rapid transfer ports, glove testing and filling pump types; speed ranges; RABS vs isolator comparison.
- Sensor explanations beyond the sources: laser light-scattering particle counters (sample rate, size from flash brightness), the anemometer, differential transmitter ranges, and the worked examples (fill weights, Pa scaling, particle conversion).
- Control logic, interlocks, alarm examples and change handling.
- Lilly's actual filling line and container type are not public.
