# Chemistry Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 7 instruments · 93 test scripts · Written 31 Dec 2026*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Every instrument needs the 12 common IQ scripts first, and the 12 common software scripts if it has a computer. They are in the [master guide](00-iq-oq-pq-master-guide.md). This page adds the scripts that are special for each instrument.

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

Flow, injected volume, column temperature, detector wavelength and gradient mixing decide whether a result is right. So each one gets its own OQ test. The last tests check the whole system at once.

### HPLC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-HPLC-01 | **Modules and column path** | Compare pump, degasser, autosampler, column oven, detector and software with the purchase order. Follow every tube from bottle to waste. | All modules present, serial numbers recorded, no leak at the fittings |
| IQ-HPLC-02 | **Solvents and waste** | Check solvent tray above the pump, waste bottle in a tray, air extraction or filter caps. | As in the installation manual |
| IQ-HPLC-03 | **Software link** | Open the chromatography data system and check that each module is seen with the right serial number and firmware. | All modules online, versions recorded |

### HPLC: operation (OQ)

#### OQ-HPLC-01: Flow rate accuracy and precision

| | |
|---|---|
| **Why** | A wrong flow moves every peak and changes the peak area. |
| **You need** | Calibrated flow meter, or a volumetric flask and stopwatch; water |
| **Steps** | 1. Replace the column by a restriction capillary.<br>2. Set 0.5 mL/min. Wait until pressure is steady.<br>3. Read the flow six times.<br>4. Repeat at a high setpoint, for example 5.0 mL/min or the highest flow you use.<br>5. Calculate mean error and RSD. |
| **Accept if** | Mean within 5 % of the setpoint; RSD 0.50 % or less [1]. Many labs set 2 % |
| **Record** | Six readings for each flow, meter ID and calibration date |

#### OQ-HPLC-02: Pressure and leak test

| | |
|---|---|
| **Why** | A small leak lowers the flow and the injected amount. |
| **You need** | Blank nut, water or isopropanol |
| **Steps** | 1. Block the outlet.<br>2. Let the pump build pressure to the test value.<br>3. Stop the pump and follow the pressure for some minutes. |
| **Accept if** | Pressure drop within the maker's limit; no visible drops (typical) |
| **Record** | Pressure curve |

#### OQ-HPLC-03: Gradient composition

| | |
|---|---|
| **Why** | Most methods change the solvent mixture during the run. |
| **You need** | Water in line A; water with 0.5 % acetone (a UV tracer) in line B; detector at 265 nm |
| **Steps** | 1. Run steps of 0, 20, 40, 60, 80 and 100 % B.<br>2. Then run a straight ramp from 0 to 100 % B.<br>3. Compare the height of each step with the 0 and 100 % steps. |
| **Accept if** | Each step within 2 % of the setpoint; ramp r² 0.999 or more [1] |
| **Record** | Step chromatogram and table |

#### OQ-HPLC-04: Column oven temperature

| | |
|---|---|
| **Why** | Temperature moves retention times. |
| **You need** | Calibrated thermometer with a thin probe |
| **Steps** | 1. Fix the probe at the column position.<br>2. Set 40 °C and wait for a steady value.<br>3. Read every minute for ten minutes.<br>4. Repeat at 80 °C or your highest setpoint. |
| **Accept if** | Within 2 °C at 40 °C and 3 °C at 80 °C; stable within 1.0 °C [1] |
| **Record** | Readings, thermometer ID |

#### OQ-HPLC-05: Autosampler temperature

| | |
|---|---|
| **Why** | Some samples break down when warm. |
| **You need** | Calibrated thermometer, vial with water |
| **Steps** | 1. Put the probe in a vial with water in the tray.<br>2. Set 4 °C and wait at least one hour.<br>3. Read the temperature. |
| **Accept if** | From 2 °C to 7 °C at a 4 °C setpoint (−2 / +3 °C) [1] |
| **Record** | Readings |

#### OQ-HPLC-06: Detector wavelength accuracy

| | |
|---|---|
| **Why** | The drug absorbs a different amount at a wrong wavelength. |
| **You need** | Caffeine solution, or the built-in holmium filter |
| **Steps** | 1. Fill the flow cell with caffeine solution.<br>2. Scan around 205, 245 and 273 nm.<br>3. Note the exact position of the two maxima and the minimum. |
| **Accept if** | Each within 2 nm [1] |
| **Record** | Scan with peak positions |

#### OQ-HPLC-07: Detector noise and drift

| | |
|---|---|
| **Why** | Noise hides small impurities. |
| **You need** | Pure solvent, restriction capillary |
| **Steps** | 1. Let lamp and flow run for at least one hour.<br>2. Record the baseline for 20 minutes.<br>3. Let the software calculate noise and drift. |
| **Accept if** | Diode array: noise 0.050 mAU or less, drift 5 mAU per hour or less. Variable wavelength: 0.040 and 0.500 [1] |
| **Record** | Baseline and values |

#### OQ-HPLC-08: Signal to noise

| | |
|---|---|
| **Why** | Shows that small amounts can still be seen. |
| **You need** | Dilute caffeine standard |
| **Steps** | 1. Inject the standard.<br>2. Compare the peak height with the noise of the blank. |
| **Accept if** | 3000 or more in the maker's test [1] |
| **Record** | Chromatogram |

