# Physical and Wet Chemistry Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 6 instruments · 54 test scripts · Written 31 Dec 2026*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Every instrument needs the 12 common IQ scripts first, and the 12 common software scripts if it has a computer. They are in the [master guide](00-iq-oq-pq-master-guide.md). This page adds the scripts that are special for each instrument.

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

### PH: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-PH-01 | **Parts** | Record meter, electrode and temperature probe with serial or lot numbers. Check the electrode for cracks and air bubbles. | Undamaged, recorded |
| IQ-PH-02 | **Buffers** | Check at least four certified buffers, for example pH 2, 4, 7 and 10, and their expiry dates. | In date, traceable |
| IQ-PH-03 | **Settings** | Check resolution, buffer list, date, time and automatic temperature compensation. | Resolution 0.01 pH or better [1] |

### PH: operation (OQ)

#### OQ-PH-01: Electronic (meter) check

| | |
|---|---|
| **Why** | Separates a fault in the meter from a fault in the electrode. |
| **You need** | pH simulator (a box that gives known millivolts) |
| **Steps** | 1. Connect the simulator.<br>2. Set 0 mV, +177.5 mV and −177.5 mV at 25 °C.<br>3. Read the meter. |
| **Accept if** | pH 7.00, 4.00 and 10.00 within 0.02 (typical) |
| **Record** | Readings |

#### OQ-PH-02: Temperature probe

| | |
|---|---|
| **Why** | pH changes with temperature. |
| **You need** | Calibrated thermometer, water baths at two temperatures |
| **Steps** | 1. Put both probes in the same bath.<br>2. Compare after the values are steady. |
| **Accept if** | Within 1 °C [1] |
| **Record** | Readings |

#### OQ-PH-03: Slope and offset

| | |
|---|---|
| **Why** | Shows the health of the electrode. |
| **You need** | Two or three buffers |
| **Steps** | 1. Calibrate.<br>2. Read slope and offset on the display. |
| **Accept if** | Slope 90 to 105 %, offset within 30 mV [1] |
| **Record** | Calibration report |

#### OQ-PH-04: Check buffer

| | |
|---|---|
| **Why** | Proves the calibration between its points. |
| **You need** | A different buffer, inside the range |
| **Steps** | 1. Measure the check buffer after the calibration. |
| **Accept if** | Within 0.05 pH of its value [1] |
| **Record** | Reading |

#### OQ-PH-05: Repeatability and response time

| | |
|---|---|
| **Why** | A slow electrode gives doubtful results. |
| **You need** | pH 7 buffer |
| **Steps** | 1. Measure six times and rinse in between.<br>2. Note the time to a steady value. |
| **Accept if** | Range 0.05 pH or less; steady within about one minute (typical) |
| **Record** | Readings |

### PH: performance (PQ)

#### PQ-PH-01: Real samples

| | |
|---|---|
| **Why** | Some samples are harder to measure than buffers. |
| **You need** | Your product or buffer with a known pH |
| **Steps** | 1. Two analysts measure the sample three times each. |
| **Accept if** | Difference 0.1 pH or less (typical) |
| **Record** | Results |

### PH: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-PH-01 | Parts | | | | |
| IQ-PH-02 | Buffers | | | | |
| IQ-PH-03 | Settings | | | | |
| OQ-PH-01 | Electronic (meter) check | | | | |
| OQ-PH-02 | Temperature probe | | | | |
| OQ-PH-03 | Slope and offset | | | | |
| OQ-PH-04 | Check buffer | | | | |
| OQ-PH-05 | Repeatability and response time | | | | |
| PQ-PH-01 | Real samples | | | | |

**When to repeat.** Calibration every day of use. Meter and temperature check once a year.

---

## 9. Karl Fischer titrator

