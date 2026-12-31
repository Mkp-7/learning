# Quality Control Laboratory Instruments: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), testing at every stage · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Lilly's actual test methods are not public. This file explains the instruments a peptide injectable QC lab typically uses; everything not tied to a cited rule is general knowledge (see Resources).

**Pictures and videos:** labelled pictures and narrated videos of QC instruments are in the [QC equipment visual guide](qc-equipment-visual-guide.md). Test scripts for IQ, OQ and PQ are in the [qualification guide](qc-qualification/00-iq-oq-pq-master-guide.md).

---

## 1. Job

Decide, with data, whether materials, in-process samples and the finished product meet specification. US rules require laboratory controls with scientifically sound specifications and test procedures, testing of each batch against specification before release, and for sterile products tests for sterility and pyrogens. [1]

## 2. Place in the process

```mermaid
flowchart LR
    RM["Raw materials<br/>amino acids, solvents"] --> L["QC LAB"]
    IP["In-process samples<br/>crude peptide, HPLC fractions, pooled bulk"] --> L
    FP["Finished product<br/>filled containers"] --> L
    ST["Stability samples"] --> L
    ENV["Environmental and<br/>water samples"] --> L
    L --> R["Results to QA for<br/>release decision"]
```

## 3. Instrument map

| Instrument | What it measures | Typical use for tirzepatide |
|---|---|---|
| **Analytical HPLC / UPLC** | Purity, related substances, assay content | Peptide purity, impurity profile, strength (mg/mL) |
| **Mass spectrometer (LC-MS)** | Molecular mass | Identity (expected ~4813.5 Da), impurity identification |
| **UV-Vis spectrophotometer** | Absorbance | Concentration checks |
| **pH meter** | Hydrogen ion activity | Formulation pH (label 6.5–7.5 [2]) |
| **Osmometer** | Osmolality | Isotonicity of the solution |
| **Karl Fischer titrator** | Water content | Lyophilised or bulk powder moisture |
| **Gas chromatograph (headspace GC)** | Volatile solvents | Residual DMF, MTBE, acetonitrile |
| **Endotoxin test (LAL reader)** | Bacterial endotoxin | Final product and water |
| **Sterility test (isolator, incubators)** | Viable microbes | Finished product |
| **Particle counter (light obscuration)** | Sub-visible particles in liquid | Injection particulates |
| **Balances** | Mass | Weighing standards and samples |
| **Environmental monitoring** | Air and surface microbes and particles | Cleanrooms |
| **TOC analyzer and conductivity meters** | Water quality | Water for injection (see [water file](water-and-utilities.md)) |
| **Stability chambers** | Controlled storage | Shelf-life studies |
| **Elemental impurities (ICP-MS)** | Metals | Trace metals |

Each is detailed below.

---

## 4. Analytical HPLC / UPLC

Same hardware idea as the [preparative HPLC file](preparative-hplc-system.md), at small scale: **solvent reservoirs, degasser, high-pressure pump, autosampler, column oven, column, detector (UV or diode array), data system.** Differences: analytical columns are narrow (about 2–4.6 mm inside diameter) and sample amounts are micrograms; UPLC uses columns with sub-2 µm particles and runs at very high pressure (up to about 1000 bar) for faster, sharper separation (general knowledge).

**Sensors, as in the preparative file:** UV detector (Beer–Lambert, absorbance = ε·c·l), pressure transducers (strain gauge on a diaphragm), column oven RTD. **Reading path:** photodiode light → current → amplifier → ADC → data system → **chromatogram** on screen (peak area ∝ amount). **Change:** methods are fixed and validated; the analyst picks a method and injects; changes to method parameters need documented approval.

*Worked example (illustrative):* assay by external standard. Standard at 1.00 mg/mL gives peak area 50,000; sample gives 49,000 → sample ≈ 0.98 mg/mL (area ratio × standard).

## 5. Mass spectrometer (LC-MS)

```
 HPLC eluent ─► [ion source: electrospray] ─► [mass analyser] ─► [detector] ─► data system
```

| Part | Role |
|---|---|
| **Electrospray source** | A fine needle with high voltage sprays the liquid into charged droplets that shrink until ions escape into gas |
| **Vacuum system** | Pumps remove air so ions travel without colliding |
| **Mass analyser** (quadrupole, time-of-flight, Orbitrap) | Sorts ions by mass-to-charge ratio (m/z): a quadrupole uses oscillating electric fields to pass only one m/z at a time; time-of-flight measures how long ions take to fly a set distance (lighter ions arrive first) |
| **Detector** | An electron multiplier turns each arriving ion into a measurable electron pulse |

A peptide of mass M picks up several charges, so peaks appear at (M + z·1.007)/z; software deconvolutes the pattern to M. **Worked example:** for M ≈ 4813.5, the +5 charge state appears at (4813.5 + 5×1.007)/5 ≈ 963.7 m/z. The screen shows the spectrum and the deconvoluted mass; a match within a small tolerance supports identity (general knowledge).

## 6. UV-Vis spectrophotometer and pH meter and osmometer