#### OQ-HPLC-09: Injection precision

| | |
|---|---|
| **Why** | Every result depends on the injected volume. |
| **You need** | Caffeine standard, test column |
| **Steps** | 1. Inject the same vial six times.<br>2. Calculate RSD of peak area and height. |
| **Accept if** | Area RSD 1 % or less, height RSD 2 % or less [1] |
| **Record** | Six areas and heights |

#### OQ-HPLC-10: Injection carryover

| | |
|---|---|
| **Why** | The last sample must not appear in the next one. |
| **You need** | Strong caffeine standard, blank |
| **Steps** | 1. Inject the strong standard.<br>2. Inject a blank straight after it.<br>3. Compare the peak in the blank with the standard. |
| **Accept if** | Area 0.20 % or less, height 0.40 % or less (20 µL) [1] |
| **Record** | Both chromatograms |

#### OQ-HPLC-11: Detector linearity

| | |
|---|---|
| **Why** | Area must grow in step with the amount. |
| **You need** | Five caffeine standards over the working range |
| **Steps** | 1. Inject each standard.<br>2. Draw area against concentration. |
| **Accept if** | r² 0.999 or more; response factor RSD 5 % or less [1] |
| **Record** | Graph and table |

### HPLC: performance (PQ)

#### PQ-HPLC-01: System suitability with a real method

| | |
|---|---|
| **Why** | Proves that the complete system can run your own test. |
| **You need** | Your most demanding method, its column, standard and sample |
| **Steps** | 1. Run a blank.<br>2. Inject the standard six times.<br>3. Inject the resolution solution.<br>4. Check tailing, plates, resolution and RSD against the method. |
| **Accept if** | All system suitability limits of the method; area RSD often 2.0 % or less for assay (typical) |
| **Record** | Sequence, chromatograms, results |

#### PQ-HPLC-02: Known sample on two days

| | |
|---|---|
| **Why** | Shows that the system stays good over time. |
| **You need** | A batch with a known result, second analyst if possible |
| **Steps** | 1. Test the batch on day 1.<br>2. Repeat on another day.<br>3. Compare with the known value. |
| **Accept if** | Difference within the limit in the protocol, for example 2.0 % for assay (typical) |
| **Record** | Results of both days |

### HPLC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-HPLC-01 | Modules and column path | | | | |
| IQ-HPLC-02 | Solvents and waste | | | | |
| IQ-HPLC-03 | Software link | | | | |
| OQ-HPLC-01 | Flow rate accuracy and precision | | | | |
| OQ-HPLC-02 | Pressure and leak test | | | | |
| OQ-HPLC-03 | Gradient composition | | | | |
| OQ-HPLC-04 | Column oven temperature | | | | |
| OQ-HPLC-05 | Autosampler temperature | | | | |
| OQ-HPLC-06 | Detector wavelength accuracy | | | | |
| OQ-HPLC-07 | Detector noise and drift | | | | |
| OQ-HPLC-08 | Signal to noise | | | | |
| OQ-HPLC-09 | Injection precision | | | | |
| OQ-HPLC-10 | Injection carryover | | | | |
| OQ-HPLC-11 | Detector linearity | | | | |
| PQ-HPLC-01 | System suitability with a real method | | | | |
| PQ-HPLC-02 | Known sample on two days | | | | |

**When to repeat.** Usually once a year, and after repair of pump, injector or detector (repeat the tests that the repair can affect).

---

## 2. LC-MS (mass spectrometer)

