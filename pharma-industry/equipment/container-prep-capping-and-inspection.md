# Container Preparation, Capping and Visual Inspection Equipment: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 6 around the filling line · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. The label names single-dose pens, vials and a multi-dose KwikPen [1] but does not state the primary container type inside the pen, and Lilly's lines are not public, so this file describes typical equipment.

---

## 1. Job

Three groups of machines surround the filling isolator:
1. **Before filling:** prepare **sterile, particle-free, endotoxin-free** containers and stoppers (washing, depyrogenation, sterilisation, or purchase as ready-to-use sterile nests).
2. **After filling:** **seal** the container permanently (crimp cap or other closure).
3. **Inspection:** find defective containers (particles, cracks, wrong fill level, bad seals) and remove them.

## 2. Place in the process

```mermaid
flowchart LR
    GL["Glass containers<br/>and stoppers arrive"] --> WA["WASHER"] --> DT["DEPYROGENATION<br/>TUNNEL"] --> IS["Isolator<br/>filling and stoppering"] --> CP["CAPPER"] --> VI["VISUAL INSPECTION<br/>MACHINE"] --> LK["Leak and integrity test"] --> NX["Pen assembly"]
    SN["Ready-to-use sterile<br/>nests (alternative)"] --> IS
    SP["Stopper processing<br/>wash, siliconise, sterilise"] --> IS
```

## 3. Anatomy and parts

### 3.1 Container washer and depyrogenation tunnel

```
 containers on belt ─► [washer: water for injection jets inside and out] ─► [dryer] ─► [TUNNEL]
   TUNNEL zones:  heating zone (about 300 °C hot air, HEPA filtered) ─► cooling zone ─► exit into the isolator infeed
```

| Part | What it is | How it works | How it fails |
|---|---|---|---|
| **Washer** | Spray nozzles, needles that rinse inside, recirculation tanks | Rinses containers with purified water then water for injection to remove particles and residues (general knowledge) | Blocked nozzles, residues |
| **Conveyor belt (stainless mesh)** | A continuous belt through the tunnel | Carries containers through zones | Jams, glass breakage |
| **Heating zone** | Electric heaters, fans, HEPA filters | Hot, filtered, unidirectional air heats glass so that bacterial endotoxin is destroyed; **dry heat depyrogenation** at high temperature for a defined time is a typical method (about 250–350 °C range, general knowledge) | Under-heating, filter damage |
| **Cooling zone** | HEPA-filtered cool air | Brings glass down to near room temperature before entering the sterile area | Particles from fans |
| **Sensors** | Temperature probes (thermocouples), air velocity and pressure sensors | See Section 7 | Drift |

### 3.2 Stopper processing
A washer-sterilizer (autoclave type) washes stoppers, may add a thin silicone coating, sterilises with steam, and dries them under vacuum; or stoppers are bought **ready-to-sterilise** or **ready-to-use** (general knowledge). A **stopper bowl and vibratory feeder** inside the isolator delivers stoppers to the placement station.

### 3.3 Capper
A machine that places an aluminium **cap** over the stopper and **crimps** it to the glass neck with rotating crimping wheels or heads; it can include a **capping force sensor** and a presence sensor (general knowledge). For vials that need capping after filling, capping often takes place right outside the isolator so that the stopper is held under protection until the cap is crimped.

### 3.4 Visual inspection machine
```
 container feed ─► [spin station] ─► [camera stations with LED lighting] ─► [reject gate] ─► accept lane
                       spins liquid, stops suddenly; particles keep moving       software decides pass / reject
```
| Part | What it does |
|---|---|
| **Infeed and handling** | Carries and rotates each container gently |
| **Spin and stop** | Spins the container to move any particle in the liquid, then stops it so cameras can see moving particles against a still liquid |
| **LED lighting and cameras** | Illuminate the container and take images; separate stations check particles, cracks, fill level, closure presence and cosmetic defects |
| **Image processing computer** | Compares images with trained rules and decides pass or reject |
| **Reject gate and reject bins** | Diverts rejected containers; counts them |
| **Manual inspection booths** | Trained inspectors check by eye against black and white backgrounds, as a back-up or reference (general knowledge) |

