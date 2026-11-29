# Cleavage Reactor, Precipitation Vessel and Agitated Filter-Dryer: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 3 · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. The patent examples [1] are laboratory scale, and Lilly's real equipment is not public.

---

## 1. Job

Three linked jobs happen after the chain is built:
1. **Cleave:** cut the peptide off the resin beads and strip the permanent protecting caps with strong acid.
2. **Precipitate:** make the peptide drop out of solution as a solid by pouring the acid solution into a cold liquid it will not dissolve in.
3. **Isolate and dry:** collect the solid, wash it, and dry it to give the **crude peptide**.

- **In:** peptide-loaded resin; trifluoroacetic acid (TFA) cleavage cocktail; cold MTBE; wash solvent.
- **Out:** dry crude peptide powder; spent resin; a large volume of acidic, solvent-rich liquid waste.

## 2. Place in the process

```mermaid
flowchart LR
    SR["Peptide synthesis<br/>reactor"] --> CL["CLEAVAGE REACTOR"] --> PV["PRECIPITATION<br/>VESSEL"] --> FD["AGITATED FILTER-DRYER<br/>or centrifuge"] --> HP["Preparative HPLC"]
```

## 3. Anatomy and parts

```
 TFA cocktail tank ──► [pump] ─┐                 cold MTBE tank (0 °C) ──► [pump] ─┐
                               ▼                                                   ▼
 ┌─ CLEAVAGE REACTOR ──────────────┐   filtrate  ┌─ PRECIPITATION VESSEL ───────────┐
 │ agitator   jacket  temperature  │ ──[filter]─►│ agitator  jacket (cold)  RTD     │
 │ resin + acid mixture            │  (resin out)│ peptide drops out as a solid     │
 └─────────────────────────────────┘             └──────────────┬───────────────────┘
                                                                 ▼ slurry
        ┌─ AGITATED FILTER-DRYER (Nutsche type) ────────────────────────────────┐
        │ hydraulic lift/rotate agitator   jacketed vessel   filter plate (cloth)  │
        │ cake sits on the plate; wash, then heat + vacuum to dry; discharge valve │
        └───────────────┬─────────────────────────────────────────────────────────┘
                        ▼ mother liquor to waste   vacuum pump + condenser   N2
```

### Part by part

