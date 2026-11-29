# Water for Injection and the Utility Systems: Full Equipment Deep-Dive

*Equipment file · Supports every step of the tirzepatide (Mounjaro) process and the antibody process · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. Lilly's real plant utilities are not public. This file describes how pharmaceutical utility systems are typically built.

---

## 1. Job

Every machine in the earlier files depends on **utilities**: water, steam, gases, heating and cooling fluid, vacuum, clean air and power. This file covers each system the process uses:

| Utility | Used by (examples) |
|---|---|
| **Water for injection (WFI)** | Compounding the final solution, final rinses |
| **Purified water** | Washing, buffer preparation, cleaning |
| **Clean steam** | Steam sterilisation of vessels, filters and lines |
| **Plant steam** | Heating, generating clean steam |
| **Nitrogen** | Blanketing reactors, pushing liquids, backfilling freeze dryers |
| **Compressed air (instrument and process)** | Valve actuators, hydraulics, pneumatic tools |
| **Heating and cooling fluid (TCU loops, chilled water)** | Jackets on reactors, vessels, freeze-dryer shelves and condenser |
| **Vacuum** | Drying, draining, filter-dryers |
| **HVAC (heating, ventilation and air conditioning)** | Clean rooms, isolators, hazardous area ventilation |
| **Electric power and backup** | Everything |

## 2. Place in the process

```mermaid
flowchart TB
    subgraph U["UTILITIES"]
        W["Water systems<br/>purified water, WFI"]
        S["Steam systems<br/>plant and clean steam"]
        G["Gases<br/>nitrogen, compressed air"]
        T["Heating and cooling<br/>loops"]
        V["Vacuum"]
        H["HVAC"]
        P["Power and backup"]
    end
    U --> R["Peptide reactor"]
    U --> C["Cleavage and filter-dryer"]
    U --> HP["HPLC and TFF"]
    U --> FD["Freeze dryer"]
    U --> CV["Compounding and filtration"]
    U --> FL["Isolator and filling line"]
```

## 3. Anatomy and parts

### 3.1 Water for injection system

```
 city water ► [softener] ► [carbon filter] ► [reverse osmosis] ► [electrodeionisation] ► purified water tank
      purified water ► [still: distillation]  or  [membrane WFI train: ultrafiltration] ► WFI STORAGE TANK (hot, vented via filter)
      WFI storage tank ► [pump] ► [heat exchanger] ► DISTRIBUTION LOOP (continuously circulating, sloped, no dead legs) ► use points ► back to tank
                                      sensors on loop: conductivity, TOC, temperature, flow, pressure
```

| Part | What it is | How it works | How it fails |
|---|---|---|---|
| **Pre-treatment** | Softener, carbon filter, particle filters | Removes hardness, chlorine and particles that would foul the later stages (general knowledge) | Breakthrough, fouling |
| **Reverse osmosis (RO)** | Membranes pressurised so water passes while salts are rejected | Large reduction of dissolved ions and organics | Membrane fouling, leak |
| **Electrodeionisation (EDI)** | Ion-exchange resin with an electric field | Polishes water continuously without chemical regeneration | Scaling, power faults |
| **Distillation (still)** | Evaporator and condenser, such as multiple-effect or vapour compression | Boils water and condenses the clean steam; WFI was historically made by distillation [1] | Scaling, carry-over |
| **Membrane WFI route** | Softeners, carbon, UV, particle filtration, RO, EDI, ultrafiltration | Since 2017 the major pharmacopoeias allow membrane-based WFI; the source says membrane systems can reduce capital cost by up to 70% and operating cost by up to 90% compared with distillation [1] | Biofilm if not sanitised |
| **Storage tank** | Stainless tank with a hydrophobic vent filter, spray ball, level and temperature sensors | Holds WFI, usually kept hot (many sites above 65–80 °C, general knowledge) to resist microbial growth; the source describes sanitisation by hot water or ozone [1] | Vent filter wetting, temperature loss |
| **Distribution loop** | Sanitary piping, pumps, valves, heat exchangers, with continuous circulation, slope and no dead legs | Circulating, turbulent flow keeps microbes from settling; sampling and use-point valves take water off the loop | Dead legs, biofilm |
| **Sensors** | Conductivity, TOC (total organic carbon), temperature, flow, pressure | Show water quality continuously (Section 7) | Drift |
| **Control system** | PLC with alarms and trending | Records and alarms | – |

