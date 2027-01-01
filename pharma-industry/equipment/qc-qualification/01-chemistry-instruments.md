# Chemistry Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 7 instruments · 25 instrument scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-6 and OQ-1 to OQ-4) are written once, in the [master guide](00-iq-oq-pq-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and the instrument's own scripts. Every script ends with the same [closing steps](00-iq-oq-pq-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

**On this page**

- [HPLC / UPLC system](#1-hplc--uplc-system)
- [LC-MS (mass spectrometer)](#2-lc-ms-mass-spectrometer)
- [Headspace gas chromatograph (GC-FID)](#3-headspace-gas-chromatograph-gc-fid)
- [UV-Vis spectrophotometer](#4-uv-vis-spectrophotometer)
- [FT-IR spectrometer with ATR](#5-ft-ir-spectrometer-with-atr)
- [ICP-MS](#6-icp-ms)
- [TOC analyser](#7-toc-analyser)

---

## 1. HPLC / UPLC system

[Picture, video and explanation](../qc-equipment-visual-guide.md#41-hplc--uplc-system) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Each module is tested as one script: pump, temperature, injector, detector. PQ then tests the whole system with a real method.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-HPLC-1 to OQ-HPLC-4 |
| PQ | none | PQ-HPLC-1 |

### HPLC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Modules and column path:** Compare pump, degasser, autosampler, column oven, detector and software with the purchase order. Follow every tube from bottle to waste. | All modules present, serial numbers recorded, no leak at the fittings |
| IQ-3 | **Solvents and waste:** Check solvent tray above the pump, waste bottle in a tray, air extraction or filter caps. | As in the installation manual |
| IQ-6 | **Software link:** Open the chromatography data system and check that each module is seen with the right serial number and firmware. | All modules online, versions recorded |

### HPLC: own scripts

#### OQ-HPLC-1: Pump performance verification

**Objective:** To verify that the pump delivers the set flow and solvent mixture, without leaks.

**Prerequisites:** Calibrated flow meter (or volumetric flask and stopwatch), restriction capillary in place of the column, water, water with 0.5 % acetone.

**Procedure:**

1. **Leak:** block the outlet, let the pressure build up, stop the pump and watch the pressure.
2. **Flow:** set 0.5 mL/min, wait for steady pressure and read the flow six times. Repeat at the highest flow you use, for example 5.0 mL/min.
3. **Gradient:** with acetone water in line B and the detector at 265 nm, run steps of 0, 20, 40, 60, 80 and 100 % B, then a straight ramp.

**Acceptance criteria:**

- Leak: pressure drop within the maker's limit, no visible drops (typical)
- Flow: mean within 5 % of the setpoint, RSD 0.50 % or less [1]. Many labs set 2 % (typical)
- Gradient: each step within 2 % of the setpoint, ramp r² 0.999 or more [1]

#### OQ-HPLC-2: Temperature verification (column oven and autosampler)

**Objective:** To verify that column and samples are kept at the set temperature.

**Prerequisites:** Calibrated thermometer with a thin probe, vial with water.

**Procedure:**

1. **Column oven:** fix the probe at the column position. Set 40 °C, wait until steady and read every minute for ten minutes. Repeat at 80 °C or your highest setpoint.
2. **Autosampler:** put the probe in a vial with water, set 4 °C, wait at least one hour and read.

**Acceptance criteria:**

- Column oven: within 2 °C at 40 °C and 3 °C at 80 °C, stable within 1.0 °C [1]
- Autosampler: 2 °C to 7 °C at a 4 °C setpoint [1]

#### OQ-HPLC-3: Injector performance verification

**Objective:** To verify that every injection has the same volume and leaves nothing behind.

**Prerequisites:** Normal and strong caffeine standard, blank, test column.

**Procedure:**

1. **Precision:** inject the same vial six times and calculate the RSD of area and height.
2. **Carryover:** inject the strong standard, then a blank, and compare the peaks.

**Acceptance criteria:**

- Precision: area RSD 1 % or less, height RSD 2 % or less [1]
- Carryover: area 0.20 % or less, height 0.40 % or less at 20 µL [1]

#### OQ-HPLC-4: Detector performance verification

**Objective:** To verify wavelength, noise and linear response of the detector.

**Prerequisites:** Caffeine standards at five levels (or the built-in holmium filter for the wavelength), pure solvent. Lamp on for at least one hour.

**Procedure:**

1. **Wavelength:** scan caffeine and note the positions near 205, 245 and 273 nm.
2. **Noise and drift:** record the baseline for 20 minutes.
3. **Signal to noise:** inject the dilute standard and compare the peak with the noise.
4. **Linearity:** inject the five levels and draw area against concentration.

**Acceptance criteria:**

- Wavelength: each within 2 nm [1]
- Diode array: noise 0.050 mAU or less, drift 5 mAU per hour or less. Variable wavelength: 0.040 and 0.500 [1]
- Signal to noise: 3000 or more in the maker's test [1]
- Linearity: r² 0.999 or more, response factor RSD 5 % or less [1]

#### PQ-HPLC-1: System suitability with a routine method

**Objective:** To show that the complete system gives right results with your own method, on more than one day.

**Prerequisites:** OQ passed. Your most demanding method with its column and standard, and a batch with a known result.

**Procedure:**

1. Run a blank, the standard six times and the resolution solution.
2. Check tailing, plates, resolution and RSD against the method.
3. Test the known batch.
4. Repeat on another day, with a second analyst if possible.

**Acceptance criteria:**

- All system suitability limits of the method are met; area RSD often 2.0 % or less for an assay (typical)
- Known batch: difference within the protocol limit, for example 2.0 % (typical)

**When to repeat.** Usually once a year, and after repair of pump, injector or detector (repeat the tests that the repair can affect).

---

## 2. LC-MS (mass spectrometer)

[Picture, video and explanation](../qc-equipment-visual-guide.md#42-lc-ms-mass-spectrometer) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

First qualify the LC part with the HPLC scripts. The scripts here test only the mass spectrometer.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-LCMS-1 and OQ-LCMS-2 |
| PQ | none | PQ-LCMS-1 |

### LCMS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Vacuum system:** Record pump serial numbers, oil level and vent line. Pump down overnight. | Vacuum reaches the maker's value |
| IQ-3 | **Room and services:** Check nitrogen supply and pressure, collision gas, exhaust line, power line, floor load and room temperature. | As in the site preparation guide |
| IQ-6 | **Software and tune files:** Record versions of the acquisition and evaluation software and save the first tune report. | Versions recorded, tune report filed |
| OQ-2 | **Source and gas interlocks:** open the source while running; close the gas supply for a short time | High voltage switches off; alarm appears (typical) |

### LCMS: own scripts

#### OQ-LCMS-1: Mass calibration, accuracy and resolution verification

**Objective:** To verify that the instrument finds the right mass and separates close masses.

**Prerequisites:** Maker's tuning mix, compound with a known exact mass, stable vacuum.

**Procedure:**

1. Run the automatic tune in positive and negative mode and print the report.
2. Measure the known compound and compare the measured with the true mass.
3. Measure the peak width at half height for a low, middle and high mass.

**Acceptance criteria:**

- Tune passes, all calibration masses found (typical)
- Mass accuracy: single and triple quadrupole within 0.2 m/z; TOF within 3 ppm; Q-TOF 0.5 m/z for the quadrupole and 3 ppm for the TOF [2]
- Peak widths within the maker's limit for the model (typical)

#### OQ-LCMS-2: Sensitivity, precision and linearity verification

**Objective:** To verify that the system can measure small amounts again and again.

**Prerequisites:** Test compound named by the maker (for example reserpine), standards at several levels, blank.

**Procedure:**

1. **Sensitivity:** inject the named amount and calculate signal to noise.
2. **Precision:** inject six times and calculate the RSD of the area.
3. **Carryover:** inject the high standard, then a blank.
4. **Linearity:** inject each level and draw the line.

**Acceptance criteria:**

- Signal to noise: limit for the model, for example 100 or more for a TOF [2]
- Precision: RSD 10 % or less; Q-TOF 20 % or less [2]
- Carryover: 1.00 % or less [2]
- Linearity: r² 0.98 or more [2]

#### PQ-LCMS-1: Identity test over a routine sequence

**Objective:** To show that your product is identified correctly and that the signal stays steady over a long run.

**Prerequisites:** OQ passed. Reference standard of your product, control sample, your own method.

**Procedure:**

1. Run the standard and compare the calculated molecular mass with the theoretical one.
2. Run a typical sequence with real samples.
3. Inject the control at the start, in the middle and at the end.

**Acceptance criteria:**

- Mass within the limit of the method, correct charge pattern (typical)
- Control stays within the method limit, for example 15 % (typical)

**When to repeat.** Once a year with the service. Mass calibration follows the maker's interval and is checked before use.

---

## 3. Headspace gas chromatograph (GC-FID)

[Picture, video and explanation](../qc-equipment-visual-guide.md#43-headspace-gas-chromatograph-gc-fid) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperatures and gas flows decide the result. A leak is the most common fault, so the leak test comes first.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-GC-1 to OQ-GC-3 |
| PQ | none | PQ-GC-1 |

### GC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Safety:** Check hydrogen sensor or shut-off, exhaust of hot oven air, space behind the oven. | Installed and tested |
| IQ-2 | **Column and liner:** Record type, length, inner diameter and serial number of the test column, and the type of liner and septum. | As in the protocol |
| IQ-3 | **Gases:** Check type, purity and pressure of carrier gas, hydrogen and air. Check gas filters and leak-test every connection. | Purity as in the manual; no leak |

### GC: own scripts

#### OQ-GC-1: Gas and inlet verification

**Objective:** To verify that the gas path is tight and the gas flows are right. A leak spoils every later test, so this script comes first.

**Prerequisites:** Blank ferrule, calibrated pressure meter and gas flow meter.

**Procedure:**

1. **Leak:** close the column outlet and vents, bring the inlet to the test pressure, close the supply and watch the pressure for five minutes.
2. **Pressure:** set 25 psi and read the meter.
3. **Flows:** measure hydrogen, air and make-up gas one by one at the detector.

**Acceptance criteria:**

- Leak: change between −2.0 and +0.5 psi in 5 minutes [3]; European network guide: 15 kPa or less [4]
- Pressure: within 1.2 psi [3]
- Flows: within 10 % of the setpoint or 0.5 mL/min, whichever is larger [3]

#### OQ-GC-2: Temperature verification (column oven and headspace sampler)

**Objective:** To verify all heated zones that affect the result.

**Prerequisites:** Calibrated thermometer with a thin probe, test mix.

**Procedure:**

1. **Column oven:** fix the probe near the column, set 100 °C, wait and read for ten minutes. Repeat at 230 °C.
2. **Oven programme:** run the same programme three to six times and compare the retention times.
3. **Headspace:** measure vial oven, loop and transfer line at the setpoints of your method.

**Acceptance criteria:**

- Column oven: within 1.0 % of the setpoint in kelvin, stable within 0.5 °C [3]
- Programme: RSD of retention time 1 % or less [3]; 2 % or less [4]
- Headspace: vial oven, loop and transfer line within 4 °C, vial heater within 2 °C [3]; vial heater within 4 °C [4]

#### OQ-GC-3: Injection and detector performance verification

**Objective:** To verify that injector, headspace sampler and detector give steady, correct signals.

**Prerequisites:** Test mix or solvent standards at five levels, six vials with 0.5 % ethanol in water, empty vial. Flame lit and stable.

**Procedure:**

1. **Noise and drift:** record the baseline for 20 minutes.
2. **Injection precision:** inject the test mix six times.
3. **Headspace precision:** run the six ethanol vials.
4. **Carryover:** run the high standard, then an empty vial.
5. **Linearity:** inject the five levels and draw the line.

**Acceptance criteria:**

- Noise 0.10 pA or less, drift 2.50 pA per hour or less [3]
- Injection: area RSD 3 % or less [3] [4]
- Headspace: area RSD 5 % or less [4]
- Carryover: 1 % or less [3]; 0.2 % or less [4]
- Linearity: r² 0.999 or more [4]

#### PQ-GC-1: Residual solvent test with a routine method

**Objective:** To show that the real method works on this system and with your product.

**Prerequisites:** OQ passed. Solvent standard at the limit, product with and without a known added amount of solvent.

**Procedure:**

1. Run a blank, the standard six times and the sensitivity solution.
2. Check the resolution of the critical pair.
3. Test the product with and without added solvent and calculate the recovery.

**Acceptance criteria:**

- All limits of the method are met; signal to noise at the limit often 10 or more, RSD often 15 % or less (typical)
- Recovery often 80 to 120 % (typical)

**When to repeat.** Usually once a year. After a change of column only system suitability is needed, not a new OQ.

---

## 4. UV-Vis spectrophotometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#44-uv-vis-spectrophotometer) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Two things must be right: the wavelength and the absorbance. All tests use certified reference materials, sealed cells or filters with a certificate.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-UV-1 to OQ-UV-3 |
| PQ | none | PQ-UV-1 |

### UV: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Cell holder and lamp:** Record lamp type and hours. Check that the cell holder is clean and holds the cell without play. | Recorded, no play |
| IQ-3 | **Place:** Level bench, no direct sun, no vibration, no draught. | As in the manual |
| IQ-5 | **Reference materials:** Check certificates of the holmium, dichromate and stray light cells. | In date, traceable |

### UV: own scripts

#### OQ-UV-1: Wavelength and resolution verification

**Objective:** To verify that the wavelength scale is right and close peaks are separated.

**Prerequisites:** Certified holmium oxide cell; 0.02 % toluene in hexane. Lamps warm.

**Procedure:**

1. **Wavelength:** scan the holmium cell from 240 to 650 nm six times and compare the peaks, for example 241, 287, 361, 451 and 537 nm, with the certificate.
2. **Resolution:** scan toluene from 260 to 280 nm and divide the maximum near 269 nm by the minimum near 266 nm.

**Acceptance criteria:**

- Wavelength: within 1 to 2 nm depending on range and model, standard deviation 0.5 nm or less [5]
- Resolution: ratio 1.6 or more, or as the method requires [5]

#### OQ-UV-2: Photometric performance verification

**Objective:** To verify that the absorbance is true, repeatable and linear.

**Prerequisites:** Certified potassium dichromate cells in rising strength or neutral glass filters, blank cell.

**Procedure:**

1. **Accuracy:** zero with the blank, then measure each cell at 235, 257, 313 and 350 nm.
2. **Precision:** measure one cell six times without moving it, then six times taking it out.
3. **Linearity:** draw absorbance against concentration for the set of cells.

**Acceptance criteria:**

- Accuracy: within 0.010 A or 1.0 %, whichever is larger; glass filters within 0.008 A [5]
- Precision: standard deviation 0.005 A or less, or 0.5 % [5]
- Linearity: r² 0.999 or more [5]

#### OQ-UV-3: Stray light and baseline verification

**Objective:** To verify that unwanted light and baseline noise do not change the result.

**Prerequisites:** 1.2 % potassium chloride (198 nm), sodium iodide (220 nm), sodium nitrite (340 nm), each with its blank.

**Procedure:**

1. **Stray light:** measure each solution against its blank at its wavelength.
2. **Baseline:** with the cell compartment empty, record the full range, then follow one wavelength for one hour.

**Acceptance criteria:**

- Stray light: absorbance 2.0 or more in the classic method (typical); 0.7 or more in the two-cell ratio method [5]
- Baseline: flat within about ±0.001 A; noise and drift within the maker's limit [5]

#### PQ-UV-1: Assay of a known solution

**Objective:** To show that instrument, cuvettes and analyst together give the right result.

**Prerequisites:** OQ passed. Reference standard and your method.

**Procedure:**

1. Prepare the standard twice, independently.
2. Measure both and compare the response factors.
3. Repeat on another day with a second analyst.

**Acceptance criteria:**

- Agreement within 2.0 % (typical)

**When to repeat.** Once or twice a year, and after a lamp change (wavelength and noise only).

---

## 5. FT-IR spectrometer with ATR

[Picture, video and explanation](../qc-equipment-visual-guide.md#45-ft-ir-spectrometer-with-atr) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The instrument compares band positions with a reference spectrum. So wave number accuracy matters most. A polystyrene film is the standard for almost every test.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-FTIR-1 and OQ-FTIR-2 |
| PQ | none | PQ-FTIR-1 |

### FTIR: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **ATR accessory:** Record crystal type (diamond, zinc selenide, germanium). Look at the crystal with a magnifier. | No scratch, clamp moves freely |
| IQ-3 | **Dry air:** Check desiccant colour, purge gas or humidity indicator. | Dry |
| IQ-6 | **Spectral library:** Record name and version of the library and who may change it. | Locked for analysts |

### FTIR: own scripts

#### OQ-FTIR-1: Wave number and resolution verification

**Objective:** To verify that bands appear at the right place and close bands stay separate.

**Prerequisites:** Certified polystyrene film. Instrument warm, fresh background.

**Procedure:**

1. Scan the film three to six times.
2. **Accuracy:** read the bands at 906.6, 1028.3, 1154.5, 1583.0, 1601.2, 2849.5 and 3060.0 cm⁻¹.
3. **Repeatability:** compare the positions between the scans.
4. **Resolution:** calculate the absorbance difference between 2870 and 2849.5 cm⁻¹, and between 1589 and 1583 cm⁻¹.

**Acceptance criteria:**

- Accuracy: each within 1.0 cm⁻¹ [6]. Check the wider limits of your pharmacopoeia for ATR
- Repeatability: often within 1 cm⁻¹ (typical)
- Resolution: more than 0.33 and more than 0.08 [6]

#### OQ-FTIR-2: Signal and ATR contact verification

**Objective:** To verify energy, stability and a repeatable sample contact.

**Prerequisites:** Clean, empty ATR accessory; powder standard.

**Procedure:**

1. **Signal to noise:** take two backgrounds one after the other and divide them (100 % line).
2. **Stability:** record 100 % lines over the time in the protocol.
3. **Contact force:** press the powder with the normal setting, scan, clean and repeat three times.

**Acceptance criteria:**

- Signal to noise: limit for the accessory, for example more than 8,500 to 1 for a diamond ATR [6]
- Stability: change of less than 1 % [6]
- Contact: band height similar each time, for example within 10 % (typical)

#### PQ-FTIR-1: Identification of known materials

**Objective:** To show that the right material is accepted and a wrong one is rejected.

**Prerequisites:** OQ passed. Reference standards of three to five materials you use, and one similar but wrong material.

**Procedure:**

1. Scan each material with the routine method and search the library.
2. Scan the wrong material against the right reference.

**Acceptance criteria:**

- Correct name is first in the list; match value above your limit, often 0.95 (typical)
- The wrong material is rejected

**When to repeat.** Once a year. A polystyrene check is often done daily or weekly.

---

## 6. ICP-MS

[Picture, video and explanation](../qc-equipment-visual-guide.md#46-icp-ms) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

It measures parts per billion, so the room, the acid and the tubes must be as clean as the instrument.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-ICPMS-1 and OQ-ICPMS-2 |
| PQ | none | PQ-ICPMS-1 |

### ICPMS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-3 | **Argon and exhaust:** Check argon purity and pressure, helium for the cell, exhaust flow above the torch. | As in the site guide |
| IQ-3 | **Cooling water:** Check chiller temperature, flow and pressure. | Within the maker's limits |
| IQ-3 | **Clean area:** Check air quality, acid grade and plastic ware. No glass for low levels. | As in the protocol |
| OQ-2 | **Plasma interlocks:** open the torch cover, stop the water or lower the argon, one at a time, as the manual allows | Plasma does not start, or goes off (typical) |
| OQ-2 | **Autosampler position:** move the needle to the corner positions and the rinse station | Needle enters the centre of each position [7] |

### ICPMS: own scripts

#### OQ-ICPMS-1: Tune and mass calibration verification

**Objective:** To verify that each metal is read at its own mass and that false signals are low.

**Prerequisites:** Tuning solution with lithium, yttrium, cerium and thallium. Plasma on for 30 minutes.

**Procedure:**

1. Run the autotune.
2. Read peak width and mass position.
3. Read the CeO/Ce (oxide) and Ce²⁺/Ce (doubly charged) ratios.

**Acceptance criteria:**

- Peak width 0.65 to 0.80 amu, mass axis within 0.1 amu [7]
- Ratios within the maker's limits, often below 2 % and 3 % (typical)

#### OQ-ICPMS-2: Sensitivity, background and stability verification

**Objective:** To verify a strong signal, a clean blank and steady readings.

**Prerequisites:** Tuning solution, for example 1 µg/L; clean dilute nitric acid.

**Procedure:**

1. **Sensitivity:** count lithium, yttrium and thallium.
2. **Background:** count the same masses in the acid blank.
3. **Stability:** measure the solution for 20 minutes and calculate the RSD.
4. **Precision:** measure the standard repeatedly from the autosampler.

**Acceptance criteria:**

- Sensitivity: above the maker's limit for the model [7]
- Background: for example 10 counts per second or less for lithium and yttrium, 30 or less for thallium [7]
- Stability: RSD 2.3 % or less, or 3.45 % or less, depending on the model [7]
- Precision: RSD 10 % or less [7]

#### PQ-ICPMS-1: Elemental impurity test with your product

**Objective:** To show that the method finds the right amount of metal in the real product.

**Prerequisites:** OQ passed. Mixed standards at 0.5 and 1.5 times the limit, a second-source standard, product with known added metals.

**Procedure:**

1. Calibrate with the blank and standards, then measure the second-source standard.
2. Prepare three spiked product samples and calculate the recovery.
3. Measure the 1.5 times standard at the start and the end of the run.

**Acceptance criteria:**

- Second-source standard: within 20 % of the true value (typical)
- Recovery: 70 to 150 %, the range used in USP <233> (typical)
- Drift: 20 % or less (typical)

**When to repeat.** Once a year with the service. Tuning is checked every day of use.

---

## 7. TOC analyser

[Picture, video and explanation](../qc-equipment-visual-guide.md#47-toc-analyser) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The analyser must find every kind of organic carbon. So it is tested with one compound that is easy and one that is hard to oxidise.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-TOC-1 and OQ-TOC-2 |
| PQ | none | PQ-TOC-1 |

### TOC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Reagents:** Check acid and oxidiser cartridges, lamp hours and membrane or resin. | In date, recorded |
| IQ-3 | **Water and waste lines:** Check sample line material, waste line, and vial or online connection. | As in the manual |
| IQ-6 | **Data output:** Check date, time, units (ppb or mg/L) and printer or network link. | Correct |

### TOC: own scripts

#### OQ-TOC-1: Accuracy, precision and linearity verification

**Objective:** To verify that known amounts of carbon are found over the working range.

**Prerequisites:** Reagent water with 0.10 mg/L carbon or less; certified standards, for example 250, 500, 750 and 1000 ppb.

**Procedure:**

1. **Blank:** measure the reagent water until the values are steady.
2. **Accuracy and precision:** measure the 500 ppb standard at least three times and subtract the blank.
3. **Linearity:** measure each level and draw the line.

**Acceptance criteria:**

- Blank: steady and within the protocol limit (typical)
- Accuracy: within the maker's limit, often 5 to 10 % (typical)
- Precision: RSD 3 % or less [8]
- Linearity: r² 0.99 or more (typical)

#### OQ-TOC-2: Inorganic carbon and conductivity verification

**Objective:** To verify that carbonate is not counted as organic carbon, and that the built-in conductivity sensor is right.

**Prerequisites:** Sodium bicarbonate solution with a known amount, certified conductivity standard.

**Procedure:**

1. Measure the bicarbonate solution and read the organic carbon result.
2. If the conductivity value is used, measure the standard at 25 °C.

**Acceptance criteria:**

- Organic carbon result stays close to the blank (typical)
- Conductivity: within the maker's limit, often 2 % (typical)

#### PQ-TOC-1: System suitability and real water points

**Objective:** To show that the analyser passes the pharmacopoeia test and works for your water system.

**Prerequisites:** OQ passed. Reagent water (rw), sucrose (rs) and 1,4-benzoquinone (rss), both at 0.50 mg/L carbon [9].

**Procedure:**

1. Measure the three solutions and calculate the response efficiency = 100 × (rss − rw) / (rs − rw).
2. Collect samples from the water loop on several days with the normal procedure.
3. Compare with a second qualified analyser or an outside laboratory.

**Acceptance criteria:**

- Response efficiency 85 to 115 % [10]
- Water below 0.50 mg/L [9]; both analysers agree within the protocol limit

**When to repeat.** Once a year. System suitability is repeated at the interval in your procedure, often monthly or before use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| amu | Atomic Mass Unit |
| ATR | Attenuated Total Reflectance |
| AU, mAU | Absorbance Unit, Milli-Absorbance Unit |
| FID | Flame Ionisation Detector |
| FTIR, FT-IR | Fourier Transform Infrared |
| GC | Gas Chromatography |
| GC-FID | Gas Chromatography with a Flame Ionisation Detector |
| HPLC | High-Performance Liquid Chromatography |
| ICP-MS | Inductively Coupled Plasma-Mass Spectrometry |
| IQ | Installation Qualification |
| LC-MS | Liquid Chromatography-Mass Spectrometry |
| m/z | Mass-to-Charge Ratio |
| OQ | Operational Qualification |
| ppb, ppm | Parts Per Billion, Parts Per Million |
| PQ | Performance Qualification |
| psi | Pound-force per Square Inch, a unit of pressure |
| Q-TOF | Quadrupole Time-Of-Flight |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| TOC | Total Organic Carbon |
| TOF | Time-Of-Flight |
| UPLC | Ultra-Performance Liquid Chromatography |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |

## Resources

Read on 30 and 31 Dec 2026.

1. **Agilent, Standard equipment qualification plan for LC** (tests, setpoints and limits). https://www.agilent.com/cs/library/service/public/Standard_EQP_LC.pdf
2. **Agilent, Standard equipment qualification plan for LC-MS.** https://www.agilent.com/cs/library/service/public/Standard_EQP_LCMS.pdf
3. **Agilent, GC operational qualification** (GC, FID and headspace tests and limits). https://www.agilent.com/cs/library/service/Public/GC%20Hardware_Operational%20Qual-Col2.pdf
4. **EDQM, OMCL Network guideline, Qualification of GC equipment (Annex 2).** https://www.edqm.eu/documents/52006/128968/omcl-annex-2-qualification-of-gc-equipment.pdf/16e74fd7-cdb9-1efc-2514-8d0cf782dc6a
5. **Agilent, Standard equipment qualification plan for UV-Vis.** https://www.agilent.com/cs/library/service/public/Standard_EQP_UVVIS.pdf
6. **Agilent, Standard equipment qualification plan for FT-IR.** https://www.agilent.com/cs/library/service/public/Standard_EQP_IR.pdf
7. **Agilent, ICP-MS operational qualification.** https://www.agilent.com/Library/service/Public/ICP%20Mass%20Spec%20Hardware_Operational%20Qual_Col2.pdf
8. **GE Sievers 900 manual, page 151** (relative standard deviation of 3 % or less for each standard). https://manualslib.com/manual/1461675/Ge-Sievers-900-Series.html?page=151
9. **Lab Manager, USP <643> and pharmaceutical water** (limit and suitability solutions). https://www.labmanager.com/usp-643-and-pharmaceutical-water-using-toc-for-purified-water-and-wfi-36132
10. **ERA, TOC accuracy, calibration, system suitability and verification essentials.** https://info.eraqc.com/hubfs/2026/pdf/TOC-Accuracy-Calibration-System-Suitability-Verification-Essentials.pdf?hsLang=en
