# Compounding Vessel and Sterilising Filter System: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 6a (drug product preparation) · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which.

---

## 1. Job

1. **Compound:** make the final liquid medicine: dissolve the freeze-dried peptide in water for injection with the buffer salts (and, for multi-dose products, preservatives), adjust the pH, and bring it to the exact concentration.
2. **Sterile-filter:** pass it through a **sterilising-grade 0.2 µm filter** so that what reaches the filling line is sterile.

The label lists the ingredients: sodium chloride and sodium phosphate dibasic heptahydrate in water for injection (single-dose), plus benzyl alcohol, glycerin and phenol (multi-dose), with pH 6.5–7.5 adjusted by hydrochloric acid and/or sodium hydroxide. [1]

## 2. Place in the process

```mermaid
flowchart LR
    DS["Drug substance powder<br/>weighed in dispensing booth"] --> CV["COMPOUNDING VESSEL<br/>dissolve, adjust pH, top up"] --> SF["STERILISING FILTER<br/>0.2 micron, integrity tested"] --> HT["Sterile holding vessel"] --> FL["Isolator and filling line"]
```

## 3. Anatomy and parts

```
   WFI ──► [flow meter / weight]                  acid / base bottles ──► [dosing pumps]
   buffer salts (weighed)                                      │
   drug substance (weighed, charged through a contained port)  │
        ┌──────────────── COMPOUNDING VESSEL (jacketed, sealed) ─────────────────┐
        │ agitator (top or bottom magnetic drive)   baffles?                     │
        │ ● pH probe   ● conductivity probe   ● RTD (thermowell)   ● level/weight │
        │ spray ball (cleaning)   vent filter 0.2 µm   sample valve   bottom valve│
        └──────────────────────────────┬─────────────────────────────────────────┘
                                       │ transfer pump or nitrogen pressure
                          [pre-filter 0.45 µm?]──► [STERILISING FILTER 0.2 µm]──► sterile holding vessel
                                          PT before, PT after (pressure drop)
                                          integrity tester connected to the filter housing
```
(The pre-filter is a common arrangement, general knowledge.)

### Part by part

| Part | What it is | How it works / connects | How it fails |
|---|---|---|---|
| **Compounding vessel** | A jacketed, closed stainless steel (or single-use bag in a holder) vessel with a mixer | Holds the batch; closed to limit bioburden and contamination | Poor mixing, foaming, cleaning residue |
| **Agitator** | Top-entry or bottom magnetic-drive mixer; low-shear blade | Dissolves powder without foaming and keeps the solution uniform; peptides and proteins can be sensitive to shear and foam (general knowledge) | Seal leak, vortex, foam |
| **Jacket and temperature unit** | Heat-transfer fluid | Holds the solution at a set temperature, typically cool for stability (general knowledge) | Slow response |
| **Water for injection supply** | A loop and take-off valve (see [water-and-utilities.md](water-and-utilities.md)) | Delivers the water in the bulk of the batch, measured by weight or flow | Quality excursion |
| **Weighing system (load cells)** | Strain-gauge cells under the vessel | Controls how much water and solution is added; gives final batch weight (chain in the [peptide reactor file](peptide-synthesis-reactor.md), Section 7.2) | Mounting force errors |
| **pH probe, conductivity probe, temperature probe** | Glass electrode, conductivity cell, Pt100 | Tells the controller the state of the solution (Section 7) | Drift, fouling |
| **Dosing pumps** | Small peristaltic or diaphragm pumps | Add hydrochloric acid or sodium hydroxide in small pulses | Over-dosing |
| **Vent filter** | A hydrophobic 0.2 µm filter on the vessel | Lets air in and out as the level changes, without allowing microbes in; gas filters should be kept dry and integrity tested [2] | Wetting, blockage |
| **Spray ball** | A nozzle inside the vessel | Distributes cleaning solution during cleaning in place | Blocked holes, shadow areas |
| **Transfer pump or nitrogen pressure line** | Pump (peristaltic, diaphragm) or gas push | Moves solution to the filter at a controlled pressure; filtration pressure must be limited so the filter is not stressed | Pulsation, over-pressure |
| **Pre-filter** | A coarse filter (for example 0.45 µm) | Removes particles and protects the final filter (general knowledge) | Clogging |
| **Sterilising-grade filter** | A **0.2 µm** pleated membrane in a capsule or housing | Bacteria-retentive membrane; validated by microbial challenge at worst-case conditions (a common test organism is *Brevundimonas diminuta*, with at least 10⁷ organisms per cm² of effective filter area); tested for integrity after use; generally discarded after a single lot unless repeated use is justified [2] | Damaged membrane, wrong material, flow-rate overload |
| **Filter integrity tester** | An instrument that pressurises the wetted filter with gas | Tests for leaks or large pores before and after use (**PUPSIT** before use after sterilisation, and post-use) [3] (Section 7.5) | Wrong wetting, leaks in the test setup |
| **Pressure transmitters** | Before and after the filter | Pressure drop shows clogging; maximum filtration pressure is monitored | Drift |
| **Sterile holding vessel or bag** | A closed sterile container | Holds the filtered solution until filling; connections after the final filter should be aseptic (for example sterile connectors) [3] | Contamination at connections |
| **Controller and screen** | PLC/HMI | Recipe sequencing, loops and records | – |