- **UV-Vis:** lamp → wavelength selector (monochromator) → cuvette → photodiode; absorbance = log10(I0/I). Same Beer–Lambert chain as the HPLC detector.
- **pH meter:** glass electrode and reference electrode; potential follows the Nernst relation, about 59 mV per pH unit at 25 °C; a high-impedance amplifier reads the millivolts and a temperature sensor corrects; calibration with buffers (for example pH 4, 7, 10) sets the slope and offset. Screen shows pH; the label range is 6.5–7.5. [2]
- **Osmometer:** measures freezing-point depression (a cooled sample freezes at a lower temperature when more solute is present; a thermistor detects the freezing plateau) to give mOsm/kg.

## 7. Karl Fischer titrator

Measures water by a chemical reaction in which iodine reacts with water in a specific ratio; **coulometric** versions make iodine electrically at an electrode and count the charge needed until all water has reacted (Faraday's law: charge is proportional to water amount). A platinum electrode pair detects the endpoint as a sudden change in voltage or current. The screen shows water in µg or %. (general knowledge)

## 8. Headspace gas chromatograph (residual solvents)

```
 sample vial heated ─► [headspace sampler] ─► [GC inlet] ─► [column in oven] ─► [flame ionisation detector] ─► data system
```
Volatile solvents leave the heated sample into the gas above it; a carrier gas (helium, hydrogen or nitrogen) pushes a sample of that gas through a long thin column in an oven; compounds leave at different times by how they interact with the column; a **flame ionisation detector** burns the compounds in a hydrogen flame so that ions form and a small current flows (proportional to carbon amount); the current is amplified and appears as peaks. Limits for residual solvents come from ICH Q3C (general knowledge). Sensors: oven RTD, gas flow controllers, pressure sensors.

## 9. Bacterial endotoxin test (LAL) and sterility test

- **Endotoxin:** a reagent made from horse-shoe crab blood cells (or a recombinant version) reacts with endotoxin to form a clot or colour; a **kinetic chromogenic** reader measures how fast absorbance rises at 405 nm in a heated plate reader (37 °C ± 1 °C, RTD-controlled); a standard curve converts time to EU/mL (general knowledge).
- **Sterility test:** product is filtered or inoculated into growth media and incubated for 14 days; any cloudiness means growth; work happens in an isolator or clean room. US rules require sterility and pyrogen testing for sterile products. [1]

## 10. Light-obscuration particle counter (liquids)

A laser beam crosses a narrow flow cell; each particle blocks some light and creates a pulse in a photodiode whose size shows particle size. Counted by size bins (for example ≥10 µm and ≥25 µm) (general knowledge). Sensors: laser, photodiode, syringe pump for flow.

## 11. Balances

A **load cell** (electromagnetic force restoration in analytical balances: a coil pushes back against the weight and the current needed to keep the pan balanced is measured) gives very high accuracy; anti-vibration tables and draught shields; daily checks with certified weights. US rules require calibration of instruments at suitable intervals with written programs. [3]

## 12. Stability chambers

Insulated cabinets with refrigeration, heaters, humidifier and RTD/humidity probes; controller holds setpoints such as 5 ± 3 °C for refrigerated products and others per ICH conditions (general knowledge); data logged continuously with alarms. Stability testing must support expiry dating. [1]

## 13. Data integrity and records

Chromatography data systems hold raw data, processing methods, audit trails, electronic signatures; every result, including failures, is retained, and a failing result triggers an investigation (out-of-specification procedure) rather than retesting until a pass appears. Laboratory records must include complete data on all tests. [1]

## 14. Connections

Power, nitrogen and compressed gas lines, vacuum for MS, network to laboratory information system (LIMS) and data system, HVAC controlled lab, purified water.

## 15. Failure modes

| Problem | What you see | Response |
|---|---|---|
| Retention time drift in HPLC | Peaks move | Check mobile phase, column, temperature |
| Ghost peaks | Extra peaks in blanks | Clean system, check solvents |
| MS sensitivity drop | Smaller signals | Clean source, calibrate |
| Titrator drift | High background water | Replace reagents, seal |
| Balance drift | Check weights fail | Level, calibrate |
| Out-of-specification result | Failing test | Formal investigation |

## 16. Glossary

| Term | Meaning |
|---|---|
| **Retention time** | Time a compound takes to leave the column |
| **m/z** | Mass divided by charge, the axis of a mass spectrum |
| **LAL** | Limulus amebocyte lysate, the endotoxin reagent |
| **LIMS** | Laboratory information management system |
| **OOS** | Out of specification |
| **Calibration** | Comparing an instrument with a known standard |

## 17. Self-check questions

1. Why does a peptide give several peaks in an electrospray mass spectrum?
2. Compute the +4 m/z for M = 4813.5.
3. How does a coulometric Karl Fischer titrator count water?
4. Why is retesting until a pass wrong?
5. Trace pH from the glass membrane to the screen.

## 18. Resources

All pages read on 29 Nov 2026 unless noted.

1. **US eCFR, 21 CFR Part 211 Subpart I** (§§ 211.160, 211.165, 211.166, 211.167, 211.194). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
2. **US FDA, Mounjaro prescribing information** (pH range, storage). https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
3. **US eCFR, 21 CFR Part 211 Subpart D** (equipment calibration): could not be fetched; relied on general knowledge of § 211.68. https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-D

### General knowledge (verify before formal use)

- All instrument descriptions, principles (Beer–Lambert, Nernst, Faraday, electrospray), the worked examples, ICH Q3C mention, 14-day sterility test duration, chamber conditions.
- Lilly's actual specifications and methods are not public.