### 3.2 Clean steam and plant steam
A **boiler** makes plant steam from treated water. A **clean steam generator** makes steam from purified water (or WFI) so that the condensate meets WFI-like quality, since steam that touches product-contact surfaces must not carry contaminants (general knowledge). Parts: evaporator, separator (removes droplets), pressure control valve, condensate traps, piping with slope, pressure and temperature sensors.

### 3.3 Nitrogen
Either **delivered liquid nitrogen** stored in a bulk tank with a vaporiser, or an on-site **generator** that separates nitrogen from air with membranes or adsorption beds. Then: filters, pressure regulators, flow meters, distribution piping and **point-of-use sterile filters** where nitrogen touches sterile surfaces. Gas filters should be kept dry and integrity tested for gases that contact sterilised materials. [2]

### 3.4 Compressed air
Compressor, receiver tank, **dryer** (removes water), oil filters, pressure regulators and distribution piping. Air that touches product is filtered to a defined quality; instrument air for valves is dry and clean (general knowledge).

### 3.5 Heating and cooling loops
A **temperature control unit (TCU)** is a recirculating loop of fluid with a heater, a cooler (chiller or chilled-water exchanger), a pump, an expansion tank and control valves; it serves one or several jackets (general knowledge). Larger sites have **chilled water** and **hot water** headers. Silicone oil loops serve freeze-dryer shelves. [3]

### 3.6 Vacuum
Liquid-ring or dry screw pumps with condensers and solvent traps; two-stage rotary pumps for freeze dryers reaching 50–100 microbar. [3]

### 3.7 HVAC and clean rooms
Air handling units with filters (pre-filters, then HEPA at the final stage), cooling and heating coils, humidifiers or dehumidifiers, fans, dampers, ductwork, and sensors for temperature, humidity and pressure. Differential pressure keeps cleaner rooms at higher pressure than adjoining ones: the FDA guidance describes roughly 10–15 Pa between rooms of different classification, and at least 20 air changes per hour for ISO 8 supporting areas. [2] Aseptic processing areas need HEPA-filtered air under positive pressure. [4] A HEPA filter retains at least 99.97% of particles larger than 0.3 µm. [2]

### 3.8 Power
Switchgear, transformers, uninterruptible power supplies for control systems and critical instruments, and backup generators (general knowledge). Hazardous-area equipment uses explosion-protected designs.

## 4. Operating principle

- **WFI quality is controlled by the process and by constant monitoring.** The pharmacopoeia requirements cited: conductivity below 1.3 µS/cm at 25 °C; total organic carbon below 500 ppb (USP) or 0.5 mg/L (Ph. Eur. and JP); fewer than 10 CFU/100 mL of bacteria; endotoxin below 0.25 IU/mL. [1] The critical quality attributes are conductivity, TOC, bacteria and endotoxin. [1]
- **Microbes are prevented from growing** rather than only killed at the end: hot storage, continuous circulation, smooth sanitary piping without dead legs, and regular sanitisation (hot water or ozone). [1] The source describes five process controls: flow rate, pressure, temperature, microbial management and regular sanitisation. [1]
- **Steam sterilisation** relies on saturated steam at a defined temperature for a defined time; the colder the coldest point, the longer the hold (general knowledge). Condensate must drain, and air must be removed since air pockets stop heating.

## 5. How the main systems run

