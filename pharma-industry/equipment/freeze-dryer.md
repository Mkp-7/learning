# Freeze Dryer (Lyophiliser): Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 5 · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. The tirzepatide patent excerpt I read does not describe freeze-drying [1], so this file describes how freeze dryers work in general and how such a step is typically run. It is not Lilly's cycle.

---

## Contents

1. [Job](#1-job) · 2. [Place in the process](#2-place-in-the-process) · 3. [Anatomy and parts](#3-anatomy-and-parts) · 4. [Operating principle](#4-operating-principle) · 5. [One full cycle, step by step](#5-one-full-cycle-step-by-step) · 6. [Connections](#6-connections) · 7. [Instrumentation](#7-instrumentation) · 8. [Control](#8-control) · 9. [Cleaning, sterilisation and maintenance](#9-cleaning-sterilisation-and-maintenance) · 10. [Qualification and rules](#10-qualification-and-rules) · 11. [Failure modes](#11-failure-modes) · 12. [Variants and scale](#12-variants-and-scale) · 13. [Glossary](#13-glossary) · 14. [Self-check](#14-self-check-questions) · 15. [Resources](#15-resources)

---

## 1. Job

Remove water from a frozen product **without melting it**, by turning the ice directly into vapour under vacuum. The result is a dry, porous solid that is stable and easy to store.

- **In:** the purified peptide solution (or, in drug product freeze-drying, filled vials with partly inserted stoppers).
- **Out:** a dry powder or cake with roughly 1–4% residual moisture. [2]

---

## 2. Place in the process

```mermaid
flowchart LR
    HP["Preparative HPLC<br/>pooled and concentrated"] --> FD["FREEZE DRYER<br/>this file"]
    FD --> DS["Drug substance powder<br/>tested and stored cold"]
    DS --> DP["Drug product<br/>formulation and fill"]
```

---

## 3. Anatomy and parts

```
                       vacuum pump (two-stage rotary [2])
                              ▲
                              │ vacuum valve
   ┌──────────────── DRYING CHAMBER ──────────────────┐   ┌── CONDENSER ───────────┐
   │  door (vacuum-tight, motor or hydraulic [2])     │   │  refrigerated plates   │
   │  shelf ═════════════  trays / vials              │ ══►  or coils, water       │
   │  shelf ═════════════  (temperature probes in     │vapour│  freezes on them       │
   │  shelf ═════════════   some containers)          │   │  defrost + drain       │
   │  shelf ═════════════                             │   └────────────────────────┘
   └───┬──────────────────────────────────────────────┘          ▲
       │ silicone oil in/out ◄──────[pump]◄──[heater]◄──[chiller]─┘ refrigeration compressors
       │ sterile gas inlet (filter) ► for nitrogen "backfill"       or liquid nitrogen [2]
   gauges: capacitance manometer + Pirani, shelf RTDs, condenser RTD, product probes
```

### Part by part

| Part | What it is | How it works and connects | How it fails |
|---|---|---|---|
| **Vacuum chamber** | A polished, insulated stainless steel chamber that holds multiple shelves, with a vacuum-tight door driven by a motor or hydraulics [2] | Holds product under vacuum; connects through a large pipe (a "duct") to the condenser | Door seal leak, chamber leak, scratches that hold contamination |
| **Shelves** | Hollow stainless plates acting as **heat exchangers**; **silicone oil** circulated through them removes heat during freezing and supplies heat during drying [2] | Shelf temperature is set by the oil temperature; oil lines connect through flexible hoses to the oil circuit | Hose leaks (silicone oil can contaminate product [2]), uneven temperature between shelves, trays or shelf distortion |
| **Product containers** | Trays (bulk powder or solution) or vials with partly inserted stoppers | Sit directly on shelves for good heat contact; vials and trays must be handled under controlled conditions [3] | Poor contact, broken vials |
| **Condenser** | Refrigerated coils or plates, inside or outside the chamber, that trap water vapour as ice; should be about 20 °C colder than the product during primary drying; needs defrost [2] | Water vapour travels from the chamber to the cold surface and freezes there; the condenser is the "sink" that draws vapour away | Overloading (too much ice), poor refrigeration, blockage |
| **Vacuum pump** | A two-stage rotary pump maintaining about 50–100 microbar; larger chambers use multiple pumps; it also removes non-condensable gases [2] | Connected downstream of the condenser so water vapour does not reach the pump | Oil contamination, loss of pumping speed, leaks |
| **Refrigeration system** | Compressors, or liquid nitrogen, to cool shelves and condenser [2] | Provides cold for freezing and for condensing | Compressor failure, refrigerant leak |
| **Heater and circulation pump** | Heats the shelf oil and circulates it | Supply heat for drying; part of the oil temperature loop | Heater failure, pump failure |
| **Sterile gas inlet and filter** | A filter on the gas line used to return the chamber to atmospheric pressure | Introduces dry nitrogen (or sterile air) to break the vacuum [2]; the chamber-integrity filter must be sterilised before each use and its integrity test results form part of batch release [3] | Filter failure, wet filter |
| **Bleed valve** | A small controlled gas leak | Fine-tunes chamber pressure by letting in a bit of gas, so the pressure follows the setpoint | Valve drift |
| **Stoppering mechanism** (drug product freeze dryers) | A hydraulic or mechanical shelf stack that presses shelves together | Pushes stoppers fully into vials before the vacuum is broken, sealing them under vacuum or nitrogen | Misaligned stoppers |
| **Instruments** | Pressure gauges, shelf and condenser temperature sensors, product probes | See Section 7 | Drift, damage |
| **Controller** | PLC with recipe and data recording | Sets shelf temperature, pressure and time for each phase [2] | Recipe or software faults |

---

## 4. Operating principle

### 4.1 Sublimation
Ice can turn directly to vapour (**sublimation**) if the pressure is low enough, below the "triple point" where solid, liquid and gas coexist. [2] In a freeze dryer, the product is first frozen well below that point, then pressure is lowered so that heat supplied only turns the ice to vapour and never melts it. The vapour flows to the very cold condenser and freezes there. The condenser should be about 20 °C colder than the product so there is a strong "pull." [2]

### 4.2 Three phases

**Freezing.** Cool the product below its triple point so sublimation, not melting, will occur later. [2] The source cites about −50 to −80 °C for freezing (typical for some products; peptide cycles often freeze to around −40 °C, general knowledge). *Slow* freezing or **annealing** (cycling the temperature up and down) gives larger ice crystals, which leave bigger pores and **speed drying**. Rapid freezing limits crystal damage for structure-sensitive products. [2]

**Primary drying.** Pressure is lowered to a few millibars (or lower, general knowledge), and just enough heat is supplied for the ice to sublimate. [2] About 95% of the water is removed in this phase. It can take several days in industry, and too much heat can damage the structure. [2]

**Secondary drying.** Unfrozen water that is *bound* to the material is removed. The temperature is raised above the primary-drying temperature, possibly above 0 °C, and pressure lowered to microbar levels to encourage desorption. Final residual moisture is about 1–4%. [2] Afterward an inert gas such as nitrogen is typically used to break the vacuum before sealing. [2]

### 4.3 Collapse temperature
Amorphous materials have a **critical temperature**; during primary and secondary drying the product must stay below it or the dried structure can collapse or melt back. [2] The source gives no number. Such temperatures are product specific and measured in the lab (general knowledge). The central design rule of any freeze-drying cycle is therefore: **keep the product temperature below the collapse temperature while drying as fast as possible**.

### 4.4 How heat and vapour move
Heat arrives from the shelf through the container and the frozen product (conduction; at low pressure also some radiation and gas conduction). Vapour leaves through the dry layer on top as the ice front recedes. Drying speed is limited by the heat supplied and the resistance of the dried layer to vapour flow (general knowledge).

### 4.5 Why the water load matters
*Illustrative arithmetic:* 100 L of solution at 40 mg/mL holds 4.0 kg of peptide (100 L × 40 g/L = 4,000 g) and roughly 96 kg of water that must leave as ice. If the dryer can sublime 3 kg of water per hour, primary drying lasts about 32 hours. The condenser must have capacity to hold 96 kg of ice. (40 mg/mL is the concentration mentioned in the patent excerpt for the filtration step. [1])

---

## 5. One full cycle, step by step

| Phase | Shelf temperature | Chamber pressure | Condenser | Vacuum pump | What the controller watches |
|---|---|---|---|---|---|
| **Load** | Pre-cooled (for example 5 °C) | Atmospheric | Pre-cooled | OFF | Door closed, leak check |
| **Freeze** | Ramp down to about −40 °C and hold [2] | Atmospheric | Cooling | OFF | Product temperature probes, shelf RTDs |
| **Anneal** (optional) | Warm to about −15 °C, hold, then re-freeze [2] | Atmospheric | – | OFF | Product temperature |
| **Evacuate** | Hold | Pump down to setpoint | Cold | ON | Pressure gauges |
| **Primary drying** | Raise to about −20 to 0 °C (product dependent) | About 10–20 Pa held by bleed valve | At about −50 °C or colder | ON | Product temperature below collapse temperature, pressure, condenser |
| **Secondary drying** | Raise to about 25–30 °C | Lower, to microbar range [2] | Cold | ON | Residual moisture proxies, pressure |
| **Stoppering** (if vials) | Hold | Vacuum or nitrogen partial pressure | – | – | Stoppering force |
| **Backfill and unload** | – | Dry sterile nitrogen up to atmospheric [2] | Defrost | OFF | Pressure, filter integrity |

*(All values illustrative unless cited.)*

```
 shelf temp (°C)
   +30 |                                           ╭───────── secondary drying
       |                                      ╭────╯
     0 |                      ╭───────────────╯  primary drying
       |                      │
   -20 |   ┌──────────╮       │
   -40 |───┘ freeze   ╰─ anneal ─╯
       └──────────────────────────────────────────► time (hours)
 chamber pressure:  atmospheric ───────╲___ low vacuum ───────  lower ──── nitrogen back
 product temperature (probe):  follows shelf, then stays below shelf during primary drying
                              (sublimation cools it), then rises when ice is gone
```

```mermaid
flowchart LR
    LD["Load"] --> FR["Freeze"] --> AN["Anneal optional"] --> EV["Evacuate"] --> PD["Primary drying"] --> SD["Secondary drying"] --> ST["Stopper if vials"] --> BF["Backfill with nitrogen"] --> UN["Unload"]
```

---

## 6. Connections

```mermaid
flowchart TB
    subgraph OIL["Shelf oil loop"]
        PU["Circulation pump"] --> HT["Heater"] --> SH["Shelves"] --> CH["Chiller or heat exchanger"] --> PU
    end
    REF["Refrigeration<br/>compressors or liquid nitrogen"] --> CH
    REF --> CD["Condenser"]
    CHAM["Chamber"] -->|"water vapour"| CD
    CD --> VP["Vacuum pump"]
    N2["Dry nitrogen<br/>via sterile filter"] --> CHAM
    STEAM["Clean steam or sterilising<br/>agent supply"] --> CHAM
    PWR["Electric power"] --> CHAM
    AIR["Compressed air<br/>valves and door"] --> CHAM
    SENS["Gauges and probes"] --> PLC["Controller and screen"]
    PLC --> OIL
    PLC --> VP
    PLC --> BV["Bleed valve"]
```

- **Utilities:** electricity, refrigeration (or liquid nitrogen), cooling water for compressors, compressed air, dry nitrogen, steam or other sterilising agent (for equipment that needs sterilising), drains for defrost water.
- **Process connections:** chamber to condenser duct, condenser to pump, gas inlet through a sterilising filter. A connection between the chamber and a sterile area (such as a filling line) needs controlled transfer. [3]

---

## 7. Instrumentation

### 7.1 Shelf and condenser temperature (Pt100 RTDs)
The same chain as file 03, Section 5.6: platinum element → 3- or 4-wire → transmitter → 4–20 mA → controller → screen → PID.
- **Shelf loop (action):** the controller compares shelf-inlet oil temperature with the recipe setpoint (for example −40 °C during freezing, rising along a ramp). The PID output goes to the **heater power** (through a thyristor controller) and to **chiller valves** (split-range). The oil carries the change to the shelf.
- **Condenser temperature:** monitored, not usually controlled finely; an alarm shows if it is not cold enough to hold the vapour load.

### 7.2 Product temperature probes
Thin probes (thermocouples or RTDs, or wireless probes) inserted in a few containers measure the *product* temperature directly, which is the value that matters for staying below the collapse temperature. They are only in representative containers because probes themselves change how the product freezes and dries (general knowledge). The signal goes through the same chain; a **thermocouple** differs from an RTD in that it generates a small voltage at the junction of two metals that depends on temperature (general knowledge), so the instrument needs reference-junction compensation.

### 7.3 Vacuum gauges: two types, used together

Vacuum is measured with gauges that work in the low-pressure range where ordinary pressure sensors do not.

**Capacitance manometer (true pressure).**
- **Sensing element:** a thin diaphragm forms one plate of a capacitor; pressure on one side, a sealed reference vacuum on the other. When the diaphragm bends, the capacitance changes. [4]
- **Conditioning and signal:** electronics measure the capacitance and output 0–10 V, 4–20 mA or a digital signal.
- **Key property:** it measures actual pressure *regardless of gas type*, which is why it is used for **control**. Capacitance manometers are quoted as ±1% of reading in the source's comparison table. [4]

**Pirani gauge (gas-dependent).**
- **Sensing element:** a thin heated wire in the vacuum. Gas molecules carry heat away from the wire; the *less* gas, the less heat is carried away and the hotter the wire becomes. The gauge senses the wire's temperature through its **resistance** (the same idea as an RTD) and converts it to pressure (general knowledge).
- **Key property:** the reading depends on the gas, because different gases conduct heat differently. Water vapour conducts heat differently from nitrogen, so while a lot of water vapour is in the chamber (primary drying), the Pirani reading differs from the true pressure. When the vapour stops (the ice is gone), the Pirani reading falls toward the capacitance manometer reading. **Comparing the two gauges is a common way to detect the end of primary drying** (general knowledge).

**Station 7, screen:** pressure trends (often in Pa, mbar or mTorr) with setpoint; both gauges are drawn on the same graph.
**Station 8, action:** the **bleed valve** modulates to hold the pressure setpoint during primary drying (pressure control loop); the transition to secondary drying is triggered by a time, a temperature condition, or the gauge comparison.
**Calibration:** capacitance manometers are checked against a reference standard; accuracy and temperature effects matter. [4]

*Worked example (illustrative):* a capacitance manometer spans 0–1,333 Pa (10 Torr) as 0–10 V. A reading of 1.5 V = 1.5/10 × 1,333 = **200 Pa**. (At 100 Pa, 0.75 V.)

### 7.4 Leak rate (a test using the same pressure gauge)
Chamber vacuum integrity is tested by pumping down, closing the valve to the pump, and watching the pressure rise over a set time: a rise that is too fast means a leak. Annex 1 states the maximum permitted air leakage into the lyophiliser should be specified and checked at the start of every cycle, and the frequency of leak testing documented. [3]

### 7.5 Other instruments
Oil circuit pressure and temperature, compressor pressures, cooling water flow, door position switches, condenser ice-level or defrost indicators, and (optionally) a **residual-gas analyser (mass spectrometer)** to detect silicone oil from a leaking shelf hose. [2]

---

## 8. Control

- **Recipe.** The cycle in Section 5 is a stored recipe. Temperature and pressure setpoints, ramp rates and hold times are defined for each phase; the recipe is approved and version-controlled.
- **Loops.** Shelf-temperature PID; pressure control via the bleed valve; condenser temperature supervision.
- **Interlocks (examples).** The vacuum pump cannot start until the condenser is cold; the door cannot open under vacuum; defrost cannot start while the chamber is under vacuum; the backfill valve opens only through the sterile filter line.
- **Alarms.** High product temperature (collapse risk), loss of vacuum, condenser too warm, oil leak, door open, power failure.
- **How a change is made.** An operator can start or abort a cycle, but changing shelf temperature or pressure limits means a new recipe version through change control. Because the cycle determines the quality of the dry product, the production procedure must be approved by the quality control unit and any deviation recorded and justified. [5]
- **Records.** Trends of shelf temperature, product temperature, pressures and condenser temperature are kept in the batch record. [6]

---

## 9. Cleaning, sterilisation and maintenance

- **Sterilisation.** Where the freeze dryer holds sterile product, Annex 1 states: "The lyophilizer should be sterilized regularly, based on system design." It must be re-sterilised after maintenance or cleaning. Manually loaded or unloaded units without barrier separation must be sterilised before each load; for automated or closed-barrier units, the frequency must be justified in the contamination control strategy. [3]
- **Chamber integrity filter:** sterilised before each use, with integrity test results forming part of batch certification/release. [3]
- **Loading rules:** the loading pattern must be specified and documented; partially closed containers must be transferred under grade A conditions, handled to minimise operator intervention; trays should be checked for distortion or damage; loading and unloading utensils must be sterile. [3]
- **Cleaning:** wash-down of the chamber and shelves, condenser defrost and drain after each run; periodic deeper cleaning (general knowledge).
- **Maintenance:** vacuum pump oil and seals, shelf hose inspection, door seals, refrigeration service, calibration of every instrument on schedule (see Section 10), software backups.

---

## 10. Qualification and rules

- **Calibration** of temperature and pressure instruments on a written schedule; failing instruments may not be used. [7]
- **Shelf temperature mapping (general knowledge):** measured temperatures across shelves show uniformity, with sensors at multiple positions.
- **Leak rate and sterilisation qualification** as above. [3]
- **Cycle validation:** run the product through the cycle and show the dried result is consistent in appearance, moisture and potency.
- **Batch record:** each significant step, equipment used and results. [6]
- **Stability:** a stability programme determines storage conditions and expiry. [7]
- **IQ/OQ/PQ** as for the other equipment.

---

## 11. Failure modes

| Problem | What you see | What happens next |
|---|---|---|
| **Collapse or melt-back** | Product temperature rises above the collapse temperature; shrunken or glassy product | Alarm; reduce shelf temperature; batch investigation |
| **Leak in the chamber** | Pressure cannot reach setpoint; leak-rate test fails | Stop; find leak; deviation |
| **Condenser overload** | Condenser temperature rises, pressure rises | Slow the cycle; check refrigeration |
| **Shelf hose leak** | Silicone oil in chamber, detected by gas analysis [2] | Stop and investigate; product impact assessment |
| **Uneven shelf temperatures** | Edge containers dry differently | Mapping, maintenance, adjust loading |
| **Vacuum pump failure** | Pressure rises | Stop; fix; deviation |
| **Gauge drift** | Control fine but real pressure off | Compare gauges; recalibrate |
| **Power failure** | Cycle interrupted | Recovery procedure; investigation; batch decision by quality |
| **High residual moisture** | Fails water-content test | Reprocess only with quality unit approval [5] |

---

## 12. Variants and scale

- **Manifold (laboratory) freeze dryers** with flasks attached to a manifold; **shelf freeze dryers** for trays or vials (this file).
- **Bulk drug substance freeze dryers** use trays with large loads; **drug product dryers** hold vials and have a **stoppering** mechanism.
- **Spray freeze drying and continuous freeze drying** exist as alternatives (general knowledge).
- **Scale:** small laboratory units hold about a few litres; production units hold tens to hundreds of litres of liquid, or tens of thousands of vials (general knowledge).

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Lyophilisation** | Freeze-drying |
| **Sublimation** | Ice turning directly into vapour [2] |
| **Triple point** | Pressure and temperature at which solid, liquid and gas coexist [2] |
| **Annealing** | Cycling temperature during freezing to grow bigger ice crystals [2] |
| **Primary drying** | Ice removal, about 95% of water [2] |
| **Secondary drying** | Removal of bound water [2] |
| **Collapse temperature** | Critical temperature to stay below during drying [2] |
| **Condenser** | Cold trap that freezes water vapour [2] |
| **Capacitance manometer** | Gauge measuring true pressure via diaphragm capacitance [4] |
| **Pirani gauge** | Gauge sensing heat loss from a heated wire (gas dependent) |
| **Backfill** | Returning the chamber to atmospheric pressure with a gas [2] |
| **Grade A** | Highest cleanliness grade for open sterile product [3] |
| **PID** | Proportional-integral-derivative control |

## 14. Self-check questions

1. Why must the product be frozen before the vacuum is applied?
2. What does the condenser do, and why should it be about 20 °C colder than the product?
3. Compare annealing with rapid freezing: what changes and why?
4. What is the collapse temperature and how does it limit the cycle?
5. 100 L of 40 mg/mL solution: how much water must be sublimed, and how long at 3 kg/h?
6. Why do a capacitance manometer and a Pirani gauge read differently during primary drying, and how can that show the end of primary drying?
7. Trace the path of a shelf-temperature command from the recipe to the oil in the shelves.
8. What does Annex 1 say about leak rate and sterilisation of a lyophiliser?
9. A capacitance manometer spans 0–1,333 Pa as 0–10 V. What pressure is 2.5 V?

---

## 15. Resources

All pages read on 29 Nov 2026.

1. **US Patent 12,304,938 B2, "Processes and intermediates for preparing tirzepatide"** (excerpt read): mentions product concentration about 40 mg/mL for filtration; does not describe lyophilisation. https://patents.google.com/patent/US12304938
2. **Wikipedia, "Freeze drying"**: components (chamber, shelves with silicone oil, condenser about 20 °C colder, two-stage rotary pump 50–100 microbar, refrigeration, control), phases, annealing, residual moisture 1–4%, nitrogen backfill, collapse temperature concept, silicone oil leak detection. https://en.wikipedia.org/wiki/Freeze_drying
3. **Health Canada, GMP guidelines Annex 1 (manufacture of sterile drugs), "Production and specific technologies"**: lyophiliser sterilisation, leak testing, filters, loading under grade A, isolators, closed systems, filling line connections, PUPSIT. https://www.canada.ca/en/health-canada/services/drugs-health-products/compliance-enforcement/good-manufacturing-practices/guidance-documents/gmp-guidelines-annex-1-manufacture-sterile-drugs-0119/production-specific-technologies.html
4. **Wikipedia, "Pressure sensor"**: capacitive sensing and capacitance manometer accuracy. https://en.wikipedia.org/wiki/Pressure_sensor
5. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§§ 211.100, 211.115). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
6. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (§ 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
7. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§§ 211.160 calibration, 211.166 stability). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- The exact cycle: shelf temperatures, pressures, hold times and the annealing step in Section 5 are illustrative, not from Lilly or any cited source.
- Product temperature probes and thermocouple principle; the Pirani gauge principle and the use of gauge comparison to detect end of primary drying; bleed-valve pressure control; the numerical examples (water load, capacitance scaling).
- Heat and vapour transport explanation, mapping, interlocks and alarms, cleaning and maintenance, and IQ/OQ/PQ.
- Scale figures and alternative freeze-drying technologies.
