# Physical and Wet Chemistry Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 6 instruments · 15 instrument scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-6 and OQ-1 to OQ-4) are written once, in the [master guide](00-iq-oq-pq-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and the instrument's own scripts. Every script ends with the same [closing steps](00-iq-oq-pq-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

**On this page**

- [pH meter](#8-ph-meter)
- [Karl Fischer titrator](#9-karl-fischer-titrator)
- [Freezing point osmometer](#10-freezing-point-osmometer)
- [Analytical balance](#11-analytical-balance)
- [Moisture analyser (loss on drying)](#12-moisture-analyser-loss-on-drying)
- [Rotational viscometer](#13-rotational-viscometer)

---

## 8. pH meter

[Picture, video and explanation](../qc-equipment-visual-guide.md#51-ph-meter) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

A pH meter is simple, so most labs use one short protocol for IQ and OQ. The electrode is a wear part: it is checked with buffers at every use.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-PH-1 and OQ-PH-2 |
| PQ | none | PQ-PH-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### PH: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Parts:** Record meter, electrode and temperature probe with serial or lot numbers. Check the electrode for cracks and air bubbles. | Undamaged, recorded |
| IQ-2 | **Settings:** Check resolution, buffer list, date, time and automatic temperature compensation. | Resolution 0.01 pH or better [1] |
| IQ-5 | **Buffers:** Check at least four certified buffers, for example pH 2, 4, 7 and 10, and their expiry dates. | In date, traceable |

### PH: own scripts

#### OQ-PH-1: Meter and temperature probe verification

**Objective:** To verify the meter and the temperature probe separately from the electrode.

**Prerequisites:** pH simulator (gives known millivolts), calibrated thermometer, water baths at two temperatures.

**Procedure:**

1. Connect the simulator and set 0 mV, +177.5 mV and −177.5 mV at 25 °C. Read the meter.
2. Put both temperature probes in the same bath and compare. Repeat in the second bath.

**Acceptance criteria:**

- Meter: pH 7.00, 4.00 and 10.00 within 0.02 (typical)
- Temperature: within 1 °C [1]

#### OQ-PH-2: Electrode calibration and check buffer verification

**Objective:** To verify that the electrode is healthy and reads true.

**Prerequisites:** Certified buffers, one of them not used for the calibration.

**Procedure:**

1. Calibrate with two or three buffers and read slope and offset.
2. Measure the check buffer.
3. Measure the pH 7 buffer six times, rinse in between and note the time to a steady value.

**Acceptance criteria:**

- Slope 90 to 105 %, offset within 30 mV [1]
- Check buffer within 0.05 pH [1]
- Six readings within 0.05 pH, steady within about one minute (typical)

#### PQ-PH-1: Measurement of real samples

**Objective:** To show that the meter works with your product.

**Prerequisites:** OQ passed. Product or buffer with a known pH.

**Procedure:**

1. Two analysts measure the sample three times each, following the SOP.

**Acceptance criteria:**

- Difference 0.1 pH or less (typical)

**When to repeat.** Calibration every day of use. Meter and temperature check once a year.

---

## 9. Karl Fischer titrator

[Picture, video and explanation](../qc-equipment-visual-guide.md#52-karl-fischer-titrator) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The titrator is right when it finds the known amount of water in a certified standard. Room moisture is the main enemy.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-KF-1 and OQ-KF-2 |
| PQ | none | PQ-KF-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### KF: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Cell and electrodes:** Check glass cell, stirrer, generator electrode, double platinum electrode and drying tube. | Complete, tight, drying agent fresh |
| IQ-2 | **Reagent and safety:** Check reagent type, expiry date, waste bottle and extraction. | As in the manual |
| IQ-6 | **Balance and printer link:** Send a weight from the balance to the titrator. | Same value on both |

### KF: own scripts

#### OQ-KF-1: Cell, burette and oven verification

**Objective:** To verify that the cell is dry and tight, and that the added volume and oven temperature are right.

**Prerequisites:** Fresh reagent, balance, water, calibrated thermometer.

**Procedure:**

1. **Drift:** start conditioning, wait until steady and record for ten minutes.
2. **Burette (volumetric type only):** dispense 10, 50 and 100 % of the volume into a weighed vessel and calculate the volume.
3. **Oven (only if fitted):** check the temperature at the setpoint used.

**Acceptance criteria:**

- Drift: low and steady, for a coulometer often 20 µg water per minute or less (typical)
- Burette: within 0.3 to 0.5 % at full volume (typical)
- Oven: within about 3 °C (typical)

#### OQ-KF-2: Water recovery verification

**Objective:** To verify that the titrator finds the known amount of water.

**Prerequisites:** Certified water standard, for example 1.0 mg/g or 0.1 mg/g; gas-tight syringe; balance.

**Procedure:**

1. **Accuracy and precision:** weigh the syringe, inject, weigh again. Repeat at least five times and calculate recovery and RSD.
2. **Linearity:** measure five rising amounts and draw water found against water added.
3. If an oven is fitted, repeat the recovery test with an oven standard.

**Acceptance criteria:**

- Mean recovery 97.5 to 102.5 % [2]
- RSD 2 % or less for 1 mg water, wider for smaller amounts (typical)
- Slope 0.975 to 1.025 [2]

#### PQ-KF-1: Water content of your product

**Objective:** To show that the method works with the real product.

**Prerequisites:** OQ passed. Product with a known water content.

**Procedure:**

1. Two analysts test the product on two days.
2. Add a known amount of water to one sample and calculate the recovery.

**Acceptance criteria:**

- Recovery 97.5 to 102.5 % [2]
- Difference between analysts within the protocol limit

**When to repeat.** Once a year. A water standard is measured daily or before each series.

---

## 10. Freezing point osmometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#53-freezing-point-osmometer) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperature sensor must see differences of a thousandth of a degree. So the tests use standards below, at and above the value of blood.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-OSM-1 |
| PQ | none | PQ-OSM-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### OSM: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-3 | **Place and parts:** Check level bench, no draught, probe straight and clean, sample tubes or tips of the right type. | As in the manual |
| IQ-5 | **Standards:** Check certificates of 50, 290 and 850 mOsm/kg standards. | In date, traceable |

### OSM: own scripts

#### OQ-OSM-1: Calibration, accuracy and precision verification

**Objective:** To verify correct and repeatable results below, at and above the value of blood.

**Prerequisites:** Certified standards: 50, 290 and 850 mOsm/kg; also 100, 500 and 1000 for linearity.

**Procedure:**

1. Calibrate with the 50 and 850 standards. Watch that each sample freezes on the trigger and not before.
2. **Accuracy:** measure 50 and 850 five times each, and the 290 reference.
3. **Precision:** measure ten fresh portions of 290.
4. **Linearity (if products are far from 290):** measure all levels and draw the line.

**Acceptance criteria:**

- 290 reference: within 2 mOsm/kg [3]
- 50 and 850: within the maker's limits, for example 2 mOsm/kg at 50 and about 1 % at 850 (typical) [3]
- Precision: standard deviation 2 mOsm/kg or less (typical)
- Linearity: r² 0.999 or more (typical)

#### PQ-OSM-1: Measurement of your products

**Objective:** To show that thick or protein-rich samples also give steady results.

**Prerequisites:** OQ passed. Two or three products and a placebo.

**Procedure:**

1. Two analysts measure each sample three times.

**Acceptance criteria:**

- Range within 3 to 5 mOsm/kg (typical)

**When to repeat.** Once a year. The 290 reference is measured on every day of use.

---

## 11. Analytical balance

[Picture, video and explanation](../qc-equipment-visual-guide.md#54-analytical-balance) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Almost every other result starts on the balance. The pharmacopoeia asks for two things: it must repeat well, and it must be accurate.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-BAL-1 |
| PQ | none | PQ-BAL-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### BAL: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Level and warm-up:** Set the bubble in the centre. Leave the balance switched on for the stated time, often overnight. | Level, warm |
| IQ-3 | **Table and room:** Check stone table, no vibration, no draught, no direct sun, steady temperature. | As in the manual |
| IQ-5 | **Weights:** Check the class and certificates of the test weights. | In date, class fits the balance |
| OQ-2 | **Internal adjustment:** start the built-in adjustment | Finishes without error |

### BAL: own scripts

#### OQ-BAL-1: Weighing performance verification

**Objective:** To verify that the balance repeats well and shows the true weight, over its range and over the whole pan.

**Prerequisites:** Certified weights. Balance level, warm and adjusted.

**Procedure:**

1. **Repeatability:** weigh one weight ten times, set to zero in between, and calculate the standard deviation s. If s is below 0.41 d, use 0.41 d (d = the smallest step on the display).
2. **Accuracy:** weigh a certified weight between 5 and 100 % of the capacity.
3. **Linearity and sensitivity:** weigh 25, 50, 75 and 100 % of the capacity, going up and down.
4. **Eccentricity:** put a weight of about one third of the capacity in the centre, then on four corners.

**Acceptance criteria:**

- Repeatability: 2 × s ÷ the smallest net weight you use is 0.10 % or less [4]
- Accuracy: within 0.10 % [4]
- Sensitivity near the capacity: 0.05 % or less [4]; linearity 0.05 % or the maker's limit (typical)
- Eccentricity: each corner within 0.05 % of the centre (typical)

#### PQ-BAL-1: Minimum weight and routine check

**Objective:** To show that the balance is good enough for your smallest weighing, on its real bench.

**Prerequisites:** OQ passed. Your weighing boat, small weights, daily check weights.

**Procedure:**

1. Repeat the repeatability test on the normal bench with the boat.
2. Calculate minimum weight = 2000 × s and multiply by a safety factor, for example 2 [4].
3. Do the daily check for two weeks and plot the values.

**Acceptance criteria:**

- Minimum weight is below the smallest amount you weigh
- All daily checks within the limits

**When to repeat.** Calibration by a service once or twice a year; daily or weekly check with weights.

---

## 12. Moisture analyser (loss on drying)

[Picture, video and explanation](../qc-equipment-visual-guide.md#55-moisture-analyser-loss-on-drying) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

It is a balance and a heater in one box, so both parts are tested, and then both together.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-LOD-1 |
| PQ | none | PQ-LOD-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### LOD: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Parts:** Check pan holder, aluminium pans, lamp and draft ring. | Complete |
| IQ-3 | **Place:** Free space around the hot lid, level bench, no draught, nothing that can burn nearby. | As in the manual |
| OQ-2 | **Lid and switch-off:** open the lid while heating; run a program with a time limit | Heater goes off; program ends as set (typical) |

### LOD: own scripts

#### OQ-LOD-1: Weighing and heating verification

**Objective:** To verify the balance part, the heater, and then both together.

**Prerequisites:** Certified 20 g weight, maker's temperature kit, SmartCal reference stick (about 8.5 g), thermometer and hygrometer.

**Procedure:**

1. **Balance:** weigh the 20 g weight ten times.
2. **Heater:** fit the temperature kit and check two temperatures, for example 100 and 160 °C.
3. **Whole system:** let the stick reach room temperature, set 10 minutes of standard drying, tare, spread the whole stick and start at once. Correct the result for room temperature and humidity.

**Acceptance criteria:**

- Balance: within 1 mg, standard deviation 1 mg or less (typical)
- Heater: within the kit limits, often 3 °C (typical)
- Whole system, example limits: 5.2 to 6.4 % at 100 °C, 9.9 to 11.7 % at 160 °C [5]

#### PQ-LOD-1: Comparison with the oven method

**Objective:** To show that the fast analyser agrees with the official oven test.

**Prerequisites:** OQ passed. Three batches of your granules, drying oven at 105 °C.

**Procedure:**

1. Test each batch three times in the analyser and three times in the oven.
2. Compare the means.

**Acceptance criteria:**

- Difference of the means 0.2 to 0.5 % or less, as set in the protocol (typical)

**When to repeat.** Once a year; balance and reference check monthly or weekly.

---

## 13. Rotational viscometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#56-rotational-viscometer) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The spring measures the drag. A standard fluid with a certified viscosity shows whether spring, bearing and speed are right.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-VISC-1 and OQ-VISC-2 |
| PQ | none | PQ-VISC-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### VISC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Set-up:** Level the instrument. Check guard leg, spindle set, coupling thread and temperature probe. | Level, no bent spindle |
| IQ-3 | **Temperature bath:** Check bath, tubing and thermometer. | Steady at 25.0 °C |

### VISC: own scripts

#### OQ-VISC-1: Mechanical verification

**Objective:** To verify bearing, zero, speed and temperature probe before a fluid is measured.

**Prerequisites:** Tachometer or stopwatch, calibrated thermometer. Instrument level.

**Procedure:**

1. **Bearing:** switch off the motor, turn the coupling by hand to a few percent, let go and watch it swing.
2. **Zero:** run the auto-zero without spindle.
3. **Speed:** time ten turns at a low and a high speed.
4. **Temperature probe:** compare with the thermometer in the bath.

**Acceptance criteria:**

- Bearing: swings freely and returns to zero [6]
- Zero: 0.0 % ± 0.1 % (typical)
- Speed: within 1 % (typical)
- Probe: within 0.5 °C or better (typical)

#### OQ-VISC-2: Viscosity accuracy verification

**Objective:** To verify the reading with a fluid of known viscosity.

**Prerequisites:** Certified oil in a 600 mL beaker, bath at 25.0 °C.

**Procedure:**

1. Bring fluid and spindle to 25.0 ± 0.1 °C and lower the spindle to the mark, without bubbles.
2. Choose speeds that give 10 to 100 % torque.
3. Wait at least five turns and read. Repeat five times.

**Acceptance criteria:**

- Error within 1 % of the full scale range plus 1 % of the fluid value [6]
- RSD 1 to 2 % or less (typical)

#### PQ-VISC-1: Viscosity of your product

**Objective:** To show that real products, which change when stirred, give steady results.

**Prerequisites:** OQ passed. One product batch.

**Procedure:**

1. Two analysts follow the full method: spindle, speed, time and temperature.

**Acceptance criteria:**

- Difference 5 to 10 % or less (typical)

**When to repeat.** Once a year; standard fluid check monthly or before use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| KF | Karl Fischer (a person's name, not an acronym) |
| LOD | Loss on Drying. In method validation, LOD means Limit of Detection |
| mOsm/kg | Milliosmole per Kilogram |
| OQ | Operational Qualification |
| pH | Usually read as Potential of Hydrogen |
| PQ | Performance Qualification |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| SOP | Standard Operating Procedure |

## Resources

Read on 30 and 31 Dec 2026.

1. **Thermo Fisher, pH measurement and USP <791>** (slope, offset, check buffer and temperature limits). https://documents.thermofisher.com/TFS-Assets/LED/brochures/pH-Measurement-in-Lab-Brochure-USP791-RevB-EN.pdf
2. **AZoM, Karl Fischer titration and Ph. Eur. 2.5.12** (recovery and slope limits). https://www.azom.com/article.aspx?ArticleID=24754
3. **Advanced Instruments, OSMO1 procedure** (teaching copy; 50, 290 and 850 mOsm/kg checks). https://ltac.medtraining.org/ltac/docs/custom/154/92559_Advanced%20Instruments%20OSMO1-Troy.pdf
4. **USP, Balances and weighing on an analytical balance, frequently asked questions** (chapter <41>, chapter <1251>). https://www.usp.org/frequently-asked-questions/balances-and-weighing-analytical-balance
5. **Mettler Toledo, SOP for the periodic SmartCal test** (steps and control limits for moisture analysers). https://www.mt.com/content/dam/non-indexed/po/labtec/05_Moisture_Analyzer/04_SOP/SOP_Periodic_SmartCal_Test_EN.pdf
6. **Brookfield, DV2T/DV2Pro manual** (calibration check, tolerance, oscillation test). https://www.eng.uc.edu/~beaucag/Classes/Characterization/DV2Pro_Manual.pdf