**WFI loop daily operation:** pump circulates water continuously; controllers hold loop temperature and flow; sensors log conductivity and TOC; operators sample use points on schedule; periodic hot sanitisation. **Steam-in-place (SIP) of a vessel (general knowledge):** air is displaced by steam, steam is held at about 121 °C or above for a set time at the coldest monitored point, condensate drains, the vessel is cooled and kept under positive pressure with sterile gas.

```mermaid
flowchart LR
    A["Feed water"] --> B["Pre-treatment"] --> C["RO"] --> D["EDI"] --> E["WFI generation<br/>distillation or membranes"] --> F["Hot storage tank"] --> G["Circulating loop"] --> H["Use points"]
    G --> F
```

## 6. Connections

Each utility reaches machines through **sanitary piping or tubing** with isolation valves, pressure regulators and filters, and returns condensate, waste or return fluid. Utility **quality and pressure are monitored at the use point**, since that is where product contact begins. The sensors report to the building or plant control system, and critical alarms go to the control room and maintenance.

```mermaid
flowchart LR
    UT["Utility plants"] --> DIST["Distribution piping<br/>with filters and valves"] --> UP["Use points on equipment"] --> EQ["Process equipment"]
    UP --> MON["Quality and pressure monitoring"] --> PLC["Control system and alarms"]
```

## 7. Instrumentation

### 7.1 Conductivity (WFI quality)
**Principle:** two electrodes with an alternating voltage; current depends on dissolved ions; pure water barely conducts. **Pharmaceutical use:** the limit is below 1.3 µS/cm at 25 °C. [1] Because conductivity rises with temperature, the sensor measures temperature too and corrects to 25 °C (general knowledge). **Signal path:** electrodes → transmitter → 4–20 mA or digital → controller → screen with limits. **Action:** an alarm and a **diversion valve** can divert water to drain when the reading exceeds the limit, instead of sending it to the loop.

*Worked example (illustrative):* a transmitter spans 0–2 µS/cm as 4–20 mA. A signal of 12.5 mA corresponds to (12.5 − 4)/16 × 2 = **1.06 µS/cm**, under the 1.3 limit; 16 mA = 1.5 µS/cm, which would alarm.

### 7.2 Total organic carbon (TOC)
An analyser oxidises organic molecules in the water with UV light (or other oxidation) into carbon dioxide and measures the increase in conductivity or CO₂ with a detector; the limit cited is below 500 ppb (USP). [1] Reported as a number on the screen with trend and alarm. (General knowledge on the principle.)

### 7.3 Temperature (loop and tank)
Pt100 chain as in [file 03, Section 5.6](../03-mab-end-to-end-process-and-bioreactor.md). Action: the heat exchanger valve modulates to hold hot-loop temperature; a low-temperature alarm warns of a sanitisation risk.

### 7.4 Flow and pressure
A flow meter (for example ultrasonic or vortex type, general knowledge) confirms circulation velocity; pressure transmitters ([HPLC file](preparative-hplc-system.md), Section 7.4) show loop pressure, with pump speed controlled by a variable-frequency drive.

### 7.5 HVAC sensors
Temperature and humidity sensors, differential pressure sensors (explained in the [aseptic filling file](aseptic-filling-isolator-line.md), Section 7.2), air velocity sensors, and particle counters. Monitoring of pressure differentials should be continuous and alarms investigated. [2]

### 7.6 Steam sterilisation monitoring
Temperature sensors at the **coldest point** (for example a drain), steam pressure transmitters, and chart or electronic records. The sterilisation cycle is a recipe with temperature and time conditions.

## 8. Control

Utility systems run on their own PLC or building management system, with alarms, trends and records. The process equipment requests utilities through valves or interfaces. Critical parameters are **alarmed and recorded**: WFI conductivity, TOC, temperature; differential pressures; steam pressure; nitrogen purity. A change to a setpoint (for example the WFI loop temperature) is made through change control, because water quality is part of the validated state (general knowledge). Related rule: US regulations require plumbing that supplies potable water under continuous positive pressure, with drains of adequate size and protection against back-siphonage. [5]