| Part | What it is | How it works / connects | How it fails |
|---|---|---|---|
| **Cleavage reactor** | A jacketed, stirred vessel made of acid-resistant material (glass-lined steel or special alloys); fluoropolymer-lined fittings | Holds the resin and cocktail for the cleavage time (the patent's analytical example: 2 hours at room temperature [1]) | Corrosion, lining damage |
| **Cleavage cocktail tank and pump** | A closed tank holding TFA with scavengers (TFA/water/triisopropylsilane/dithiothreitol in the patent example [1]) | Chemical-resistant pump or pressure transfer moves it in; amount checked by weight | Seal failure, leak of corrosive liquid |
| **Filter or filter plate** | Porous plate or a separate filter | Separates the liquid (now containing the peptide) from the spent resin beads, which stay behind | Clogging |
| **Precipitation vessel** | A cooled, stirred tank | Holds 7–10 volumes of cold (0 °C) MTBE [1]; the acid solution is added slowly while stirring, and the peptide forms a solid | Poor mixing gives gummy or very fine solids that clog filters |
| **Agitated filter-dryer (Nutsche filter-dryer)** | A dished vessel with a **filter plate** at the bottom, a multipurpose agitator that moves along and across the shaft axis (height adjustable), a **jacket** (limpet jacket and jacketed bottom dish), a **hydraulic power pack** that raises, lowers and rotates the agitator, and a **discharge valve** [2] | Does filtering, washing, drying and discharging in **one closed vessel** [2] | Cake cracking, blocked plate, hydraulic leaks |
| **Filter plate / cloth** | Perforated support with metallic or non-metallic mesh, welded multi-layer mesh or sintered wire mesh [2] | Retains solids and lets liquid or gas pass | Mesh damage, blinding |
| **Hydraulic lift and rotation** | Oil tank, pump, control valves, cylinders; oil pressure ranges from 2 to 80 kg/cm² in the source's example [2] | Lowers the agitator onto the cake to smooth it, lifts it away, rotates to push the dry cake toward the discharge port [2] | Oil leak, seal wear |
| **Vacuum system and condenser** | Vacuum pump with a cooled condenser | Pulls solvent vapour off during drying and traps it; supports high solvent recovery [2] | Pump failure, condenser overload |
| **Nitrogen supply** | Inert gas | Keeps oxygen out; an inert gas atmosphere can be maintained [2] | Supply loss |
| **Centrifuge (alternative)** | A spinning basket with a cloth | Spins liquid out of the solid, then solids are scraped or dried elsewhere (general knowledge) | Imbalance, vibration |
| **Charging and discharging containment** | Closed transfer valves, glove-boxes or isolators for discharge | Protects the operator from the potent powder [2] | Seal failure |
| **Materials of construction** | Options include Hastelloy C-276 and C-22, stainless steel, rubber-lined steel, borosilicate glass 3.3 where visibility matters [2] | Chosen for chemical resistance to TFA and solvents | Wrong material, corrosion |

## 4. Operating principle

**Cleavage.** Strong acid breaks the bond holding the peptide to the resin and removes the permanent protecting groups. **Scavengers** such as water and triisopropylsilane trap the reactive cations that this releases so they do not attach to the peptide. [3] The crude product is a **TFA salt**. [3]

**Precipitation.** Peptides dissolve in TFA but not in MTBE. Pouring the filtrate into 7 to 10 volumes of cold MTBE makes the peptide fall out of solution as a solid. [1] The solid is then aged for about 30 minutes, centrifuged or filtered, decanted and washed with MTBE. [1]

**Filtering and drying in a Nutsche unit.** Filtration runs under vacuum or pressure in the closed vessel. Heat and agitation keep the slurry fluid until most of the liquid has passed through the filter. Once filtration finishes the cake tends to crack, which breaks the vacuum and slows liquid removal, so the agitator keeps the cake uniform. The cake can be re-slurried for washing and refiltered. Drying happens in the same closed vessel. [2] The patent excerpt dries the crude peptide under vacuum at about 27–40 °C overnight. [1]

**Why one closed vessel?** Solvents stay in closed systems with minimal operator exposure, an inert gas atmosphere keeps cake contamination low, solvent recovery is very high, and combining steps saves labour. [2]

## 5. One full run

| Step | Action | Key equipment state |
|---|---|---|
| 1 | Transfer peptide-resin into the cleavage reactor | Reactor closed, nitrogen blanket |
| 2 | Add chilled cleavage cocktail slowly; control temperature | Cocktail pump on, jacket cooling, RTD watching |
| 3 | Mix for the cleavage time (for example 2 h [1]) | Agitator on, temperature held |
| 4 | Filter off spent resin; rinse with a little TFA | Filter valve open, nitrogen push |
| 5 | Pump filtrate into the cold MTBE (0 °C) | Precipitation vessel jacket at 0 °C, agitator on, slow addition [1] |
| 6 | Age the slurry about 30 min [1] | Agitator on, temperature held |
| 7 | Transfer slurry to the filter-dryer, filter, wash with MTBE [1] | Vacuum or pressure on, agitator smooths the cake |
| 8 | Dry under vacuum with jacket heat (about 27–40 °C [1]) | Vacuum on, jacket warm, condenser cold |
| 9 | Test drying end-point, discharge crude peptide into containers | Agitator lowered and rotated; contained discharge |

```mermaid
flowchart TB
    A["Resin plus cocktail<br/>stir 2 hours"] --> B["Filter off resin"]
    B --> C["Add filtrate into cold MTBE<br/>stir, peptide precipitates"]
    C --> D["Transfer slurry to filter-dryer"]
    D --> E["Filter and wash cake"]
    E --> F["Vacuum dry with warm jacket"]
    F --> G{"Dry enough?"}
    G -->|"no"| F
    G -->|"yes"| H["Discharge crude peptide"]
```

## 6. Connections

```mermaid
flowchart TB
    TCU["Temperature control units<br/>hot and cold fluid"] --> CR["Cleavage reactor jacket"]
    TCU --> PV["Precipitation vessel jacket"]
    TCU --> FDJ["Filter-dryer jacket"]
    N2["Nitrogen"] --> CR
    N2 --> FDV(("Filter-dryer"))
    HYD["Hydraulic power pack"] --> FDV
    VAC["Vacuum pump and condenser"] --> FDV
    TFAT["TFA cocktail tank"] --> CR
    MTBE["Cold MTBE tank"] --> PV
    CR --> PV --> FDV
    FDV --> WASTE["Waste solvent, scrubber"]
    PWR["Explosion-protected power"] --> FDV
```

## 7. Instrumentation

**Temperature (RTD in thermowell).** Same chain as [file 03, Section 5.6](../03-mab-end-to-end-process-and-bioreactor.md). Here it matters for two reasons: cleavage releases heat when acid is added, so the jacket must remove it; and precipitation is done cold (about 0 °C [1]), so the controller drives the jacket with a chilled fluid and watches for the temperature to stay near setpoint. *Illustrative:* a controller for the 0 °C vessel might use a 0–50 °C transmitter range, so 0 °C = 4 mA and 5 °C = 5.6 mA (4 + 16 × 5/50).

**Weight (load cells).** Same chain as in the [peptide synthesis reactor file](peptide-synthesis-reactor.md), Section 7.2: the cocktail and MTBE amounts are metered by weight, and the cake weight is followed during drying.

**Pressure and vacuum.** Pressure transmitters on the vessels and a vacuum gauge on the dryer use the diaphragm sensors explained in the [HPLC file](preparative-hplc-system.md), Section 7.4, and the vacuum gauge types in the [freeze dryer file](freeze-dryer.md), Section 7.3. A rising pressure drop across the filter plate shows the cake is clogging.

**Drying end-point.** The practical end-points (general knowledge): the amount of solvent collected in the condenser stops rising; the product temperature rises to meet the jacket temperature; the weight of the cake stabilises; and a sample's **loss on drying** is checked in the lab. The controller shows a trend of vapour or condenser mass and product temperature.

**Agitator position and torque.** A position sensor (linear encoder or limit switches) reports the agitator height; the drive's motor current shows torque, which rises when the cake is thick or dense. The controller limits how far the agitator may push into the cake (general knowledge).

**Level, gas detectors and oxygen.** Level switches in tanks, flammable-vapour detectors, and oxygen sensors on the nitrogen blanket (general knowledge).

## 8. Control

- **Recipe phases:** charge, cleave, filter, precipitate, age, filter-wash, dry, discharge.
- **Loops:** temperature PID on each jacket; vacuum control; agitator height and speed.
- **Interlocks (examples):** the agitator cannot rotate while lowered onto the plate unless the product is wet (to protect the cloth), the discharge valve cannot open under vacuum, acid addition stops on high temperature, the hydraulic system locks when doors are open.
- **How a change is made:** parameters such as drying temperature or hold times are recipe values; changing them goes through controlled change approved by quality, because production procedures must be approved by the quality control unit and deviations recorded and justified. [4]
- **Records:** weights, temperatures, times and drying trends go into the batch record. [5]

## 9. Cleaning, changeover and maintenance

- **Cleaning:** solvent rinses and cleaning agents; the filter plate and agitator are the hardest to clean; the discharge valve may be detached for cleaning. [2]
- **Corrosion care:** TFA is highly corrosive; seals and gaskets are fluoropolymer; the equipment is inspected for damage.
- **Maintenance:** filter cloth/plate replacement, hydraulic oil and seals, vacuum pump service, relief device checks, instrument calibration. Instruments and gauges must be calibrated on a written schedule. [6]

## 10. Qualification and rules

IQ/OQ/PQ, calibration of temperature, pressure, weight and vacuum instruments [6], written approved procedures [4], batch records [5], and cleaning validation (general knowledge). Hazardous-area classification and solvent handling follow occupational and environmental rules (general knowledge).

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **Gummy or fine precipitate** | Slow filtration, high pressure drop | Adjust addition rate, temperature, stirring; investigate |
| **Cake cracking** | Vacuum drops, uneven drying | Agitator smooths cake; adjust |
| **Cloth or plate blinding** | Rising pressure drop | Back-flush or replace; deviation |
| **Overheating during acid addition** | Temperature alarm | Slow addition; investigate product impact |
| **Hydraulic leak** | Oil on the floor, loss of lift | Stop; repair; contamination risk review |
| **Residual solvent too high** | Fails test | Continue drying; reprocess only with quality approval [4] |
| **Dust exposure** | Operator exposure alarm or monitoring | Containment review |

## 12. Variants and scale

- **Centrifuge plus separate vacuum dryer** instead of a filter-dryer.
- **Agitated Nutsche filters** that only filter and wash, with drying elsewhere. [2]
- **Cleavage directly on the synthesis reactor** (some plants cleave in place) (general knowledge).
- **Lab scale:** a funnel, a flask and a vacuum oven.

## 13. Glossary

| Term | Meaning |
|---|---|
| **Cleavage** | Cutting the peptide from resin and removing protecting groups [3] |
| **Scavenger** | Additive that traps reactive cations [3] |
| **Precipitation** | Forming a solid from solution by adding a non-solvent [1] |
| **MTBE** | Methyl tert-butyl ether, the non-solvent used here [1] |
| **Nutsche filter** | Filter with a flat plate, filtration under vacuum or pressure [2] |
| **Cake** | The solid layer on the filter |
| **Mother liquor** | The liquid that passes through |
| **Loss on drying** | Weight lost on drying, a measure of dryness |

## 14. Self-check questions

1. Why are scavengers added to the cleavage cocktail?
2. Why is the precipitation done in cold MTBE, and in what volume ratio?
3. What are the advantages of doing filtering, washing and drying in a single closed vessel?
4. What does the agitator do to the cake, and why?
5. How can the controller tell that drying has finished?
6. Which temperature setpoints in this equipment are cold, and how is each controlled?

## 15. Resources

All pages read on 29 Nov 2026.

1. **US Patent 12,304,938 B2** (excerpt): cleavage cocktail ratio and time, precipitation into 7–10 volumes of 0 °C MTBE, aging, centrifuging, washing, vacuum drying at about 27–40 °C. Laboratory scale. https://patents.google.com/patent/US12304938
2. **Wikipedia, "Agitated Nutsche filter"**: components, hydraulic lift, jacket, filtration, washing, drying, discharge, containment advantages, materials. https://en.wikipedia.org/wiki/Agitated_Nutsche_filter
3. **Wikipedia, "Peptide synthesis"**: TFA cleavage, scavengers, crude TFA salt. https://en.wikipedia.org/wiki/Peptide_synthesis
4. **US eCFR, 21 CFR Part 211 Subpart F** (§§ 211.100, 211.115). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
5. **US eCFR, 21 CFR Part 211 Subpart J** (§ 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
6. **US eCFR, 21 CFR Part 211 Subpart I** (§ 211.160 calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- The exact equipment arrangement, corrosion materials, centrifuge alternatives, drying end-point methods, interlocks, alarms, cleaning and failure-mode content, and the numerical 0–50 °C scaling example.
- Hazard and containment practice; hazardous-area rules.
- Lilly's real equipment is not public.