### 3.5 Container closure integrity test (CCI) equipment
Examples: **vacuum decay** (a vacuum is applied around the container and the pressure change is watched), **high-voltage leak detection** (current passes if there is a leak path in liquid-filled containers), **headspace analysis** (laser measurement of gas in the headspace) (general knowledge). Used as in-process or sampling tests.

## 4. Operating principle

- **Depyrogenation:** pyrogens (fever-causing substances, mainly bacterial endotoxin) are heat-stable, so destroying them on glass needs much higher temperature than sterilisation alone; hot dry air at a validated temperature and time is used (general knowledge).
- **Washing:** removes particles; contamination comes from glass manufacture and handling.
- **Crimping:** deforms the aluminium cap around the glass neck, compressing the stopper for a seal.
- **Visual inspection:** a particle floating in the liquid reflects light and moves differently from bubbles; image analysis exploits the difference (general knowledge).
- **Container integrity:** the stopper-glass seal must stop microbes entering and product leaking over the shelf life.

## 5. One full run

```mermaid
flowchart TB
    A["Load containers on infeed"] --> B["Wash inside and outside"] --> C["Dry"] --> D["Heat tunnel depyrogenation"] --> E["Cool, enter isolator"] --> F["Fill and stopper"] --> G["Leave isolator, cap and crimp"] --> H["Wash outside if needed"] --> I["Visual inspection"] --> J{"Pass?"}
    J -->|"yes"| K["Leak or integrity sample test"] --> L["To assembly and packaging"]
    J -->|"no"| M["Reject, count, document"]
```

## 6. Connections

Utilities: electricity, water for injection and purified water (see [water-and-utilities.md](water-and-utilities.md)), compressed air, HEPA-filtered air, exhaust, nitrogen for some stoppering, steam for stopper sterilisation, drains. Signals: sensors and camera systems to the line controller; reject signals to the gate; counts to the batch record. The tunnel exit connects to the isolator through a controlled opening, with differential pressure maintained so that air does not flow from the tunnel into the filling zone in an uncontrolled way (general knowledge).

## 7. Instrumentation

### 7.1 Tunnel temperature (thermocouples)
**Sensing element:** a **thermocouple** is two different metals joined at one end; the junction produces a small voltage that depends on temperature (the Seebeck effect, general knowledge), suitable for temperatures too high for many RTD assemblies. **Conditioning:** a thermocouple amplifier or transmitter compensates for the temperature of the reference junction (cold-junction compensation) and linearises the signal. **Signal path:** transmitter → 4–20 mA or digital → controller → scaled to °C → screen with trend and alarm. **Action:** the controller adjusts the **heater power** (through a power controller) to hold the zone setpoint (for example 300 °C) and slows or stops the belt if temperature falls below the validated minimum, so that containers are never released under-heated. *Worked example (illustrative):* a 0–500 °C transmitter gives 4 mA at 0 °C and 20 mA at 500 °C; 300 °C → 4 + 16 × 300/500 = **13.6 mA**.
**Validation (general knowledge):** temperature mapping with data loggers on the belt, and **endotoxin challenge** tests with containers spiked with endotoxin to show a high log reduction.

### 7.2 Airflow and pressure
HEPA-filtered unidirectional air; differential pressure sensors (chain in the [aseptic filling file](aseptic-filling-isolator-line.md), Section 7.2) show filters are not clogged and flow is maintained. The FDA guidance describes unidirectional HEPA airflow of about 0.45 m/s (±20%) in the critical area, and that filters should be integrity (leak) tested. [2]

### 7.3 Belt speed
A tachometer or encoder on the drive reports belt speed; the controller keeps it at setpoint, because residence time in the heat zone sets the dose of heat.

### 7.4 Cameras (the inspection "sensor")
**Station 1:** light from the container. **Station 2:** a **CMOS or CCD image sensor** converts light into electrical charge per pixel; **LED strobes** freeze motion. **Station 3–5:** images are digitised. **Station 6:** software extracts features (dark spots, moving particles, meniscus position) and compares with thresholds from validated settings. **Station 7:** the screen shows the image, the decision and running reject counts by category. **Station 8:** the reject gate fires at the right moment, tracked by encoder position. Validation uses **test sets**: containers with known defects (particles of different sizes) to prove detection (general knowledge). Particle inspection must find visible particles to a validated standard.