## 9. Cleaning, sanitisation and maintenance

Hot-water or ozone sanitisation of WFI systems [1]; periodic chemical cleaning of RO membranes; filter replacements; steam trap checks; calibration of all utility instruments; compressor and chiller maintenance; HEPA leak tests (the FDA guidance suggests twice a year for the aseptic room). [2]

## 10. Qualification and rules

Qualification of water and steam systems (installation, operation, performance over a long monitoring period); calibration on a written schedule [6]; the pharmacopoeia limits for WFI [1]; HEPA integrity testing [2]; continuous environmental monitoring and trend investigation. [2]

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **High conductivity** | Alarm | Divert to drain; investigate before use |
| **High TOC** | Alarm | Investigate source; product impact |
| **Loop temperature low** | Alarm | Restore; assess microbial risk |
| **Biofilm** | Rising microbial counts | Sanitise; investigate dead legs |
| **Nitrogen purity drop** | Oxygen sensor alarm | Stop use; investigate |
| **Pressure loss in compressed air** | Valves fail to their safe positions | Interlocks; restore supply |
| **HVAC differential pressure low** | Alarm | Stop aseptic filling; investigate [2] |
| **Power failure** | Equipment stops | Backup power; recovery |

## 12. Variants and scale

Small sites buy purified water; large sites make water on site and distribute it. WFI is made by distillation (multiple-effect or vapour compression) or membrane systems. [1] Gas and heat/cool can be supplied from central plants or local units.

## 13. Glossary

| Term | Meaning |
|---|---|
| **WFI** | Water for injection, the highest-grade pharmaceutical water |
| **RO / EDI** | Reverse osmosis / electrodeionisation |
| **TOC** | Total organic carbon |
| **CFU** | Colony-forming unit (a measure of living microbes) |
| **Endotoxin** | Fever-causing fragments of bacteria; limit below 0.25 IU/mL in WFI [1] |
| **Dead leg** | Piping stub where water stagnates |
| **TCU** | Temperature control unit |
| **SIP / CIP** | Steam-in-place / clean-in-place |
| **HEPA** | High-efficiency particulate air filter [2] |

## 14. Self-check questions

1. Name the four critical quality attributes of WFI and a limit for each.
2. Why is WFI circulated continuously and kept hot, and what are dead legs?
3. A transmitter spans 0–2 µS/cm as 4–20 mA and reads 14 mA. Is the water within the limit?
4. How does a TOC analyser work in outline?
5. Why must air be removed from a vessel before steam sterilisation?
6. What differential pressure and air change rate does the FDA guidance describe for classified rooms?

## 15. Resources

All pages read on 29 Nov 2026.

1. **Xylem, "Water for Injection (WFI)"** application page: pharmacopoeia limits (conductivity, TOC, bacteria, endotoxin), distillation and membrane production, cost comparison, five process controls, sanitisation by hot water or ozone. Storage and distribution temperatures are not stated there. https://www.xylem.com/en-uk/applications/water-for-injection-wfi/
2. **US FDA, "Sterile Drug Products Produced by Aseptic Processing" guidance** (first ~100,000 characters read): pressure differentials, air changes, HEPA, gas filters, environmental monitoring. https://www.fda.gov/media/71026/download
3. **Wikipedia, "Freeze drying"**: silicone oil shelf circuit; two-stage rotary vacuum pump at 50–100 microbar. https://en.wikipedia.org/wiki/Freeze_drying
4. **US eCFR, 21 CFR Part 211 Subpart C** (§ 211.42 HEPA air for aseptic processing). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-C
5. (§ 211.48 plumbing, same page as source 4.)
6. **US eCFR, 21 CFR Part 211 Subpart I** (§ 211.160 calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- Water treatment train design, hot storage temperatures, TOC analyser principle, clean-steam generator design, nitrogen and compressed-air plants, TCU design, HVAC components, steam-in-place conditions, all worked examples, and control/alarm descriptions.
- Lilly's real utilities are not public.