## 4. Operating principle

**Compounding.** The batch is built by weight: water for injection, salts and preservatives dissolved first, then the peptide powder, then pH adjustment, then a final top-up to the target weight or volume. Final concentration is confirmed by assay in the lab. The target product strengths on the label are 2.5 to 15 mg per 0.5 mL (single-dose) and per 0.6 mL dose (multi-dose). [1] *Worked example (illustrative):* a 5 mg per 0.5 mL strength corresponds to 10 mg/mL, so a 100 L batch needs 1.0 kg of peptide (100 L × 10 g/L) before overfill and assay corrections.

**Sterile filtration.** A sterilising-grade membrane retains microbes by physical size exclusion. It is the key step that makes an aseptically filled product sterile. The guidance recommends challenge validation, integrity testing after filtration to detect leaks or perforations, and discarding the filter after a single lot unless repeated use is justified. [2] Annex 1 expects integrity testing before use (after sterilisation, PUPSIT) and after use. [3]

**The integrity test.** A wetted membrane holds liquid in its pores by surface tension. Below a certain gas pressure no gas can push through except by slow diffusion; at the **bubble point**, bulk gas flow starts. An intact filter holds the pressure (a "pressure-hold" or "diffusion" test) or shows bubble point above a limit; a damaged one shows gas flow early. (General knowledge on the principle; the guidance requires the test, not a specific method. [2][3])

## 5. One full run

| Step | What happens | Equipment state |
|---|---|---|
| 1 | Vessel cleaned, sterilised or sanitised and checked; filters installed and flushed | Vessel empty; integrity test set up |
| 2 | Add about 80% of the water for injection by weight; start mixing; set temperature | WFI valve, load cells, agitator |
| 3 | Add salts (and preservatives for multi-dose [1]); dissolve | Agitator; conductivity rises |
| 4 | Add peptide drug substance through a contained transfer; dissolve gently | Low-speed agitator; avoid foam |
| 5 | Adjust pH to the range 6.5–7.5 [1] | Acid/base pumps pulse; pH PID |
| 6 | Top up to final weight with water for injection | Load cells; stop at target |
| 7 | Take samples for assay, pH and bioburden; wait for release to proceed | Sample valve |
| 8 | **PUPSIT:** integrity test the sterilised filter [3] | Tester connected |
| 9 | Filter into the sterile holding vessel under controlled pressure | Pressures, flow, temperature |
| 10 | **Post-use integrity test** of the filter [2][3] | Tester connected |
| 11 | Release to the filling line | Aseptic connection |

```mermaid
flowchart TB
    A["Add water and salts"] --> B["Add peptide, dissolve"] --> C["Adjust pH"] --> D["Top up to weight"] --> E["Sample, test"] --> F["Pre-use filter integrity test"] --> G["Filter into sterile holding vessel"] --> H["Post-use filter integrity test"] --> I["Release to filling"]
```

## 6. Connections