### 7.5 Capper sensors
Cap presence sensors, crimp force or torque monitoring (the force profile identifies missing stoppers or bad caps), and rejection of containers without caps.

### 7.6 Weight and counts
Counters at each reject lane; reconciliation of in and out counts is part of the batch record (general knowledge).

### 7.7 Container closure integrity test sensors
Vacuum decay uses a **pressure sensor** whose reading changes over a short time if a leak exists (pressure principle in the [HPLC file](preparative-hplc-system.md), Section 7.4).

## 8. Control

Recipes define belt speed, temperature, wash times, capping force and inspection settings for each container format. Interlocks include: no container release if tunnel temperature is below minimum, no running with the isolator differential pressure out of range, and the line stops on cap supply faults. Reject decisions are made automatically; releasing rejected containers back into the stream is not allowed. **A change** to inspection or tunnel settings requires validation and quality approval; production procedures must be approved by the quality control unit and deviations recorded and justified. [3] Records: temperatures, belt speed, counts, rejects and who did what. [4]

## 9. Cleaning, changeover and maintenance

Format changeover (change parts for container size) with cleaning; routine cleaning of belts and washer; lamp and camera calibration; heater and fan service; HEPA integrity tests (twice a year suggested for the aseptic room in the FDA guidance [2]); calibration of temperature and force sensors on a written schedule. [5]

## 10. Qualification and rules

Depyrogenation validation, washer qualification, capper force verification, inspection machine qualification with defect test sets, calibration of instruments [5], aseptic process requirements [2][3], and records [4]. After filling, sterile products require tests for sterility and pyrogens. [5]

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **Tunnel under-temperature** | Alarm; belt stops | Containers in tunnel are quarantined; investigation |
| **Glass breakage** | Jam, glass fragments | Stop; clear; check for particles downstream |
| **Missing or loose cap** | Capper sensor or force alarm | Reject; adjust |
| **Inspection false rejects** | High reject rate | Review settings; do not change without approval |
| **Inspection missed defects** | Found in test set or later | Re-inspect lot; investigation |
| **Container leak** | Integrity test failure | Investigate; batch impact |
| **Camera or lighting drift** | Test set results change | Recalibrate |

## 12. Variants and scale

Ready-to-use sterile nested vials, syringes and cartridges avoid washing and tunnels but need nest-opening and transfer systems into the isolator (general knowledge). Capping may be performed in-line or separately. Inspection can be fully automatic, semi-automatic or manual. Speeds range from tens to hundreds of containers per minute.

## 13. Glossary

| Term | Meaning |
|---|---|
| **Depyrogenation** | Destroying or removing endotoxin |
| **Endotoxin** | Fever-causing fragments of bacteria |
| **Thermocouple** | Temperature sensor made of two metals joined |
| **Crimping** | Deforming an aluminium cap around the neck of a container |
| **CCI** | Container closure integrity |
| **Reject gate** | Mechanism that removes defective containers |
| **Format parts** | Change parts for a given container size |
| **Test set** | Containers with known defects used to prove inspection works |

## 14. Self-check questions

1. Why is depyrogenation different from sterilisation, and how is it done on glass?
2. A 0–500 °C transmitter reads 13.6 mA. What is the tunnel temperature?
3. Why do inspection machines spin and then suddenly stop the container?
4. What proves an inspection machine will catch particles?
5. What sensors confirm a container was capped correctly?
6. Why must the tunnel stop the belt when temperature falls?

## 15. Resources

All pages read on 29 Nov 2026.

1. **US FDA, Mounjaro prescribing information**: presentations (single-dose pen, vial, KwikPen). https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
2. **US FDA, "Sterile Drug Products Produced by Aseptic Processing" guidance** (first ~100,000 characters read): unidirectional airflow, HEPA leak testing, aseptic line design. https://www.fda.gov/media/71026/download
3. **US eCFR, 21 CFR Part 211 Subpart F** (§§ 211.100, 211.113). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
4. **US eCFR, 21 CFR Part 211 Subpart J** (§ 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
5. **US eCFR, 21 CFR Part 211 Subpart I** (§§ 211.160, 211.167). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- Everything about washers, tunnels (temperatures, validation), stopper processing, cappers, visual inspection machines, CCI methods, thermocouple and camera principles, controls, failure modes and the worked example.
- Lilly's container type and lines are not public.