[Picture, video and explanation](../qc-equipment-visual-guide.md#42-lc-ms-mass-spectrometer) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

First qualify the LC part with the HPLC scripts above. The scripts here test the mass spectrometer: does it give the right mass, is it sensitive enough, and does it give the same answer twice?

### LCMS: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-LCMS-01 | **Room and services** | Check nitrogen supply and pressure, collision gas, exhaust line, power line, floor load and room temperature. | As in the site preparation guide |
| IQ-LCMS-02 | **Vacuum system** | Record pump serial numbers, oil level and vent line. Pump down overnight. | Vacuum reaches the maker's value |
| IQ-LCMS-03 | **Software and tune files** | Record versions of the acquisition and evaluation software and save the first tune report. | Versions recorded, tune report filed |

### LCMS: operation (OQ)

#### OQ-LCMS-01: Autotune and mass calibration

| | |
|---|---|
| **Why** | Sets the mass scale and checks the ion optics. |
| **You need** | Maker's tuning mix |
| **Steps** | 1. Spray the tuning mix.<br>2. Run the automatic tune in positive and in negative mode.<br>3. Print the report. |
| **Accept if** | Tune passes; all calibration masses found (typical) |
| **Record** | Tune report |

#### OQ-LCMS-02: Mass accuracy

| | |
|---|---|
| **Why** | The mass is the proof of identity. |
| **You need** | Compound with a known exact mass |
| **Steps** | 1. Measure the compound.<br>2. Compare the measured with the true mass. |
| **Accept if** | Single and triple quadrupole: within 0.2 m/z. TOF: within 3 ppm. Q-TOF: 0.5 m/z for the quadrupole and 3 ppm for the TOF [2] |
| **Record** | Spectrum, calculation |

#### OQ-LCMS-03: Mass resolution

| | |
|---|---|
| **Why** | Two close masses must be seen as two. |
| **You need** | Tuning mix |
| **Steps** | 1. Measure the peak width at half height for a low, middle and high mass. |
| **Accept if** | Within the maker's limit for the model (typical) |
| **Record** | Peak widths |

#### OQ-LCMS-04: Signal to noise

| | |
|---|---|
| **Why** | Shows that traces can be measured. |
| **You need** | Test compound named by the maker, for example reserpine |
| **Steps** | 1. Inject the named amount.<br>2. Calculate signal to noise. |
| **Accept if** | Limit for the model; for example 100 or more for a TOF [2] |
| **Record** | Chromatogram |

#### OQ-LCMS-05: Injection precision

| | |
|---|---|
| **Why** | Checks LC and spray together. |
| **You need** | Test compound |
| **Steps** | 1. Inject six times.<br>2. Calculate RSD of the area. |
| **Accept if** | 10 % or less; Q-TOF 20 % or less [2] |
| **Record** | Six areas |

#### OQ-LCMS-06: Carryover

| | |
|---|---|
| **Why** | Sticky molecules can appear in the next run. |
| **You need** | High standard, blank |
| **Steps** | 1. Inject the high standard, then a blank. |
| **Accept if** | 1.00 % or less [2] |
| **Record** | Both chromatograms |

#### OQ-LCMS-07: Linearity

| | |
|---|---|
| **Why** | Needed when the method measures an amount. |
| **You need** | Standards at several levels |
| **Steps** | 1. Inject each level.<br>2. Draw the line. |
| **Accept if** | r² 0.98 or more [2] |
| **Record** | Graph |

#### OQ-LCMS-08: Vacuum and gas safety interlocks

| | |
|---|---|
| **Why** | Protects people and pumps. |
| **You need** | None |
| **Steps** | 1. Open the source while running.<br>2. Close the gas supply for a short time. |
| **Accept if** | High voltage switches off; alarm appears (typical) |
| **Record** | Observation |

### LCMS: performance (PQ)

#### PQ-LCMS-01: Identity of a known product

| | |
|---|---|
| **Why** | Tests the real use. |
| **You need** | Reference standard of your peptide or antibody |
| **Steps** | 1. Run the standard with your own method.<br>2. Compare the calculated molecular mass with the theoretical one. |
| **Accept if** | Within the limit of the method; correct charge pattern (typical) |
| **Record** | Spectrum and report |

#### PQ-LCMS-02: Sensitivity over a long sequence

| | |
|---|---|
| **Why** | Dirt in the source lowers the signal slowly. |
| **You need** | Control sample, real sample matrix |
| **Steps** | 1. Inject the control at the start, in the middle and at the end of a typical sequence. |
| **Accept if** | Control stays within the method limit, for example 15 % (typical) |
| **Record** | Trend of the control |

### LCMS: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-LCMS-01 | Room and services | | | | |
| IQ-LCMS-02 | Vacuum system | | | | |
| IQ-LCMS-03 | Software and tune files | | | | |
| OQ-LCMS-01 | Autotune and mass calibration | | | | |
| OQ-LCMS-02 | Mass accuracy | | | | |
| OQ-LCMS-03 | Mass resolution | | | | |
| OQ-LCMS-04 | Signal to noise | | | | |
| OQ-LCMS-05 | Injection precision | | | | |
| OQ-LCMS-06 | Carryover | | | | |
| OQ-LCMS-07 | Linearity | | | | |
| OQ-LCMS-08 | Vacuum and gas safety interlocks | | | | |
| PQ-LCMS-01 | Identity of a known product | | | | |
| PQ-LCMS-02 | Sensitivity over a long sequence | | | | |

**When to repeat.** Once a year with the service. Mass calibration follows the maker's interval and is checked before use.

---

## 3. Headspace gas chromatograph (GC-FID)

[Picture, video and explanation](../qc-equipment-visual-guide.md#43-headspace-gas-chromatograph-gc-fid) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperatures and gas flows decide the result. A leak is the most common fault, so the leak test comes first.

### GC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-GC-01 | **Gases** | Check type, purity and pressure of carrier gas, hydrogen and air. Check gas filters and leak-test every connection. | Purity as in the manual; no leak |
| IQ-GC-02 | **Safety** | Check hydrogen sensor or shut-off, exhaust of hot oven air, space behind the oven. | Installed and tested |
| IQ-GC-03 | **Column and liner** | Record type, length, inner diameter and serial number of the test column, and the type of liner and septum. | As in the protocol |

### GC: operation (OQ)

#### OQ-GC-01: Inlet leak test (pressure decay)

| | |
|---|---|
| **Why** | A leak changes retention times and lets air into the column. |
| **You need** | Blank ferrule |
| **Steps** | 1. Close the column outlet and the vents.<br>2. Bring the inlet to the test pressure.<br>3. Close the supply and watch the pressure for five minutes. |
| **Accept if** | Change between −2.0 and +0.5 psi in 5 minutes [3]; European network guide: 15 kPa or less in 5 minutes [4] |
| **Record** | Start and end pressure |

#### OQ-GC-02: Inlet pressure accuracy

| | |
|---|---|
| **Why** | Pressure sets the carrier flow. |
| **You need** | Calibrated pressure meter |
| **Steps** | 1. Set 25 psi.<br>2. Read the meter. |
| **Accept if** | Within 1.2 psi [3] |
| **Record** | Reading, meter ID |

#### OQ-GC-03: Detector gas flows

| | |
|---|---|
| **Why** | The flame needs the right mixture. |
| **You need** | Calibrated gas flow meter |
| **Steps** | 1. Measure hydrogen, air and make-up gas one by one at the detector outlet. |
| **Accept if** | Within 10 % of the setpoint, or 0.5 mL/min, whichever is larger [3] |
| **Record** | Flows |

#### OQ-GC-04: Oven temperature accuracy and stability

| | |
|---|---|
| **Why** | Oven temperature controls when each solvent leaves. |
| **You need** | Calibrated thermometer with a thin probe |
| **Steps** | 1. Fix the probe near the column.<br>2. Set 100 °C, wait, read for ten minutes.<br>3. Repeat at 230 °C. |
| **Accept if** | Within 1.0 % of the setpoint in kelvin; stable within 0.5 °C [3] |
| **Record** | Readings |

#### OQ-GC-05: Oven temperature programme

| | |
|---|---|
| **Why** | Most methods heat in steps. |
| **You need** | Test mix |
| **Steps** | 1. Run the same temperature programme three to six times.<br>2. Compare retention times. |
| **Accept if** | RSD of retention time 1 % or less [3]; 2 % or less [4] |
| **Record** | Retention times |

#### OQ-GC-06: FID noise and drift

| | |
|---|---|
| **Why** | Decides the smallest amount you can see. |
| **You need** | None |
| **Steps** | 1. Heat the detector and light the flame.<br>2. Record the baseline for 20 minutes. |
| **Accept if** | Noise 0.10 pA or less, drift 2.50 pA per hour or less [3] |
| **Record** | Baseline |

#### OQ-GC-07: Injection precision

| | |
|---|---|
| **Why** | Checks injector, column and detector together. |
| **You need** | Test mix of alkanes, or solvent standard |
| **Steps** | 1. Inject six times.<br>2. Calculate RSD of the areas. |
| **Accept if** | Area RSD 3 % or less [3] [4] |
| **Record** | Six areas |

#### OQ-GC-08: Detector linearity

| | |
|---|---|
| **Why** | Area must follow the amount. |
| **You need** | At least five levels |
| **Steps** | 1. Inject each level and draw the line. |
| **Accept if** | r² 0.999 or more [4] |
| **Record** | Graph |

#### OQ-GC-09: Headspace oven, loop and transfer line temperature

| | |
|---|---|
| **Why** | These temperatures decide how much solvent enters the gas. |
| **You need** | Calibrated thermometer for the sampler |
| **Steps** | 1. Measure each heated zone at the setpoint used in your method. |
| **Accept if** | Vial oven, loop and transfer line within 4 °C, vial heater within 2 °C [3]; vial heater within 4 °C [4] |
| **Record** | Readings |

#### OQ-GC-10: Headspace precision

| | |
|---|---|
| **Why** | Every vial must be treated the same way. |
| **You need** | Six vials with 0.5 % ethanol in water |
| **Steps** | 1. Run the six vials.<br>2. Calculate RSD of the area. |
| **Accept if** | 5 % or less [4] |
| **Record** | Six areas |

#### OQ-GC-11: Headspace carryover

| | |
|---|---|
| **Why** | Solvent can stay in the loop or line. |
| **You need** | High standard, empty vial |
| **Steps** | 1. Run the high standard, then a blank vial. |
| **Accept if** | 1 % or less [3]; 0.2 % or less [4] |
| **Record** | Both chromatograms |

### GC: performance (PQ)

#### PQ-GC-01: Residual solvents system suitability

| | |
|---|---|
| **Why** | Proves the real method works. |
| **You need** | Solvent standard at the limit, your method |
| **Steps** | 1. Run blank, standard six times and sensitivity solution.<br>2. Check resolution of the critical pair. |
| **Accept if** | Limits in the method; signal to noise at the limit often 10 or more; RSD often 15 % or less (typical) |
| **Record** | Sequence and results |

#### PQ-GC-02: Spiked sample recovery

| | |
|---|---|
| **Why** | The product itself can hold back solvent. |
| **You need** | Product with a known added amount of solvent |
| **Steps** | 1. Test product with and without added solvent.<br>2. Calculate recovery. |
| **Accept if** | Often 80 to 120 % (typical) |
| **Record** | Calculation |

### GC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-GC-01 | Gases | | | | |
| IQ-GC-02 | Safety | | | | |
| IQ-GC-03 | Column and liner | | | | |
| OQ-GC-01 | Inlet leak test (pressure decay) | | | | |
| OQ-GC-02 | Inlet pressure accuracy | | | | |
| OQ-GC-03 | Detector gas flows | | | | |
| OQ-GC-04 | Oven temperature accuracy and stability | | | | |
| OQ-GC-05 | Oven temperature programme | | | | |
| OQ-GC-06 | FID noise and drift | | | | |
| OQ-GC-07 | Injection precision | | | | |
| OQ-GC-08 | Detector linearity | | | | |
| OQ-GC-09 | Headspace oven, loop and transfer line temperature | | | | |
| OQ-GC-10 | Headspace precision | | | | |
| OQ-GC-11 | Headspace carryover | | | | |
| PQ-GC-01 | Residual solvents system suitability | | | | |
| PQ-GC-02 | Spiked sample recovery | | | | |

**When to repeat.** Usually once a year. After a change of column only system suitability is needed, not a new OQ.

---

## 4. UV-Vis spectrophotometer

[Picture, video and explanation](../qc-equipment-visual-guide.md#44-uv-vis-spectrophotometer) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Two things must be right: the wavelength and the absorbance. All tests use certified reference materials, sealed cells or filters with a certificate.

### UV: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-UV-01 | **Place** | Level bench, no direct sun, no vibration, no draught. | As in the manual |
| IQ-UV-02 | **Cell holder and lamp** | Record lamp type and hours. Check that the cell holder is clean and holds the cell without play. | Recorded, no play |
| IQ-UV-03 | **Reference materials** | Check certificates of the holmium, dichromate and stray light cells. | In date, traceable |

### UV: operation (OQ)

#### OQ-UV-01: Wavelength accuracy and repeatability

| | |
|---|---|
| **Why** | A wrong wavelength gives a wrong absorbance. |
| **You need** | Sealed holmium oxide cell |
| **Steps** | 1. Scan the holmium cell from 240 to 650 nm.<br>2. Note the peaks, for example 241, 287, 361, 451 and 537 nm.<br>3. Repeat six times. |
| **Accept if** | Within 1 to 2 nm depending on range and model; standard deviation 0.5 nm or less [5] |
| **Record** | Peak table and certificate values |

#### OQ-UV-02: Absorbance accuracy

| | |
|---|---|
| **Why** | The absorbance is the result. |
| **You need** | Potassium dichromate cells, or neutral glass filters |
| **Steps** | 1. Zero with the blank cell.<br>2. Measure each cell at 235, 257, 313 and 350 nm.<br>3. Compare with the certificate. |
| **Accept if** | Within 0.010 A or 1.0 %, whichever is larger; glass filters within 0.008 A [5] |
| **Record** | Table |

#### OQ-UV-03: Absorbance precision

| | |
|---|---|
| **Why** | The same sample must give the same value. |
| **You need** | One dichromate cell |
| **Steps** | 1. Measure six times without moving the cell, then six times with taking it out. |
| **Accept if** | Standard deviation 0.005 A or less, or 0.5 % [5] |
| **Record** | Readings |

#### OQ-UV-04: Stray light

| | |
|---|---|
| **Why** | Unwanted light makes strong samples look weak. |
| **You need** | 1.2 % potassium chloride (198 nm), sodium iodide (220 nm), sodium nitrite (340 nm) |
| **Steps** | 1. Measure each solution against its blank at its wavelength. |
| **Accept if** | Classic method: absorbance 2.0 or more (typical). Two-cell ratio method: 0.7 or more, which means stray light of 0.01 or less [5] |
| **Record** | Values |

#### OQ-UV-05: Resolution

| | |
|---|---|
| **Why** | Shows that close peaks are separated. |
| **You need** | 0.02 % toluene in hexane |
| **Steps** | 1. Scan from 260 to 280 nm.<br>2. Divide the maximum near 269 nm by the minimum near 266 nm. |
| **Accept if** | Ratio 1.6 or more, or as the method requires [5] |
| **Record** | Scan and ratio |

#### OQ-UV-06: Baseline flatness, noise and drift

| | |
|---|---|
| **Why** | The zero line must be flat. |
| **You need** | Empty cell compartment |
| **Steps** | 1. Record a baseline over the full range.<br>2. Follow the absorbance at one wavelength for one hour. |
| **Accept if** | Flatness about ±0.001 A; noise and drift within the maker's limit [5] |
| **Record** | Baseline |

#### OQ-UV-07: Linearity

| | |
|---|---|
| **Why** | Absorbance must follow the concentration. |
| **You need** | Set of dichromate cells with rising strength |
| **Steps** | 1. Measure each cell and draw the line. |
| **Accept if** | r² 0.999 or more [5] |
| **Record** | Graph |

### UV: performance (PQ)

#### PQ-UV-01: Assay of a known solution

| | |
|---|---|
| **Why** | Tests the instrument, the cuvettes and the analyst. |
| **You need** | Reference standard with your method |
| **Steps** | 1. Prepare the standard twice, independently.<br>2. Measure both and compare the response factors. |
| **Accept if** | Agreement within 2.0 % (typical) |
| **Record** | Results |

#### PQ-UV-02: Daily or weekly quick check

| | |
|---|---|
| **Why** | Shows that nothing has changed. |
| **You need** | One holmium and one absorbance filter |
| **Steps** | 1. Measure before use.<br>2. Plot the values on a control chart. |
| **Accept if** | Same limits as OQ |
| **Record** | Control chart |

### UV: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-UV-01 | Place | | | | |
| IQ-UV-02 | Cell holder and lamp | | | | |
| IQ-UV-03 | Reference materials | | | | |
| OQ-UV-01 | Wavelength accuracy and repeatability | | | | |
| OQ-UV-02 | Absorbance accuracy | | | | |
| OQ-UV-03 | Absorbance precision | | | | |
| OQ-UV-04 | Stray light | | | | |
| OQ-UV-05 | Resolution | | | | |
| OQ-UV-06 | Baseline flatness, noise and drift | | | | |
| OQ-UV-07 | Linearity | | | | |
| PQ-UV-01 | Assay of a known solution | | | | |
| PQ-UV-02 | Daily or weekly quick check | | | | |

**When to repeat.** Once or twice a year, and after a lamp change (wavelength and noise only).

---

## 5. FT-IR spectrometer with ATR

[Picture, video and explanation](../qc-equipment-visual-guide.md#45-ft-ir-spectrometer-with-atr) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The instrument compares band positions with a reference spectrum. So wave number accuracy matters most. A polystyrene film is the standard for almost every test.

### FTIR: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-FTIR-01 | **Dry air** | Check desiccant colour, purge gas or humidity indicator. | Dry |
| IQ-FTIR-02 | **ATR accessory** | Record crystal type (diamond, zinc selenide, germanium). Look at the crystal with a magnifier. | No scratch, clamp moves freely |
| IQ-FTIR-03 | **Spectral library** | Record name and version of the library and who may change it. | Locked for analysts |

### FTIR: operation (OQ)

#### OQ-FTIR-01: Wave number accuracy

| | |
|---|---|
| **Why** | A shifted scale can cause a false match or mismatch. |
| **You need** | Polystyrene film with certificate |
| **Steps** | 1. Take a background.<br>2. Scan the film.<br>3. Read the bands at 906.6, 1028.3, 1154.5, 1583.0, 1601.2, 2849.5 and 3060.0 cm⁻¹. |
| **Accept if** | Each within 1.0 cm⁻¹ [6]. Check the wider limits of your pharmacopoeia for ATR |
| **Record** | Spectrum and table |

#### OQ-FTIR-02: Wave number repeatability

| | |
|---|---|
| **Why** | Same sample, same place. |
| **You need** | Polystyrene film |
| **Steps** | 1. Scan three to six times.<br>2. Compare band positions. |
| **Accept if** | Within the limit in the protocol, often 1 cm⁻¹ (typical) |
| **Record** | Table |

#### OQ-FTIR-03: Resolution

| | |
|---|---|
| **Why** | Close bands must stay separate. |
| **You need** | Polystyrene film |
| **Steps** | 1. Measure the difference in absorbance between 2870 and 2849.5 cm⁻¹, and between 1589 and 1583 cm⁻¹. |
| **Accept if** | More than 0.33 and more than 0.08 [6] |
| **Record** | Calculation |

#### OQ-FTIR-04: Signal to noise

| | |
|---|---|
| **Why** | Shows energy and clean optics. |
| **You need** | Clean, empty accessory |
| **Steps** | 1. Take two backgrounds one after the other.<br>2. Divide them (100 % line).<br>3. Calculate noise in the range named by the maker. |
| **Accept if** | Limit for the accessory, for example more than 8,500 to 1 for a diamond ATR [6] |
| **Record** | 100 % line |

#### OQ-FTIR-05: Stability

| | |
|---|---|
| **Why** | Warm-up and room changes move the baseline. |
| **You need** | Empty accessory |
| **Steps** | 1. Record 100 % lines over the time named in the protocol. |
| **Accept if** | Change of less than 1 % [6] |
| **Record** | Lines |

#### OQ-FTIR-06: ATR contact force

| | |
|---|---|
| **Why** | Too little force gives weak bands. |
| **You need** | Powder standard |
| **Steps** | 1. Press the powder with the normal knob setting and scan.<br>2. Clean and repeat three times. |
| **Accept if** | Band height similar each time, for example within 10 % (typical) |
| **Record** | Three spectra |

### FTIR: performance (PQ)

#### PQ-FTIR-01: Correct match

| | |
|---|---|
| **Why** | The real use: identify a raw material. |
| **You need** | Reference standards of three to five materials you use |
| **Steps** | 1. Scan each material with the normal method.<br>2. Let the software search the library. |
| **Accept if** | Correct name first in the list; match value above your limit, often 0.95 (typical) |
| **Record** | Match reports |

#### PQ-FTIR-02: Correct rejection

| | |
|---|---|
| **Why** | A test that never says no is not a test. |
| **You need** | A similar but wrong material, for example another sugar |
| **Steps** | 1. Scan the wrong material against the right reference. |
| **Accept if** | Software and analyst reject it |
| **Record** | Report |

### FTIR: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-FTIR-01 | Dry air | | | | |
| IQ-FTIR-02 | ATR accessory | | | | |
| IQ-FTIR-03 | Spectral library | | | | |
| OQ-FTIR-01 | Wave number accuracy | | | | |
| OQ-FTIR-02 | Wave number repeatability | | | | |
| OQ-FTIR-03 | Resolution | | | | |
| OQ-FTIR-04 | Signal to noise | | | | |
| OQ-FTIR-05 | Stability | | | | |
| OQ-FTIR-06 | ATR contact force | | | | |
| PQ-FTIR-01 | Correct match | | | | |
| PQ-FTIR-02 | Correct rejection | | | | |

**When to repeat.** Once a year. A polystyrene check is often done daily or weekly.

---

## 6. ICP-MS

[Picture, video and explanation](../qc-equipment-visual-guide.md#46-icp-ms) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

It measures parts per billion, so the room, the acid and the tubes must be as clean as the instrument.

### ICPMS: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-ICPMS-01 | **Argon and exhaust** | Check argon purity and pressure, helium for the cell, exhaust flow above the torch. | As in the site guide |
| IQ-ICPMS-02 | **Cooling water** | Check chiller temperature, flow and pressure. | Within the maker's limits |
| IQ-ICPMS-03 | **Clean area** | Check air quality, acid grade and plastic ware. No glass for low levels. | As in the protocol |

### ICPMS: operation (OQ)

#### OQ-ICPMS-01: Safety interlocks

| | |
|---|---|
| **Why** | The plasma is extremely hot and uses radio frequency. |
| **You need** | None |
| **Steps** | 1. Open the torch cover, stop the water or lower the argon, one at a time, as the manual allows. |
| **Accept if** | Plasma does not start or goes off (typical) |
| **Record** | Observation |

#### OQ-ICPMS-02: Autosampler position

| | |
|---|---|
| **Why** | A bent needle misses the vial. |
| **You need** | Empty rack, water vials |
| **Steps** | 1. Move the needle to the corner positions and the rinse station. |
| **Accept if** | Needle enters the centre of each position [7] |
| **Record** | Check list |

#### OQ-ICPMS-03: Autotune: peak width and mass axis

| | |
|---|---|
| **Why** | Each metal must be read at its own mass. |
| **You need** | Tuning solution with lithium, yttrium, cerium and thallium |
| **Steps** | 1. Light the plasma and warm up for 30 minutes.<br>2. Run autotune.<br>3. Read peak width and mass position. |
| **Accept if** | Peak width 0.65 to 0.80 amu; mass axis within 0.1 amu [7] |
| **Record** | Tune report |

#### OQ-ICPMS-04: Oxides and doubly charged ions

| | |
|---|---|
| **Why** | They pretend to be other metals. |
| **You need** | Same tuning solution |
| **Steps** | 1. Read the CeO/Ce ratio and the Ce²⁺/Ce ratio. |
| **Accept if** | Within the maker's limits, often below 2 % and 3 % (typical) |
| **Record** | Ratios |

#### OQ-ICPMS-05: Sensitivity

| | |
|---|---|
| **Why** | Shows that low levels can be measured. |
| **You need** | Tuning solution, for example 1 µg/L |
| **Steps** | 1. Count lithium, yttrium and thallium. |
| **Accept if** | Above the maker's limit for the model [7] |
| **Record** | Counts |

#### OQ-ICPMS-06: Background

| | |
|---|---|
| **Why** | The empty signal must be low. |
| **You need** | Clean dilute nitric acid |
| **Steps** | 1. Count at the same masses in the blank. |
| **Accept if** | For example 10 counts per second or less for lithium and yttrium, 30 or less for thallium [7] |
| **Record** | Counts |

#### OQ-ICPMS-07: Short-term stability

| | |
|---|---|
| **Why** | Signal must not wander. |
| **You need** | Tuning solution |
| **Steps** | 1. Measure for 20 minutes.<br>2. Calculate RSD. |
| **Accept if** | 2.3 % or less, or 3.45 % or less, depending on the model [7] |
| **Record** | Trend |

#### OQ-ICPMS-08: Injection precision

| | |
|---|---|
| **Why** | Repeat samples must agree. |
| **You need** | Standard solution |
| **Steps** | 1. Measure repeatedly from the autosampler. |
| **Accept if** | RSD 10 % or less [7] |
| **Record** | Readings |

### ICPMS: performance (PQ)

#### PQ-ICPMS-01: Calibration and check standard

| | |
|---|---|
| **Why** | Tests the method for your metals. |
| **You need** | Mixed standard at 0.5 and 1.5 times the limit, second-source standard |
| **Steps** | 1. Calibrate with blank and standards.<br>2. Measure the second-source standard. |
| **Accept if** | Within 20 % of the true value (typical) |
| **Record** | Results |

#### PQ-ICPMS-02: Spiked product

| | |
|---|---|
| **Why** | The product itself can lower the signal. |
| **You need** | Product with known added metals at the limit |
| **Steps** | 1. Prepare three spiked samples.<br>2. Calculate recovery. |
| **Accept if** | 70 to 150 %, the range used in USP <233> (typical) |
| **Record** | Calculation |

#### PQ-ICPMS-03: Drift over a sequence

| | |
|---|---|
| **Why** | Cones get dirty during a run. |
| **You need** | Standard at 1.5 times the limit |
| **Steps** | 1. Measure the standard at the start and end. |
| **Accept if** | Difference 20 % or less (typical) |
| **Record** | Trend |

### ICPMS: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-ICPMS-01 | Argon and exhaust | | | | |
| IQ-ICPMS-02 | Cooling water | | | | |
| IQ-ICPMS-03 | Clean area | | | | |
| OQ-ICPMS-01 | Safety interlocks | | | | |
| OQ-ICPMS-02 | Autosampler position | | | | |
| OQ-ICPMS-03 | Autotune: peak width and mass axis | | | | |
| OQ-ICPMS-04 | Oxides and doubly charged ions | | | | |
| OQ-ICPMS-05 | Sensitivity | | | | |
| OQ-ICPMS-06 | Background | | | | |
| OQ-ICPMS-07 | Short-term stability | | | | |
| OQ-ICPMS-08 | Injection precision | | | | |
| PQ-ICPMS-01 | Calibration and check standard | | | | |
| PQ-ICPMS-02 | Spiked product | | | | |
| PQ-ICPMS-03 | Drift over a sequence | | | | |

**When to repeat.** Once a year with the service. Tuning is checked every day of use.

---

## 7. TOC analyser

[Picture, video and explanation](../qc-equipment-visual-guide.md#47-toc-analyser) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The analyser must find every kind of organic carbon. So it is tested with one compound that is easy and one that is hard to oxidise.

### TOC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-TOC-01 | **Water and waste lines** | Check sample line material, waste line, and vial or online connection. | As in the manual |
| IQ-TOC-02 | **Reagents** | Check acid and oxidiser cartridges, lamp hours and membrane or resin. | In date, recorded |
| IQ-TOC-03 | **Data output** | Check date, time, units (ppb or mg/L) and printer or network link. | Correct |

### TOC: operation (OQ)

#### OQ-TOC-01: Zero and blank

| | |
|---|---|
| **Why** | Carbon in the water or vial adds to every result. |
| **You need** | Low-carbon reagent water, 0.10 mg/L or less |
| **Steps** | 1. Measure the reagent water several times until values are steady. |
| **Accept if** | Steady and low, within the limit in the protocol (typical) |
| **Record** | Readings |

#### OQ-TOC-02: Accuracy

| | |
|---|---|
| **Why** | Shows that a known amount is found. |
| **You need** | Certified standard, for example potassium hydrogen phthalate or sucrose at 500 ppb |
| **Steps** | 1. Measure in at least three replicates.<br>2. Subtract the blank. |
| **Accept if** | Within the maker's limit, often 5 to 10 % (typical) |
| **Record** | Readings, certificate |

#### OQ-TOC-03: Precision

| | |
|---|---|
| **Why** | Repeat values must agree. |
| **You need** | Same standard |
| **Steps** | 1. Calculate RSD of the replicates. |
| **Accept if** | 3 % or less [8] |
| **Record** | RSD |

#### OQ-TOC-04: Linearity

| | |
|---|---|
| **Why** | The result must be right at low and high values. |
| **You need** | Standards, for example 250, 500, 750 and 1000 ppb |
| **Steps** | 1. Measure each one and draw the line. |
| **Accept if** | r² 0.99 or more (typical) |
| **Record** | Graph |

#### OQ-TOC-05: Inorganic carbon removal

| | |
|---|---|
| **Why** | Carbonate must not be counted as organic. |
| **You need** | Sodium bicarbonate solution with a known amount |
| **Steps** | 1. Measure the solution. |
| **Accept if** | Organic carbon result stays close to the blank (typical) |
| **Record** | Reading |

#### OQ-TOC-06: Conductivity and temperature sensors

| | |
|---|---|
| **Why** | Some models also release water by conductivity. |
| **You need** | Certified conductivity standard |
| **Steps** | 1. Measure the standard at 25 °C. |
| **Accept if** | Within the maker's limit; water chapters often use 2 % (typical) |
| **Record** | Reading |

### TOC: performance (PQ)

#### PQ-TOC-01: System suitability

| | |
|---|---|
| **Why** | The official test of the pharmacopoeia. |
| **You need** | Reagent water, sucrose and 1,4-benzoquinone, both at 0.50 mg/L carbon [9] |
| **Steps** | 1. Measure water (rw), sucrose (rs) and benzoquinone (rss).<br>2. Calculate response efficiency = 100 × (rss − rw) / (rs − rw). |
| **Accept if** | 85 to 115 % [10] |
| **Record** | Calculation |

#### PQ-TOC-02: Real water points

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Samples from the water loop on several days |
| **Steps** | 1. Collect with the normal procedure.<br>2. Measure and compare with the old analyser or an outside lab. |
| **Accept if** | Below 0.50 mg/L [9]; both methods agree within the protocol limit |
| **Record** | Table |

### TOC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-TOC-01 | Water and waste lines | | | | |
| IQ-TOC-02 | Reagents | | | | |
| IQ-TOC-03 | Data output | | | | |
| OQ-TOC-01 | Zero and blank | | | | |
| OQ-TOC-02 | Accuracy | | | | |
| OQ-TOC-03 | Precision | | | | |
| OQ-TOC-04 | Linearity | | | | |
| OQ-TOC-05 | Inorganic carbon removal | | | | |
| OQ-TOC-06 | Conductivity and temperature sensors | | | | |
| PQ-TOC-01 | System suitability | | | | |
| PQ-TOC-02 | Real water points | | | | |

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