[Picture, video and explanation](../qc-equipment-visual-guide.md#52-karl-fischer-titrator) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The titrator is right when it finds the known amount of water in a certified standard. Room moisture is the main enemy.

### KF: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-KF-01 | **Cell and electrodes** | Check glass cell, stirrer, generator electrode, double platinum electrode and drying tube. | Complete, tight, drying agent fresh |
| IQ-KF-02 | **Reagent and safety** | Check reagent type, expiry date, waste bottle and extraction. | As in the manual |
| IQ-KF-03 | **Balance and printer link** | Send a weight from the balance to the titrator. | Same value on both |

### KF: operation (OQ)

#### OQ-KF-01: Drift

| | |
|---|---|
| **Why** | Shows that the cell is tight and dry. |
| **You need** | Fresh reagent |
| **Steps** | 1. Start conditioning.<br>2. Wait until drift is steady.<br>3. Record for ten minutes. |
| **Accept if** | Low and steady, for a coulometer often 20 µg water per minute or less (typical) |
| **Record** | Drift |

#### OQ-KF-02: Burette accuracy (volumetric type)

| | |
|---|---|
| **Why** | The added volume is the result. |
| **You need** | Balance, water |
| **Steps** | 1. Dispense 10, 50 and 100 % of the burette volume into a weighed vessel.<br>2. Calculate the volume from the weight. |
| **Accept if** | Within 0.3 to 0.5 % at full volume (typical) |
| **Record** | Weights |

#### OQ-KF-03: Accuracy with certified water standard

| | |
|---|---|
| **Why** | The key test. |
| **You need** | Certified water standard, for example 1.0 mg/g or 0.1 mg/g; gas-tight syringe |
| **Steps** | 1. Weigh the syringe, inject, weigh again.<br>2. Repeat at least five times.<br>3. Calculate recovery. |
| **Accept if** | Mean recovery 97.5 to 102.5 % [2] |
| **Record** | Weights and results |

#### OQ-KF-04: Precision

| | |
|---|---|
| **Why** | Repeat values must agree. |
| **You need** | Same standard |
| **Steps** | 1. Calculate RSD. |
| **Accept if** | 2 % or less for 1 mg water, wider for smaller amounts (typical) |
| **Record** | RSD |

#### OQ-KF-05: Linearity (method suitability)

| | |
|---|---|
| **Why** | Shows that small and large amounts are both right. |
| **You need** | Standard in five rising amounts |
| **Steps** | 1. Measure five sample sizes.<br>2. Draw water found against water added.<br>3. Read the slope. |
| **Accept if** | Slope 0.975 to 1.025 [2] |
| **Record** | Graph |

#### OQ-KF-06: Oven temperature (if fitted)

| | |
|---|---|
| **Why** | Some samples release water only when heated. |
| **You need** | Calibrated thermometer, oven water standard |
| **Steps** | 1. Check the oven at the used setpoint.<br>2. Run the oven standard. |
| **Accept if** | Within about 3 °C; recovery as above (typical) |
| **Record** | Readings |

### KF: performance (PQ)

#### PQ-KF-01: Your product

| | |
|---|---|
| **Why** | The powder may dissolve slowly or react. |
| **You need** | Freeze-dried product with a known water content |
| **Steps** | 1. Two analysts test the product on two days.<br>2. Add a known amount of water to one sample and calculate recovery. |
| **Accept if** | Recovery 97.5 to 102.5 % [2]; difference between analysts within the protocol limit |
| **Record** | Results |

### KF: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-KF-01 | Cell and electrodes | | | | |
| IQ-KF-02 | Reagent and safety | | | | |
| IQ-KF-03 | Balance and printer link | | | | |
| OQ-KF-01 | Drift | | | | |
| OQ-KF-02 | Burette accuracy (volumetric type) | | | | |
| OQ-KF-03 | Accuracy with certified water standard | | | | |
| OQ-KF-04 | Precision | | | | |
| OQ-KF-05 | Linearity (method suitability) | | | | |
| OQ-KF-06 | Oven temperature (if fitted) | | | | |
| PQ-KF-01 | Your product | | | | |

**When to repeat.** Once a year. A water standard is measured daily or before each series.

---

## 10. Freezing point osmometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#53-freezing-point-osmometer) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperature sensor must see differences of a thousandth of a degree. So the tests use standards below, at and above the value of blood.

### OSM: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-OSM-01 | **Place and parts** | Check level bench, no draught, probe straight and clean, sample tubes or tips of the right type. | As in the manual |
| IQ-OSM-02 | **Standards** | Check certificates of 50, 290 and 850 mOsm/kg standards. | In date, traceable |

### OSM: operation (OQ)

#### OQ-OSM-01: Cooling and freezing

| | |
|---|---|
| **Why** | The sample must supercool and then freeze when triggered. |
| **You need** | 290 mOsm/kg reference |
| **Steps** | 1. Run three tests and watch the curve or status. |
| **Accept if** | Freezes on the trigger, not before; no error (typical) |
| **Record** | Curve or print |

#### OQ-OSM-02: Calibration and accuracy

| | |
|---|---|
| **Why** | Shows the right value at both ends. |
| **You need** | 50 and 850 mOsm/kg standards |
| **Steps** | 1. Calibrate with both standards.<br>2. Measure each five times. |
| **Accept if** | Within the maker's limits, for example 2 mOsm/kg at 50 and about 1 % at 850 (typical) [3] |
| **Record** | Ten readings |

#### OQ-OSM-03: Reference check

| | |
|---|---|
| **Why** | The value close to blood is the most used one. |
| **You need** | 290 mOsm/kg reference solution |
| **Steps** | 1. Measure the reference. |
| **Accept if** | 290 ± 2 mOsm/kg [3] |
| **Record** | Reading |

#### OQ-OSM-04: Precision

| | |
|---|---|
| **Why** | Repeat values must agree. |
| **You need** | 290 mOsm/kg reference |
| **Steps** | 1. Measure ten fresh portions.<br>2. Calculate the standard deviation. |
| **Accept if** | 2 mOsm/kg or less (typical) |
| **Record** | Ten readings |

#### OQ-OSM-05: Linearity

| | |
|---|---|
| **Why** | Needed when products are far from 290. |
| **You need** | 100, 290, 500, 850 and 1000 mOsm/kg |
| **Steps** | 1. Measure each and draw the line. |
| **Accept if** | r² 0.999 or more (typical) |
| **Record** | Graph |

### OSM: performance (PQ)

#### PQ-OSM-01: Your products

| | |
|---|---|
| **Why** | Thick or protein-rich samples can behave differently. |
| **You need** | Two or three products, placebo |
| **Steps** | 1. Two analysts measure each three times. |
| **Accept if** | Range within 3 to 5 mOsm/kg (typical) |
| **Record** | Results |

### OSM: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-OSM-01 | Place and parts | | | | |
| IQ-OSM-02 | Standards | | | | |
| OQ-OSM-01 | Cooling and freezing | | | | |
| OQ-OSM-02 | Calibration and accuracy | | | | |
| OQ-OSM-03 | Reference check | | | | |
| OQ-OSM-04 | Precision | | | | |
| OQ-OSM-05 | Linearity | | | | |
| PQ-OSM-01 | Your products | | | | |

**When to repeat.** Once a year. The 290 reference is measured on every day of use.

---

## 11. Analytical balance

[Picture, video and explanation](../qc-equipment-visual-guide.md#54-analytical-balance) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Almost every other result starts on the balance. The pharmacopoeia asks for two things: it must repeat well, and it must be accurate.

### BAL: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-BAL-01 | **Table and room** | Check stone table, no vibration, no draught, no direct sun, steady temperature. | As in the manual |
| IQ-BAL-02 | **Level and warm-up** | Set the bubble in the centre. Leave the balance switched on for the stated time, often overnight. | Level, warm |
| IQ-BAL-03 | **Weights** | Check the class and certificates of the test weights. | In date, class fits the balance |

### BAL: operation (OQ)

#### OQ-BAL-01: Internal adjustment

| | |
|---|---|
| **Why** | Corrects for the local gravity. |
| **You need** | Built-in weight |
| **Steps** | 1. Start the adjustment. |
| **Accept if** | Finishes without error |
| **Record** | Print |

#### OQ-BAL-02: Repeatability

| | |
|---|---|
| **Why** | The most important test for small amounts. |
| **You need** | One weight, any size, up to a few percent of the capacity |
| **Steps** | 1. Weigh the same weight ten times and set to zero in between.<br>2. Calculate the standard deviation s.<br>3. If s is below 0.41 d, use 0.41 d (d = the smallest step on the display). |
| **Accept if** | 2 × s ÷ the smallest net weight you use is 0.10 % or less [4] |
| **Record** | Ten readings |

#### OQ-BAL-03: Accuracy

| | |
|---|---|
| **Why** | The value must be true. |
| **You need** | Certified weight between 5 and 100 % of the capacity |
| **Steps** | 1. Set zero, put the weight on, read. |
| **Accept if** | Within 0.10 % [4] |
| **Record** | Reading |

#### OQ-BAL-04: Sensitivity

| | |
|---|---|
| **Why** | Same error over the whole range. |
| **You need** | Weight near the capacity |
| **Steps** | 1. Compare displayed and certified value. |
| **Accept if** | 0.05 % or less [4] |
| **Record** | Reading |

#### OQ-BAL-05: Linearity

| | |
|---|---|
| **Why** | Checks points between zero and maximum. |
| **You need** | Weights at 25, 50, 75 and 100 % of the capacity |
| **Steps** | 1. Weigh each one going up and going down. |
| **Accept if** | Each within 0.05 % or the maker's limit (typical) |
| **Record** | Table |

#### OQ-BAL-06: Eccentricity (corner load)

| | |
|---|---|
| **Why** | The boat is not always in the centre. |
| **You need** | Weight of about one third of the capacity |
| **Steps** | 1. Put the weight in the centre, then on four corners. |
| **Accept if** | Each within 0.05 % of the centre value (typical) |
| **Record** | Five readings |

### BAL: performance (PQ)

#### PQ-BAL-01: Minimum weight in your room

| | |
|---|---|
| **Why** | The real room has draught and vibration. |
| **You need** | Your weighing boat, small weights |
| **Steps** | 1. Repeat the repeatability test on the normal bench with the boat.<br>2. Calculate minimum weight = 2000 × s.<br>3. Multiply by a safety factor, for example 2 [4]. |
| **Accept if** | Minimum weight is below the smallest amount you weigh |
| **Record** | Calculation, label on the balance |

#### PQ-BAL-02: Routine check

| | |
|---|---|
| **Why** | Shows drift early. |
| **You need** | One or two certified weights |
| **Steps** | 1. Analysts do the daily check for two weeks.<br>2. Plot the values. |
| **Accept if** | All within the daily limits |
| **Record** | Control chart |

### BAL: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-BAL-01 | Table and room | | | | |
| IQ-BAL-02 | Level and warm-up | | | | |
| IQ-BAL-03 | Weights | | | | |
| OQ-BAL-01 | Internal adjustment | | | | |
| OQ-BAL-02 | Repeatability | | | | |
| OQ-BAL-03 | Accuracy | | | | |
| OQ-BAL-04 | Sensitivity | | | | |
| OQ-BAL-05 | Linearity | | | | |
| OQ-BAL-06 | Eccentricity (corner load) | | | | |
| PQ-BAL-01 | Minimum weight in your room | | | | |
| PQ-BAL-02 | Routine check | | | | |

**When to repeat.** Calibration by a service once or twice a year; daily or weekly check with weights.

---

## 12. Moisture analyser (loss on drying)

[Picture, video and explanation](../qc-equipment-visual-guide.md#55-moisture-analyser-loss-on-drying) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

It is a balance and a heater in one box, so both parts are tested, and then both together.

### LOD: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-LOD-01 | **Place** | Free space around the hot lid, level bench, no draught, nothing that can burn nearby. | As in the manual |
| IQ-LOD-02 | **Parts** | Check pan holder, aluminium pans, lamp and draft ring. | Complete |

### LOD: operation (OQ)

#### OQ-LOD-01: Balance part

| | |
|---|---|
| **Why** | The weight loss is a difference of two weights. |
| **You need** | Certified weight, for example 20 g |
| **Steps** | 1. Weigh the weight ten times.<br>2. Calculate mean and standard deviation. |
| **Accept if** | Within 1 mg; standard deviation 1 mg or less (typical) |
| **Record** | Readings |

#### OQ-LOD-02: Temperature

| | |
|---|---|
| **Why** | Too hot burns the sample, too cold leaves water behind. |
| **You need** | Maker's temperature kit with certificate |
| **Steps** | 1. Fit the kit in place of the pan.<br>2. Run the check at two temperatures, for example 100 and 160 °C. |
| **Accept if** | Within the kit limits, often 3 °C (typical) |
| **Record** | Report |

#### OQ-LOD-03: Whole system with a reference substance

| | |
|---|---|
| **Why** | Tests weighing and heating together. |
| **You need** | SmartCal reference stick (about 8.5 g), thermometer and hygrometer |
| **Steps** | 1. Let everything reach room temperature.<br>2. Set 10 minutes, standard drying, 70, 100, 130 or 160 °C.<br>3. Tare, spread the whole stick, start at once.<br>4. Correct the result for room temperature and humidity. |
| **Accept if** | Example of control limits: 5.2 to 6.4 % at 100 °C, 9.9 to 11.7 % at 160 °C [5] |
| **Record** | Result and room values |

#### OQ-LOD-04: Switch-off and lid safety

| | |
|---|---|
| **Why** | A hot lamp must not stay on. |
| **You need** | None |
| **Steps** | 1. Open the lid while heating.<br>2. Run a program with a time limit. |
| **Accept if** | Heater goes off; program ends as set (typical) |
| **Record** | Observation |

### LOD: performance (PQ)

#### PQ-LOD-01: Comparison with the oven method

| | |
|---|---|
| **Why** | The analyser is a fast copy of the official oven test. |
| **You need** | Three batches of your granules |
| **Steps** | 1. Test each batch three times in the analyser and in the oven at 105 °C. |
| **Accept if** | Difference of the means 0.2 to 0.5 % or less, as set in the protocol (typical) |
| **Record** | Table |

### LOD: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-LOD-01 | Place | | | | |
| IQ-LOD-02 | Parts | | | | |
| OQ-LOD-01 | Balance part | | | | |
| OQ-LOD-02 | Temperature | | | | |
| OQ-LOD-03 | Whole system with a reference substance | | | | |
| OQ-LOD-04 | Switch-off and lid safety | | | | |
| PQ-LOD-01 | Comparison with the oven method | | | | |

**When to repeat.** Once a year; balance and reference check monthly or weekly.

---

## 13. Rotational viscometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#56-rotational-viscometer) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The spring measures the drag. A standard fluid with a certified viscosity shows whether spring, bearing and speed are right.

### VISC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-VISC-01 | **Set-up** | Level the instrument. Check guard leg, spindle set, coupling thread and temperature probe. | Level, no bent spindle |
| IQ-VISC-02 | **Temperature bath** | Check bath, tubing and thermometer. | Steady at 25.0 °C |

### VISC: operation (OQ)

#### OQ-VISC-01: Bearing check (oscillation test)

| | |
|---|---|
| **Why** | A worn needle bearing gives low readings. |
| **You need** | None |
| **Steps** | 1. Switch off the motor.<br>2. Turn the coupling by hand to a reading of a few percent and let it go.<br>3. Watch it swing. |
| **Accept if** | Swings freely and returns to zero [6] |
| **Record** | Observation |

#### OQ-VISC-02: Auto-zero

| | |
|---|---|
| **Why** | The scale must start at zero. |
| **You need** | None |
| **Steps** | 1. Run the zero without spindle. |
| **Accept if** | 0.0 % ± 0.1 % (typical) |
| **Record** | Reading |

#### OQ-VISC-03: Speed

| | |
|---|---|
| **Why** | Viscosity is calculated from the speed. |
| **You need** | Tachometer or stopwatch and mark |
| **Steps** | 1. Measure the time for ten turns at a low and a high speed. |
| **Accept if** | Within 1 % (typical) |
| **Record** | Times |

#### OQ-VISC-04: Accuracy with standard fluid

| | |
|---|---|
| **Why** | The key test. |
| **You need** | Certified oil at 25.0 °C in a 600 mL beaker |
| **Steps** | 1. Bring fluid and spindle to 25.0 ± 0.1 °C.<br>2. Lower the spindle to the mark, no bubbles.<br>3. Choose speeds that give 10 to 100 % torque.<br>4. Wait at least five turns and read. |
| **Accept if** | Error within 1 % of the full scale range plus 1 % of the fluid value [6] |
| **Record** | Reading, torque, limits |

#### OQ-VISC-05: Precision

| | |
|---|---|
| **Why** | Repeat values must agree. |
| **You need** | Same fluid |
| **Steps** | 1. Read five times and start again each time. |
| **Accept if** | RSD 1 to 2 % or less (typical) |
| **Record** | Readings |

#### OQ-VISC-06: Temperature probe

| | |
|---|---|
| **Why** | Viscosity changes strongly with temperature. |
| **You need** | Calibrated thermometer |
| **Steps** | 1. Compare in the bath. |
| **Accept if** | Within 0.5 °C or better (typical) |
| **Record** | Reading |

### VISC: performance (PQ)

#### PQ-VISC-01: Your product

| | |
|---|---|
| **Why** | Creams change when stirred. |
| **You need** | Product batch |
| **Steps** | 1. Two analysts follow the full method: spindle, speed, time, temperature. |
| **Accept if** | Difference 5 to 10 % or less (typical) |
| **Record** | Results |

### VISC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-VISC-01 | Set-up | | | | |
| IQ-VISC-02 | Temperature bath | | | | |
| OQ-VISC-01 | Bearing check (oscillation test) | | | | |
| OQ-VISC-02 | Auto-zero | | | | |
| OQ-VISC-03 | Speed | | | | |
| OQ-VISC-04 | Accuracy with standard fluid | | | | |
| OQ-VISC-05 | Precision | | | | |
| OQ-VISC-06 | Temperature probe | | | | |
| PQ-VISC-01 | Your product | | | | |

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

## Resources

Read on 30 and 31 Dec 2026.

1. **Thermo Fisher, pH measurement and USP <791>** (slope, offset, check buffer and temperature limits). https://documents.thermofisher.com/TFS-Assets/LED/brochures/pH-Measurement-in-Lab-Brochure-USP791-RevB-EN.pdf
2. **AZoM, Karl Fischer titration and Ph. Eur. 2.5.12** (recovery and slope limits). https://www.azom.com/article.aspx?ArticleID=24754
3. **Advanced Instruments, OSMO1 procedure** (teaching copy; 50, 290 and 850 mOsm/kg checks). https://ltac.medtraining.org/ltac/docs/custom/154/92559_Advanced%20Instruments%20OSMO1-Troy.pdf
4. **USP, Balances and weighing on an analytical balance, frequently asked questions** (chapter <41>, chapter <1251>). https://www.usp.org/frequently-asked-questions/balances-and-weighing-analytical-balance
5. **Mettler Toledo, SOP for the periodic SmartCal test** (steps and control limits for moisture analysers). https://www.mt.com/content/dam/non-indexed/po/labtec/05_Moisture_Analyzer/04_SOP/SOP_Periodic_SmartCal_Test_EN.pdf
6. **Brookfield, DV2T/DV2Pro manual** (calibration check, tolerance, oscillation test). https://www.eng.uc.edu/~beaucag/Classes/Characterization/DV2Pro_Manual.pdf