```mermaid
flowchart TB
    WFI["Water for injection loop"] --> CV(("Compounding vessel"))
    SALTS["Weighed ingredients<br/>contained charging"] --> CV
    ACID["Acid and base bottles<br/>and dosing pumps"] --> CV
    TCU["Temperature control unit"] --> CV
    N2["Sterile nitrogen or air<br/>through filters"] --> CV
    CV --> PUMP["Transfer pump"] --> FILT["Pre-filter and<br/>sterilising filter"] --> HOLD["Sterile holding vessel"] --> FILL["Isolator filling line"]
    CIP["Cleaning and steam supply"] --> CV
```

Utilities: water for injection, clean steam or cleaning chemicals, nitrogen or filtered compressed air, jacket fluid, electricity, vent connections.

## 7. Instrumentation

### 7.1 pH (glass electrode)
**Sensing element:** a thin pH-sensitive glass bulb and a reference electrode form a small cell whose voltage depends on the hydrogen-ion concentration, about 59 mV per pH unit at 25 °C (Nernst). The voltage source has a very high resistance, so a high-impedance amplifier reads it. **Signal path:** amplifier or transmitter → controller → scaled to pH → screen. **Action:** if pH is above 7.5 the controller pulses hydrochloric acid; if below 6.5 it pulses sodium hydroxide, with a **deadband** (for example setpoint 7.0, band ±0.1) and mixing time between additions so the probe sees the result before the next dose. **Calibration:** two-point calibration with pH 4 and pH 7 buffers before use, plus slope check. (General knowledge; sensor details follow the bioreactor's pH section in [file 03, Section 5.7](../03-mab-end-to-end-process-and-bioreactor.md).)

*Worked example (illustrative):* pH reads 7.62 with the target window 6.5–7.5. The controller doses 5 mL of dilute acid in 100 L; pH falls to about 7.55; wait for mixing; dose again; stop at 7.48.

### 7.2 Conductivity
Two electrodes with an alternating voltage; the current depends on dissolved ions (salt). The reading confirms that salts were added correctly (a wrong salt amount shifts conductivity). Temperature compensation is built in. Chain: electrode → transmitter → controller → screen with limits. Used as an **in-process check** (general knowledge).

### 7.3 Temperature (Pt100)
Same chain as [file 03, Section 5.6](../03-mab-end-to-end-process-and-bioreactor.md). Setpoint often around 15–25 °C for peptide solutions (general knowledge, product specific).

### 7.4 Weight (load cells)
Same chain as the [peptide reactor file](peptide-synthesis-reactor.md), Section 7.2. Accurate weighing matters because the batch is made by weight; a 100 L batch (about 100 kg) measured to ±0.1% is ±0.1 kg.

### 7.5 Filter pressure and integrity testing
**Pressure transmitters** before and after the filter ([HPLC file](preparative-hplc-system.md), Section 7.4) give the pressure drop. A rising drop at constant flow means clogging; a drop to nearly zero with a pressure-limited pump suggests a breach. **Integrity tester:** it pressurises the wetted filter with gas (nitrogen), holds the pressure and measures the **decay** (pressure-hold) or the gas flow with a precise **mass flow sensor** (diffusion test). The tester compares the result with the filter manufacturer's validated limit and prints PASS or FAIL. The result is part of batch certification and release. [3]

*Worked example (illustrative):* a pressure-hold test starts at 2.50 bar and runs for 5 minutes; the allowed decay is 0.05 bar; the result of 0.02 bar passes.

### 7.6 Level and others
Level switches or weighing for the holding vessel; bubble sensors in the transfer line; vent-filter pressure.

## 8. Control

- **Recipe phases:** charge water, charge solids, dissolve, adjust pH, top up, sample hold, filter, test, release.
- **Loops:** pH dosing loop with deadband; temperature PID; weight-based charging; filtration pressure limit.
- **Interlocks (examples):** filtration cannot start unless the pre-use integrity test is recorded as passed (where required); acid dosing stops if the agitator stops; transfer stops on filter pressure above limit.
- **How a change is made:** target values (pH limits, concentration, order of addition) belong to the approved master record, so a change goes through controlled change and quality approval. [4] The master record must be prepared, signed and independently checked by a second person. [5]
- **Records:** weights, pH and conductivity trends, filter test results and lot numbers go into the batch record. [5]

## 9. Cleaning, sterilisation and maintenance

- **Cleaning in place (CIP)** with spray balls, then rinse with water for injection; **sterilisation in place (SIP)** with clean steam or use of pre-sterilised single-use assemblies (general knowledge). The US rules require written procedures to prevent microbiological contamination of sterile products. [6]
- **Sterilising filters** are single-use or limited-use per lot. [2]
- **Maintenance:** probe replacement and calibration, seals, pump tubing, sensors on a written calibration schedule. [7]

## 10. Qualification and rules

Filter validation (challenge, compatibility, extractables); filter integrity testing before and after use [2][3]; aseptic connections after the final filter [3]; calibration of pH, conductivity, temperature, weight and pressure instruments [7]; independent second-person check of master records [5]; written procedures approved by the quality unit [4].

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **pH overshoot** | Reading beyond the window | Stop dosing; investigate; adjust by controlled steps |
| **pH probe drift** | Calibration check fails | Impact assessment; recalibrate |
| **Foaming** | Foam, level alarm | Reduce mixing; investigate |
| **Incomplete dissolution** | Haze, assay low | Continue mixing within limits |
| **Filter clogging** | Pressure drop rises; flow falls | Change filter; investigate |
| **Integrity test failure** | FAIL result | Do not release; retest per procedure; investigation [2] |
| **Wrong weight** | Load-cell fault | Verify with test weights |
| **Contamination at aseptic connection** | Positive bioburden | Quarantine batch; investigate |

## 12. Variants and scale

Stainless steel jacketed vessels (hundreds to thousands of litres), single-use bags with mixing, and small laboratory flasks. In-line dilution and continuous compounding exist (general knowledge). Filters range from small capsule filters to large cartridge housings.

## 13. Glossary

| Term | Meaning |
|---|---|
| **Compounding** | Preparing the final solution |
| **WFI** | Water for injection |
| **Sterilising-grade filter** | 0.2 µm membrane validated to retain bacteria [2] |
| **PUPSIT** | Pre-use post-sterilisation integrity test [3] |
| **Bubble point** | Gas pressure at which the wetted membrane starts to pass bulk gas |
| **Deadband** | Window where no correction is applied |
| **Overfill** | Slightly more than label volume added to allow for losses (general knowledge) |

## 14. Self-check questions

1. Why is the peptide powder added after the salts, and why is mixing gentle?
2. What are the label's pH limits, and how does the controller correct a pH of 7.62?
3. What does a 0.2 µm filter retain, and why is its integrity tested before and after use?
4. A pressure-hold test allows 0.05 bar decay in 5 minutes and shows 0.08. What happens next?
5. How many kilograms of peptide are needed for a 100 L batch at 10 mg/mL?
6. Why must connections after the sterilising filter be aseptic?

## 15. Resources

All pages read on 29 Nov 2026.

1. **US FDA, Mounjaro prescribing information**: composition, strengths, pH 6.5–7.5. https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
2. **US FDA, "Sterile Drug Products Produced by Aseptic Processing" guidance** (first ~100,000 characters read): sterilising filters, challenge validation, integrity testing, single-lot use; gas filters. https://www.fda.gov/media/71026/download
3. **Health Canada, Annex 1 "Production and specific technologies"**: PUPSIT, aseptic connections, closed systems. https://www.canada.ca/en/health-canada/services/drugs-health-products/compliance-enforcement/good-manufacturing-practices/guidance-documents/gmp-guidelines-annex-1-manufacture-sterile-drugs-0119/production-specific-technologies.html
4. **US eCFR, 21 CFR Part 211 Subpart F** (§§ 211.100, 211.113). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
5. **US eCFR, 21 CFR Part 211 Subpart J** (§§ 211.186, 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
6. (§ 211.113 sterile procedures, same page as source 4.)
7. **US eCFR, 21 CFR Part 211 Subpart I** (§ 211.160 calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- Vessel and mixer design, pre-filters, vent-filter behaviour, the integrity test principle (bubble point, pressure hold, diffusion) and tester operation, pH and conductivity sensor principles beyond file 03, dosing logic, CIP/SIP practice, interlocks, alarms, worked examples and scale options.
- Lilly's actual compounding process is not public.
