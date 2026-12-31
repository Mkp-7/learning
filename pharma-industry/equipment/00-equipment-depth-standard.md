# 00 · Equipment Deep-Dive Standard: How Much Detail Every Piece of Equipment Gets

*Domain: pharma manufacturing · Written 29 Nov 2026 · Companion to [03-mab-end-to-end-process-and-bioreactor.md](../03-mab-end-to-end-process-and-bioreactor.md) and [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

**Why this file exists.** The bioreactor section in file 03 was only a *sample* of the depth wanted. The rule is: **every piece of equipment that a process file mentions gets the same level of treatment**: its parts, how it works, how it is connected, how each sensor works from its own physics to the number on the screen, and how a change is made and happens. This file defines that standard, so every equipment file follows the same pattern and nothing is left at "overview" level.

Numbers in square brackets point to the Resources at the end.

---

## 1. The 12-point depth standard

Every equipment deep-dive file must answer these twelve questions, in this order.

| # | Section | What it must contain |
|---|---|---|
| 1 | **Job** | What the equipment is for, in plain words, and what goes in and comes out |
| 2 | **Place in the process** | A diagram showing the steps before and after |
| 3 | **Anatomy** | A labelled drawing, plus a list of **every part**: what it is, what it is made of, how it works, where it connects, and how it fails |
| 4 | **Operating principle** | The physics, chemistry or biology that makes it work, with numbers |
| 5 | **Step-by-step operation** | One full cycle, with the state of valves, pumps and motors at each step |
| 6 | **Connections** | Every utility (power, steam, water, gases, vacuum, coolant) and every process line, shown on a diagram |
| 7 | **Instrumentation** | For **each sensor**: the physical quantity, how the sensing element works, how its signal is conditioned, how it travels to the controller, how it is converted into a number, how it appears on the screen, and what action it triggers |
| 8 | **Control** | The control loops, setpoints, alarms, interlocks and recipe sequence, and how an operator changes something and how the change happens |
| 9 | **Cleaning, sterilisation and maintenance** | How it is cleaned, sterilised (if needed), changed over and maintained |
| 10 | **Qualification and rules** | How it is shown to work (qualification and calibration), what regulations apply, what records exist |
| 11 | **Failure modes** | A table: what goes wrong, what you see, what the system or operator does |
| 12 | **Variants and scale** | Lab versus production versions, and what changes |

Every file also ends with a **glossary**, **self-check questions** and a **Resources section** that cites sources and lists what came from general knowledge.

---

## 2. The sensor chain: the template for point 7

Every sensor, whatever it measures, is explained along the same eight stations. This is the pattern from the temperature walk-through in file 03, Section 5.6, applied to every instrument.

```mermaid
flowchart LR
    A["1. Physical quantity<br/>for example heat, pressure,<br/>weight, light absorbed"] --> B["2. Sensing element<br/>converts it to a tiny<br/>electrical effect"]
    B --> C["3. Signal conditioning<br/>bridge, amplifier,<br/>excitation"]
    C --> D["4. Transmitter and wiring<br/>standard signal<br/>such as 4-20 mA"]
    D --> E["5. Input card<br/>analog to digital<br/>converter"]
    E --> F["6. Controller scaling<br/>count to engineering units<br/>stored as a tag"]
    F --> G["7. Screen<br/>value, trend, alarm,<br/>historian"]
    F --> H["8. Action<br/>PID or logic drives<br/>valve, pump, motor"]
    H --> A
```

For each sensor file section, state at each station: *what is happening, what the numbers are, and what can go wrong.* Also give **calibration** (how the number is proven correct) and **a worked numerical example**.

---

## 3. How depth is applied to each kind of component

| Component type | Minimum depth |
|---|---|
| **Vessels and tanks** | Material, volume, jacket, agitation, ports, vents, safety devices, cleaning and sterilising method |
| **Pumps** | Type, how it moves liquid, how flow is set and measured, seals, pulsation, failure |
| **Valves** | Type, actuator (air or electric), failed position, how the controller commands it and how it confirms position |
| **Filters and membranes** | Material, pore size, what is retained, how it is tested (integrity), how it is replaced |
| **Columns** | Packing, flow path, pressure limits, how it is packed, cleaned and tested |
| **Detectors and sensors** | The eight-station chain in Section 2 |
| **Motors and drives** | How speed is set, how it is measured, torque, seals |
| **Controllers and screens** | Hardware layers, software layers, recipes, alarms, data records |
| **Utilities** | Source, quality, delivery, monitoring |
| **Safety devices** | Relief, interlocks, gas detection, grounding |

---

## 4. Index of equipment files

| File | Equipment | Status |
|---|---|---|
| [peptide-synthesis-reactor.md](peptide-synthesis-reactor.md) | Solid-phase peptide synthesis reactor, with load-cell weighing, pressure and UV monitoring | Done |
| [preparative-hplc-system.md](preparative-hplc-system.md) | Preparative HPLC system: pumps, mixer, column, UV detector, fraction valves | Done |
| [freeze-dryer.md](freeze-dryer.md) | Freeze dryer (lyophiliser), with vacuum gauges and shelf-temperature loop | Done |
| [aseptic-filling-isolator-line.md](aseptic-filling-isolator-line.md) | Isolator and aseptic filling line, with differential pressure and particle monitoring | Done |
| Bioreactor (stirred tank) | In [file 03, Section 5](../03-mab-end-to-end-process-and-bioreactor.md) | Done (reference example) |
| [cleavage-reactor-and-agitated-filter-dryer.md](cleavage-reactor-and-agitated-filter-dryer.md) | Cleavage reactor and agitated filter-dryer | Done |
| [tff-skid.md](tff-skid.md) | Tangential flow filtration skid | Done |
| [compounding-vessel-and-sterilising-filter.md](compounding-vessel-and-sterilising-filter.md) | Compounding vessel and sterilising filter | Done |
| [container-prep-capping-and-inspection.md](container-prep-capping-and-inspection.md) | Washer, depyrogenation tunnel, capper, visual inspection | Done |
| [pen-assembly-and-packaging-line.md](pen-assembly-and-packaging-line.md) | Pen assembly, labelling, packaging, serialisation | Done |
| [qc-laboratory-instruments.md](qc-laboratory-instruments.md) | HPLC, LC-MS, pH, Karl Fischer, GC, endotoxin and others | Done |
| [qc-equipment-visual-guide.md](qc-equipment-visual-guide.md) | Labelled pictures and narrated "how it works" videos of 26 QC instruments, and what each is used for | Done |
| [qc-qualification/](qc-qualification/00-iq-oq-pq-master-guide.md) | IQ, OQ and PQ (Installation, Operational and Performance Qualification) of the 26 QC instruments, with test scripts | Done |
| [water-and-utilities.md](water-and-utilities.md) | WFI, clean steam, nitrogen, air, TCU, vacuum, HVAC, power | Done |
| [supporting-equipment.md](supporting-equipment.md) | Dispensing booth, side-chain reactor, solvent recovery, autoclave, cold storage | Done |
| Protein A chromatography skid and column | Antibody capture (file 03) | Planned |
| Depth filtration and centrifuge | Harvest (file 03) | Planned |
| Virus filtration skid | Antibody purification (file 03) | Planned |

*(The antibody-process equipment other than the bioreactor is described at summary level in file 03 and is next in line for full deep-dives.)*

---

## 5. Rules for sources

- Every statement is either tied to a numbered source or listed in the "general knowledge" part of that file's Resources.
- Typical numbers are marked as illustrative.
- When a source could not be read, that is stated.
- Explanations are written in plain words, not copied from sources.

---

## 6. Resources

1. **Depth standard drawn from** the structure used in [03-mab-end-to-end-process-and-bioreactor.md](../03-mab-end-to-end-process-and-bioreactor.md), Section 5 (bioreactor), and from the user's requirement for detail on every piece of equipment.
2. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§ 211.160: instruments and gauges calibrated on a written schedule). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

*General knowledge:* the 12-point checklist and the eight-station sensor chain are teaching structures written for this learning set, not taken from a standard.
