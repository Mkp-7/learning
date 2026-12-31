# Microbiology and Particle Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 8 instruments · 83 test scripts · Written 31 Dec 2026*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Every instrument needs the 12 common IQ scripts first, and the 12 common software scripts if it has a computer. They are in the [master guide](00-iq-oq-pq-master-guide.md). This page adds the scripts that are special for each instrument.

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

**On this page**

- [Liquid particle counter (light obscuration)](#18-liquid-particle-counter-light-obscuration)
- [Endotoxin reader (LAL test)](#19-endotoxin-reader-lal-test)
- [Sterility test pump and canisters](#20-sterility-test-pump-and-canisters)
- [Microbial air sampler and plates](#21-microbial-air-sampler-and-plates)
- [Airborne particle counter](#22-airborne-particle-counter)
- [Microbiological incubator](#23-microbiological-incubator)
- [Biosafety cabinet (Class II)](#24-biosafety-cabinet-class-ii)
- [Light microscope](#25-light-microscope)

---

## 18. Liquid particle counter (light obscuration)

[Picture, video and explanation](../qc-equipment-visual-guide.md#71-liquid-particle-counter-light-obscuration) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Three things must be right: the volume that is drawn, the size that is reported and the number that is counted. Standards are tiny plastic beads of known size and number.

### LPC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-LPC-01 | **Clean place** | Set up in filtered air, away from printers and paper. | Low dust |
| IQ-LPC-02 | **Sensor and syringe** | Record sensor range, serial number, syringe size and probe length. | Sensor covers 10 µm and 25 µm |
| IQ-LPC-03 | **Glassware** | Rinse with filtered water and test the blank. | Blank meets the limit in the method |

### LPC: operation (OQ)

#### OQ-LPC-01: Sample volume accuracy

| | |
|---|---|
| **Why** | Counts are given for a volume. |
| **You need** | Balance, water |
| **Steps** | 1. Weigh a beaker with water.<br>2. Draw the set volume, for example 5 mL.<br>3. Weigh again.<br>4. Repeat. |
| **Accept if** | Within 5 % [1] |
| **Record** | Weights |

#### OQ-LPC-02: Sample flow rate

| | |
|---|---|
| **Why** | The sensor is calibrated for one flow. |
| **You need** | Stopwatch, balance |
| **Steps** | 1. Time the draw of the set volume. |
| **Accept if** | Within the range given for the sensor [1] |
| **Record** | Time, volume |

#### OQ-LPC-03: Size calibration

| | |
|---|---|
| **Why** | Turns a dip in light into micrometres. |
| **You need** | Certified beads, at least 10, 15 and 25 µm |
| **Steps** | 1. Measure each bead size.<br>2. Let the software build the calibration curve. |
| **Accept if** | Curve accepted by the software; repeated at least every six months [1] |
| **Record** | Curve |

#### OQ-LPC-04: Sensor resolution

| | |
|---|---|
| **Why** | Beads of one size must not look like many sizes. |
| **You need** | 10 µm beads |
| **Steps** | 1. Measure the spread of the signal around the 10 µm peak. |
| **Accept if** | 10 % or less [1] |
| **Record** | Calculation |

#### OQ-LPC-05: Counting accuracy

| | |
|---|---|
| **Why** | The number is the result. |
| **You need** | USP Particle Count reference standard: blank and suspension |
| **Steps** | 1. Degas and swirl gently.<br>2. Measure blank and suspension as described in the certificate.<br>3. Calculate the count per mL and the ratio of 10 µm to 15 µm. |
| **Accept if** | Within the limits on the certificate [1] |
| **Record** | Counts |

#### OQ-LPC-06: Threshold setting check

| | |
|---|---|
| **Why** | The size borders must sit at the right place. |
| **You need** | 15 µm or 25 µm beads |
| **Steps** | 1. Count above and below the bead size. |
| **Accept if** | Close to half on each side, as in the maker's limit (typical) |
| **Record** | Counts |

### LPC: performance (PQ)

#### PQ-LPC-01: Water blank and your product

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Filtered water, product batch |
| **Steps** | 1. Run a blank.<br>2. Test the product by the full method: four portions of 5 mL or more, first one thrown away [2].<br>3. Second analyst repeats. |
| **Accept if** | Blank within the limit; both analysts agree within the protocol limit |
| **Record** | Counts |

### LPC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-LPC-01 | Clean place | | | | |
| IQ-LPC-02 | Sensor and syringe | | | | |
| IQ-LPC-03 | Glassware | | | | |
| OQ-LPC-01 | Sample volume accuracy | | | | |
| OQ-LPC-02 | Sample flow rate | | | | |
| OQ-LPC-03 | Size calibration | | | | |
| OQ-LPC-04 | Sensor resolution | | | | |
| OQ-LPC-05 | Counting accuracy | | | | |
| OQ-LPC-06 | Threshold setting check | | | | |
| PQ-LPC-01 | Water blank and your product | | | | |

**When to repeat.** Calibration at least every six months [1]; count standard at the same time.

---

## 19. Endotoxin reader (LAL test)

[Picture, video and explanation](../qc-equipment-visual-guide.md#72-endotoxin-reader-lal-test) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Reader, incubator and software are one system. The maker sells a test plate with certified filters for the OQ.

### LAL: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-LAL-01 | **Reader and computer** | Record serial numbers, software version and filter wavelengths (405 nm). | As ordered [3] |
| IQ-LAL-02 | **Test plate** | Check the certificate of the absorbance test plate. | In date |
| IQ-LAL-03 | **Method files** | Check template, onset colour value, reading interval and who may change them. | Locked for analysts |

### LAL: operation (OQ)

#### OQ-LAL-01: System self test

| | |
|---|---|
| **Why** | Checks lamp, filters and electronics. |
| **You need** | None |
| **Steps** | 1. Start the built-in test and print the report. |
| **Accept if** | Pass [4] |
| **Record** | Report |

#### OQ-LAL-02: Absorbance accuracy and repeatability

| | |
|---|---|
| **Why** | The colour is the signal. |
| **You need** | Certified test plate |
| **Steps** | 1. Measure the plate as described.<br>2. Compare with the certificate.<br>3. Repeat, also with the plate turned if the maker says so. |
| **Accept if** | Within the plate certificate and the maker's limits [4], often 0.010 A plus 1 % (typical) |
| **Record** | Report |

#### OQ-LAL-03: Plate position (alignment)

| | |
|---|---|
| **Why** | The beam must pass the centre of each well. |
| **You need** | Test plate with holes |
| **Steps** | 1. Run the alignment test. |
| **Accept if** | Pass [4] |
| **Record** | Report |

#### OQ-LAL-04: Liquid test: linearity and repeatability

| | |
|---|---|
| **Why** | Wells with liquid behave differently from glass. |
| **You need** | Yellow or blue dye in rising strength |
| **Steps** | 1. Fill the plate as in the manual.<br>2. Read it.<br>3. Let the software calculate. |
| **Accept if** | Within the maker's limits [4] |
| **Record** | Report |

#### OQ-LAL-05: Chamber temperature

| | |
|---|---|
| **Why** | The enzyme reaction depends on it. |
| **You need** | Calibrated thin probes or a sensor plate |
| **Steps** | 1. Fill wells with water.<br>2. Measure centre and corners for 60 minutes at 37 °C. |
| **Accept if** | 37 ± 1 °C in all wells [5] |
| **Record** | Table |

#### OQ-LAL-06: Timer

| | |
|---|---|
| **Why** | Onset time is the result. |
| **You need** | Stopwatch |
| **Steps** | 1. Compare over 30 minutes. |
| **Accept if** | Within 1 % (typical) |
| **Record** | Times |

### LAL: performance (PQ)

#### PQ-LAL-01: Standard curve

| | |
|---|---|
| **Why** | Tests reader, reagent and analyst. |
| **You need** | LAL reagent, endotoxin standard, endotoxin-free water |
| **Steps** | 1. Prepare at least three levels, three wells each.<br>2. Run the test and draw the line. |
| **Accept if** | Correlation |r| 0.980 or more; blank below the lowest standard [5] |
| **Record** | Curve |

#### PQ-LAL-02: Your product with added endotoxin

| | |
|---|---|
| **Why** | The product may block or increase the reaction. |
| **You need** | Three product batches, dilutions, standard |
| **Steps** | 1. Test the diluted product with and without added endotoxin.<br>2. Calculate recovery. |
| **Accept if** | 50 to 200 % [5] |
| **Record** | Recovery |

#### PQ-LAL-03: Analyst qualification

| | |
|---|---|
| **Why** | Pipetting is the main source of error. |
| **You need** | Same as above |
| **Steps** | 1. Each analyst prepares a full curve alone, without help. |
| **Accept if** | Same limits |
| **Record** | Curves |

### LAL: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-LAL-01 | Reader and computer | | | | |
| IQ-LAL-02 | Test plate | | | | |
| IQ-LAL-03 | Method files | | | | |
| OQ-LAL-01 | System self test | | | | |
| OQ-LAL-02 | Absorbance accuracy and repeatability | | | | |
| OQ-LAL-03 | Plate position (alignment) | | | | |
| OQ-LAL-04 | Liquid test: linearity and repeatability | | | | |
| OQ-LAL-05 | Chamber temperature | | | | |
| OQ-LAL-06 | Timer | | | | |
| PQ-LAL-01 | Standard curve | | | | |
| PQ-LAL-02 | Your product with added endotoxin | | | | |
| PQ-LAL-03 | Analyst qualification | | | | |

**When to repeat.** Service and OQ at least once a year [6]. A standard curve is run with every test or as your procedure allows.

---

## 20. Sterility test pump and canisters

[Picture, video and explanation](../qc-equipment-visual-guide.md#73-sterility-test-pump-and-canisters) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pump itself is simple. The large part of the work is PQ: proof that the method finds microbes and that it does not add any.

### STER: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-STER-01 | **Pump and place** | Check pump, bottle holder, foot switch and drain. Check that it fits in the isolator or clean bench. | Complete, surfaces can be disinfected |
| IQ-STER-02 | **Canister sets** | Record type, 0.45 µm membrane, sterility certificate and expiry date. | As in the method |

### STER: operation (OQ)

#### OQ-STER-01: Pump speed and flow

| | |
|---|---|
| **Why** | Too much speed can damage the membrane. |
| **You need** | Stopwatch, measuring cylinder, water |
| **Steps** | 1. Set a low, middle and high speed (maximum for one model is 240 rpm [7]).<br>2. Collect water for one minute. |
| **Accept if** | Within the maker's limit, often 10 % (typical) |
| **Record** | Volumes |

#### OQ-STER-02: Equal split between canisters

| | |
|---|---|
| **Why** | Both media must get the same amount of product. |
| **You need** | Two measuring cylinders |
| **Steps** | 1. Pump 200 mL through a set and collect each side. |
| **Accept if** | Difference 10 % or less (typical) |
| **Record** | Volumes |

#### OQ-STER-03: Pressure sensor and stop

| | |
|---|---|
| **Why** | Protects the membrane and the tubes. |
| **You need** | Pressure tool of the maker |
| **Steps** | 1. Run the pressure sensor test in the menu.<br>2. Repeat every six months. |
| **Accept if** | 37 to 53 psi (2.5 to 3.6 bar) [7] |
| **Record** | Print |

#### OQ-STER-04: Controls and safety

| | |
|---|---|
| **Why** | The operator wears thick gloves. |
| **You need** | None |
| **Steps** | 1. Test start, stop, foot switch, open pump head and alarms. |
| **Accept if** | Each works; pump stops when the head is open (typical) |
| **Record** | Check list |

#### OQ-STER-05: Membrane integrity after filtration

| | |
|---|---|
| **Why** | A broken membrane loses microbes. |
| **You need** | Used canisters, bubble point or dye test by the maker |
| **Steps** | 1. Test sets after the highest used volume and speed. |
| **Accept if** | No defect (typical) |
| **Record** | Result |

### STER: performance (PQ)

#### PQ-STER-01: Growth promotion of the media

| | |
|---|---|
| **Why** | Dead media would always give a pass. |
| **You need** | FTM and SCDM; six named test organisms, 100 CFU or less each |
| **Steps** | 1. Add each organism to a fresh bottle.<br>2. Incubate up to 3 days for bacteria and 5 days for fungi. |
| **Accept if** | Clear growth in every bottle (typical) |
| **Record** | Reading |

#### PQ-STER-02: Method suitability with your product

| | |
|---|---|
| **Why** | Antibiotic or preservative can hide growth. |
| **You need** | Product, rinse fluid, same organisms, 100 CFU or less |
| **Steps** | 1. Filter the product and rinse.<br>2. Add the organism to the last rinse.<br>3. Add media and incubate up to 5 days.<br>4. Compare with a control without product. |
| **Accept if** | Growth like the control for all organisms (typical) |
| **Record** | Reading |

#### PQ-STER-03: Negative controls

| | |
|---|---|
| **Why** | Shows that the analyst adds nothing. |
| **You need** | Sterile rinse fluid |
| **Steps** | 1. Run at least three full tests with sterile fluid.<br>2. Incubate 14 days [8]. |
| **Accept if** | No growth in any canister |
| **Record** | Reading |

#### PQ-STER-04: Isolator decontamination (if used)

| | |
|---|---|
| **Why** | The outside of the bottles must be free of germs. |
| **You need** | Biological indicators, 10⁶ spores |
| **Steps** | 1. Put indicators at the worst places in the full load.<br>2. Run the hydrogen peroxide cycle three times. |
| **Accept if** | No indicator grows (typical) |
| **Record** | Map and readings |

### STER: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-STER-01 | Pump and place | | | | |
| IQ-STER-02 | Canister sets | | | | |
| OQ-STER-01 | Pump speed and flow | | | | |
| OQ-STER-02 | Equal split between canisters | | | | |
| OQ-STER-03 | Pressure sensor and stop | | | | |
| OQ-STER-04 | Controls and safety | | | | |
| OQ-STER-05 | Membrane integrity after filtration | | | | |
| PQ-STER-01 | Growth promotion of the media | | | | |
| PQ-STER-02 | Method suitability with your product | | | | |
| PQ-STER-03 | Negative controls | | | | |
| PQ-STER-04 | Isolator decontamination (if used) | | | | |

**When to repeat.** Pump service once a year [7]. Method suitability again when product, volume or media change.

---

## 21. Microbial air sampler and plates

[Picture, video and explanation](../qc-equipment-visual-guide.md#74-microbial-air-sampler-and-plates) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The two questions are: is the air volume right, and does the sampler catch living microbes? The user tests the first. The maker proves the second.

### MAS: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-MAS-01 | **Set** | Record sampler, head, battery and charger. Check that your plate size fits the head. | Correct distance between plate and lid |
| IQ-MAS-02 | **Head** | Check that all holes are open and that the head can be sterilised. | No blocked hole |
| IQ-MAS-03 | **Maker's efficiency report** | File the reports on physical efficiency (d50) and biological efficiency. | Report according to EN 17141 or ISO 14698 [9] |

### MAS: operation (OQ)

#### OQ-MAS-01: Air flow

| | |
|---|---|
| **Why** | The volume is part of the result. |
| **You need** | Calibrated anemometer or flow adapter |
| **Steps** | 1. Fit the adapter with an agar plate in place.<br>2. Start and read the flow.<br>3. Repeat three times. |
| **Accept if** | Within 5 % of 100 L/min, or the maker's limit [9] (typical) |
| **Record** | Readings |

#### OQ-MAS-02: Time and total volume

| | |
|---|---|
| **Why** | 1,000 L takes 10 minutes at 100 L/min. |
| **You need** | Stopwatch |
| **Steps** | 1. Run 100, 500 and 1,000 L. |
| **Accept if** | Time within 2 % (typical) |
| **Record** | Times |

#### OQ-MAS-03: Battery and low-battery alarm

| | |
|---|---|
| **Why** | A weak battery lowers the flow. |
| **You need** | None |
| **Steps** | 1. Run full cycles until the alarm.<br>2. Measure the flow at the end. |
| **Accept if** | Flow still in the limit at the alarm (typical) |
| **Record** | Values |

#### OQ-MAS-04: Smoke picture

| | |
|---|---|
| **Why** | The sampler must not disturb the clean air flow. |
| **You need** | Smoke generator, camera |
| **Steps** | 1. Film the air around the sampler at its place in the room. |
| **Accept if** | No backflow over the product (typical) |
| **Record** | Video |

### MAS: performance (PQ)

#### PQ-MAS-01: Plate quality

| | |
|---|---|
| **Why** | The agar must feed the microbes, also after 4 hours in moving air. |
| **You need** | Agar plates, test organisms |
| **Steps** | 1. Expose empty plates for the longest time used.<br>2. Add 100 CFU or less and incubate. |
| **Accept if** | 50 % or more, often 70 % or more, of the control plate (typical) |
| **Record** | Counts |

#### PQ-MAS-02: Head cleaning

| | |
|---|---|
| **Why** | Old germs must not count twice. |
| **You need** | Sterile head, plates |
| **Steps** | 1. Load and unload a plate without sampling, ten times. |
| **Accept if** | No growth (typical) |
| **Record** | Counts |

#### PQ-MAS-03: Comparison in a real room

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Second qualified sampler |
| **Steps** | 1. Sample side by side at least ten times in a room with some microbes. |
| **Accept if** | No large difference by the test in the protocol (typical) |
| **Record** | Counts |

### MAS: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-MAS-01 | Set | | | | |
| IQ-MAS-02 | Head | | | | |
| IQ-MAS-03 | Maker's efficiency report | | | | |
| OQ-MAS-01 | Air flow | | | | |
| OQ-MAS-02 | Time and total volume | | | | |
| OQ-MAS-03 | Battery and low-battery alarm | | | | |
| OQ-MAS-04 | Smoke picture | | | | |
| PQ-MAS-01 | Plate quality | | | | |
| PQ-MAS-02 | Head cleaning | | | | |
| PQ-MAS-03 | Comparison in a real room | | | | |

**When to repeat.** Calibration once a year by an ISO 17025 laboratory [9].

---

## 22. Airborne particle counter

[Picture, video and explanation](../qc-equipment-visual-guide.md#75-airborne-particle-counter) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The full calibration needs a laboratory with known particles, so it goes to a service. The user checks flow, zero count and use in the room.

### APC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-APC-01 | **Set** | Record counter, probe, tubing length, zero filter, printer and battery. | Tubing short, as the maker allows |
| IQ-APC-02 | **Certificate** | File the ISO 21501-4 calibration certificate. | In date, no failed point |

### APC: operation (OQ)

#### OQ-APC-01: Flow rate

| | |
|---|---|
| **Why** | The volume of air is part of the result. |
| **You need** | Calibrated flow meter with low resistance |
| **Steps** | 1. Connect the meter to the inlet.<br>2. Read after one minute. |
| **Accept if** | Within 5 % [10] |
| **Record** | Reading |

#### OQ-APC-02: Size calibration

| | |
|---|---|
| **Why** | A flash of light becomes a size. |
| **You need** | Certified beads in clean air (service) |
| **Steps** | 1. Measure bead sizes such as 0.5 µm and 5 µm. |
| **Accept if** | Size error 10 % or less [10] |
| **Record** | Certificate |

#### OQ-APC-03: Counting efficiency

| | |
|---|---|
| **Why** | How many of the particles are really seen. |
| **You need** | Reference counter (service) |
| **Steps** | 1. Compare with the reference at the smallest size and at a larger size. |
| **Accept if** | 50 ± 20 % at the smallest size, 100 ± 10 % at 1.5 to 2 times this size [10] |
| **Record** | Certificate |

#### OQ-APC-04: Size resolution

| | |
|---|---|
| **Why** | Different sizes must stay apart. |
| **You need** | Beads (service) |
| **Steps** | 1. Measure the spread of the signal. |
| **Accept if** | 15 % or less [10] |
| **Record** | Certificate |

#### OQ-APC-05: Zero count (false count)

| | |
|---|---|
| **Why** | Electronic noise must not look like dust. |
| **You need** | Zero filter |
| **Steps** | 1. Fit the filter and let it run to clean itself.<br>2. Count for five minutes or longer. |
| **Accept if** | No more than about 1 count in 5 minutes (typical) |
| **Record** | Count |

#### OQ-APC-06: Alarm, clock and data

| | |
|---|---|
| **Why** | Records need time and place. |
| **You need** | None |
| **Steps** | 1. Set a low alarm limit and draw room air.<br>2. Export the data. |
| **Accept if** | Alarm sounds; data complete |
| **Record** | Print |

### APC: performance (PQ)

#### PQ-APC-01: Room classification exercise

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Cleanroom, plan with positions |
| **Steps** | 1. Measure all positions of one room with the normal method.<br>2. Compare with a second counter. |
| **Accept if** | Same room class with both counters |
| **Record** | Report |

#### PQ-APC-02: Tubing loss

| | |
|---|---|
| **Why** | Large particles stick in long or bent tubing. |
| **You need** | Tubing as used |
| **Steps** | 1. Compare counts at 5 µm with and without the tubing. |
| **Accept if** | Loss 20 % or less, or as set in the protocol (typical) |
| **Record** | Counts |

### APC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-APC-01 | Set | | | | |
| IQ-APC-02 | Certificate | | | | |
| OQ-APC-01 | Flow rate | | | | |
| OQ-APC-02 | Size calibration | | | | |
| OQ-APC-03 | Counting efficiency | | | | |
| OQ-APC-04 | Size resolution | | | | |
| OQ-APC-05 | Zero count (false count) | | | | |
| OQ-APC-06 | Alarm, clock and data | | | | |
| PQ-APC-01 | Room classification exercise | | | | |
| PQ-APC-02 | Tubing loss | | | | |

**When to repeat.** Calibration once a year; zero count before each use.

---

## 23. Microbiological incubator

[Picture, video and explanation](../qc-equipment-visual-guide.md#76-microbiological-incubator) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The display shows one point only. Mapping with many probes shows the coldest and the hottest place. Then these places get the permanent sensor.

### INC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-INC-01 | **Place and power** | Check free space around the cabinet, level feet, no direct sun, emergency power socket. | As in the manual [11] |
| IQ-INC-02 | **Sensors** | Record controller, built-in probe and independent probe with calibration certificates. | In date |
| IQ-INC-03 | **Door, shelves and seals** | Check seals with a strip of paper, count the shelves. | Paper is held on all sides |

### INC: operation (OQ)

#### OQ-INC-01: Controller and display accuracy

| | |
|---|---|
| **Why** | The display is used every day. |
| **You need** | Calibrated logger next to the built-in probe |
| **Steps** | 1. Compare at the setpoint for one hour. |
| **Accept if** | Within 0.5 to 1.0 °C (typical) |
| **Record** | Table |

#### OQ-INC-02: Empty chamber mapping

| | |
|---|---|
| **Why** | Finds hot and cold places. |
| **You need** | At least 9 calibrated probes, 15 for larger cabinets [12] |
| **Steps** | 1. Put probes in all corners and the centre, not touching the walls.<br>2. Set 32.5 °C and wait until it is steady.<br>3. Record every 1 to 5 minutes for at least 24 hours [12]. |
| **Accept if** | All probes 30 to 35 °C all the time (or 20 to 25 °C) |
| **Record** | Drawing, curves, minimum and maximum |

#### OQ-INC-03: Door opening and recovery

| | |
|---|---|
| **Why** | The door opens every day. |
| **You need** | Same probes |
| **Steps** | 1. Open the door for one minute [12].<br>2. Close it and measure the time to return to the range. |
| **Accept if** | Time as in the protocol, often 15 to 30 minutes (typical) |
| **Record** | Curve |

#### OQ-INC-04: Power failure

| | |
|---|---|
| **Why** | Shows how long the plates are safe. |
| **You need** | Same probes |
| **Steps** | 1. Switch the power off.<br>2. Note when the first probe leaves the range.<br>3. Switch on again and note the restart. |
| **Accept if** | Holding time recorded; same setpoint after restart [12] |
| **Record** | Curve |

#### OQ-INC-05: Alarms

| | |
|---|---|
| **Why** | Someone must hear about a fault. |
| **You need** | None |
| **Steps** | 1. Change the alarm limits or warm the alarm probe.<br>2. Test high, low, door and power alarm and the phone message. |
| **Accept if** | Each alarm sounds and reaches the person on duty [13] |
| **Record** | Print |

### INC: performance (PQ)

#### PQ-INC-01: Loaded chamber mapping

| | |
|---|---|
| **Why** | Plates block the air. |
| **You need** | Same probes, normal full load of plates and bottles |
| **Steps** | 1. Load the cabinet as described in the procedure.<br>2. Record at least 24 hours, better 48 to 72 hours [12].<br>3. Do normal door openings. |
| **Accept if** | All probes in the range |
| **Record** | Curves, load picture |

#### PQ-INC-02: Growth test

| | |
|---|---|
| **Why** | Proves that microbes really grow. |
| **You need** | Plates with 100 CFU or less of two or three organisms |
| **Steps** | 1. Put plates at the hottest and the coldest place. |
| **Accept if** | Normal colonies, 50 to 200 % of the control (typical) |
| **Record** | Counts |

### INC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-INC-01 | Place and power | | | | |
| IQ-INC-02 | Sensors | | | | |
| IQ-INC-03 | Door, shelves and seals | | | | |
| OQ-INC-01 | Controller and display accuracy | | | | |
| OQ-INC-02 | Empty chamber mapping | | | | |
| OQ-INC-03 | Door opening and recovery | | | | |
| OQ-INC-04 | Power failure | | | | |
| OQ-INC-05 | Alarms | | | | |
| PQ-INC-01 | Loaded chamber mapping | | | | |
| PQ-INC-02 | Growth test | | | | |

**When to repeat.** Mapping again every one to three years by risk, and after moving, repair or a new load pattern (typical).

---

## 24. Biosafety cabinet (Class II)

[Picture, video and explanation](../qc-equipment-visual-guide.md#77-biosafety-cabinet-class-ii) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

These tests protect people. They are done by a certified field tester, after installation, every year, after moving and after a repair [14].

### BSC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-BSC-01 | **Place** | Check distance from doors, windows, air outlets and walkways, and the space above the exhaust. | No draught in front (typical) |
| IQ-BSC-02 | **Type and connection** | Record type (for example A2), serial number, filter certificates and exhaust connection. | As ordered |
| IQ-BSC-03 | **Services** | Check level stand, power, lamp, socket and gas valve. | Work |

### BSC: operation (OQ)

#### OQ-BSC-01: Downflow speed

| | |
|---|---|
| **Why** | Clean air must cover the whole work surface. |
| **You need** | Calibrated thermal anemometer |
| **Steps** | 1. Measure on a grid of points at the height named by the maker.<br>2. Calculate the average. |
| **Accept if** | Average within 5 % of the certified value in this guide, single points within 25 % or 16 fpm, whichever is larger [15] |
| **Record** | Grid |

#### OQ-BSC-02: Inflow speed

| | |
|---|---|
| **Why** | The air curtain protects the analyst. |
| **You need** | Flow hood or anemometer |
| **Steps** | 1. Measure the inflow with the sash at the working height. |
| **Accept if** | Type A2: 100 feet per minute (0.51 m/s) or more [14] |
| **Record** | Reading |

#### OQ-BSC-03: HEPA filter leak test

| | |
|---|---|
| **Why** | One small hole lets microbes pass. |
| **You need** | Aerosol (for example PAO oil) and photometer |
| **Steps** | 1. Fill the space before the filter with aerosol.<br>2. Scan filter, frame and seal slowly.<br>3. Test both filters. |
| **Accept if** | 0.01 % or less at every point [15] |
| **Record** | Scan report |

#### OQ-BSC-04: Smoke picture

| | |
|---|---|
| **Why** | Shows the direction of the air. |
| **You need** | Smoke stick or smoke generator |
| **Steps** | 1. Test along the sash, the middle line, the edges and the front opening. |
| **Accept if** | No smoke comes out; no dead zone; no smoke passes over the grille to the work [15] |
| **Record** | Video or check list |

#### OQ-BSC-05: Alarms and interlocks

| | |
|---|---|
| **Why** | The user must see a fault. |
| **You need** | None |
| **Steps** | 1. Raise the sash.<br>2. Lower the exhaust flow if it is connected to a duct. |
| **Accept if** | Sash alarm works; exhaust alarm at 20 % loss of flow [15] |
| **Record** | Check list |

#### OQ-BSC-06: Light, noise, UV lamp

| | |
|---|---|
| **Why** | For safe and good work. |
| **You need** | Lux, sound and UV meter |
| **Steps** | 1. Measure at the work surface. |
| **Accept if** | As in the protocol (typical) |
| **Record** | Values |

### BSC: performance (PQ)

#### PQ-BSC-01: Air quality during work

| | |
|---|---|
| **Why** | The cabinet should give grade A air. |
| **You need** | Particle counter, air sampler, settle plates |
| **Steps** | 1. Measure at rest and during normal work, on three days. |
| **Accept if** | Particle and microbe limits of grade A (typical) |
| **Record** | Results |

#### PQ-BSC-02: Cleaning check

| | |
|---|---|
| **Why** | Shows that wiping works. |
| **You need** | Contact plates |
| **Steps** | 1. Take samples before and after the cleaning. |
| **Accept if** | No growth after cleaning (typical) |
| **Record** | Counts |

### BSC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-BSC-01 | Place | | | | |
| IQ-BSC-02 | Type and connection | | | | |
| IQ-BSC-03 | Services | | | | |
| OQ-BSC-01 | Downflow speed | | | | |
| OQ-BSC-02 | Inflow speed | | | | |
| OQ-BSC-03 | HEPA filter leak test | | | | |
| OQ-BSC-04 | Smoke picture | | | | |
| OQ-BSC-05 | Alarms and interlocks | | | | |
| OQ-BSC-06 | Light, noise, UV lamp | | | | |
| PQ-BSC-01 | Air quality during work | | | | |
| PQ-BSC-02 | Cleaning check | | | | |

**When to repeat.** Every year, after moving and after repair [14].

---

## 25. Light microscope

[Picture, video and explanation](../qc-equipment-visual-guide.md#78-light-microscope) · Instrument group A or B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

If it is used only to look, a check is enough. If sizes are measured, the scale in the eyepiece or the software must be calibrated.

### MIC: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-MIC-01 | **Parts** | Record stand, eyepieces, objectives and camera with serial numbers. | Complete, lenses clean, no scratch or fungus |
| IQ-MIC-02 | **Table** | Check steady table without vibration. | Image does not shake at the highest magnification |

### MIC: operation (OQ)

#### OQ-MIC-01: Even light and centring

| | |
|---|---|
| **Why** | Uneven light hides details. |
| **You need** | Clean slide |
| **Steps** | 1. Centre the condenser.<br>2. Look at an empty field with every objective. |
| **Accept if** | Even bright field, no shadow (typical) |
| **Record** | Pictures |

#### OQ-MIC-02: Mechanical parts

| | |
|---|---|
| **Why** | The focus must hold. |
| **You need** | Slide |
| **Steps** | 1. Move focus and stage over the whole range.<br>2. Focus and wait five minutes. |
| **Accept if** | No jump, focus stays (typical) |
| **Record** | Observation |

#### OQ-MIC-03: Scale calibration for each objective

| | |
|---|---|
| **Why** | Turns scale marks into micrometres. |
| **You need** | Certified stage micrometer (0.01 mm steps) |
| **Steps** | 1. Lay the eyepiece scale and the stage scale over each other.<br>2. Find two places where the lines meet.<br>3. One eyepiece step = stage steps × 10 µm ÷ eyepiece steps [16].<br>4. Repeat for 10x, 40x and 100x. |
| **Accept if** | Within 2 to 5 % of the expected value (typical) |
| **Record** | Table for each objective |

#### OQ-MIC-04: Camera and software measurement

| | |
|---|---|
| **Why** | The software uses its own scale. |
| **You need** | Same stage micrometer |
| **Steps** | 1. Measure 100 µm on the screen five times with each objective. |
| **Accept if** | Within 2 to 5 % (typical) |
| **Record** | Readings |

#### OQ-MIC-05: Resolution

| | |
|---|---|
| **Why** | Shows that fine details can be seen. |
| **You need** | Test slide with lines |
| **Steps** | 1. Find the finest group of lines that is still separate. |
| **Accept if** | As expected for the objective (typical) |
| **Record** | Picture |

### MIC: performance (PQ)

#### PQ-MIC-01: Gram stain controls

| | |
|---|---|
| **Why** | The real use. |
| **You need** | Known Gram-positive and Gram-negative bacteria |
| **Steps** | 1. Two analysts stain and judge coded slides. |
| **Accept if** | All correct |
| **Record** | Record |

#### PQ-MIC-02: Size measurement

| | |
|---|---|
| **Why** | Only if particles are measured. |
| **You need** | Certified beads, for example 10 µm and 25 µm |
| **Steps** | 1. Measure at least 20 beads. |
| **Accept if** | Mean within 5 to 10 % (typical) |
| **Record** | Table |

### MIC: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-MIC-01 | Parts | | | | |
| IQ-MIC-02 | Table | | | | |
| OQ-MIC-01 | Even light and centring | | | | |
| OQ-MIC-02 | Mechanical parts | | | | |
| OQ-MIC-03 | Scale calibration for each objective | | | | |
| OQ-MIC-04 | Camera and software measurement | | | | |
| OQ-MIC-05 | Resolution | | | | |
| PQ-MIC-01 | Gram stain controls | | | | |
| PQ-MIC-02 | Size measurement | | | | |

**When to repeat.** Scale calibration once a year and after service [16].

---

## Full forms used on this page

| Short | Full form |
|---|---|
| APC | Airborne Particle Counter |
| BSC | Biosafety Cabinet |
| CFU | Colony Forming Unit |
| d50 | The particle size that an air sampler catches with 50 % efficiency |
| fpm | Feet Per Minute (100 fpm = 0.51 m/s) |
| FTM | Fluid Thioglycollate Medium |
| HEPA | High Efficiency Particulate Air (filter) |
| IQ | Installation Qualification |
| ISO | International Organization for Standardization |
| LAL | Limulus Amebocyte Lysate |
| OQ | Operational Qualification |
| PAO | Polyalphaolefin, an oil used to test HEPA filters |
| PQ | Performance Qualification |
| psi | Pound-force per Square Inch, a unit of pressure |
| rpm | Revolutions Per Minute |
| SCDM | Soybean Casein Digest Medium |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |

## Resources

Read on 30 and 31 Dec 2026.

1. **USP <1788> Methods for the determination of particulate matter** (older official text, copy). https://drugfuture.com/Pharmacopoeia/usp38/data/v38332/usp38nf33s2_c1788.html
2. **Harmonised pharmacopoeia text, Sub-visible particles** (PMDA copy). https://www.pmda.go.jp/files/000283856.pdf
3. **Lonza, What the PyroTec Pro IOPQ contains.** https://knowledge.lonza.com/faq?id=1419
4. **BioTek, Synergy H1 user manual** (system test, absorbance plate test, liquid tests, IQ/OQ/PQ package). https://cqls.oregonstate.edu/sites/cqls.oregonstate.edu/files/synergy_h1_user_manual_sd-xb000426.pdf
5. **Harmonised pharmacopoeia text, Bacterial endotoxins** (PMDA copy). https://www.pmda.go.jp/files/000280573.pdf
6. **Molecular Devices, GxP assessments of microplate readers** (service at least once a year, user is responsible for PQ). https://www.moleculardevices.com/sites/default/files/en/assets/white-paper/br/gxp-regulated-industry-assessments-of-microplate-readers.pdf
7. **Merck, Steritest Symbio pump user guide** (speed range, pressure sensor test, yearly service). https://b2b.sigmaaldrich.com/deepweb/assets/sigmaaldrich/product/documents/192/650/symbio-user-guide-pf16598en-ms.pdf
8. **Merck, Sterility testing** (membrane filtration, media, 14 days). https://www.sigmaaldrich.com/ID/en/applications/microbiological-testing/sterility-testing
9. **Merck, Guide to buying a microbial air sampler** (physical and biological efficiency, flow, calibration). https://www.sigmaaldrich.com/GB/en/technical-documents/technical-article/microbiological-testing/viable-air-monitoring/a-guide-to-buying-the-right-microbial-air-sampler
10. **Particle Measuring Systems, ISO 21501-4 calibration overview.** https://www.pmeasuring.com/blog-iso-21501-4-calibration-overview/
11. **Eupry, IQ, OQ and PQ for incubators.** https://eupry.com/iq-oq-pq/incubators/
12. **Vaisala, Eight steps for validating and mapping a chamber.** https://www.vaisala.com/en/application-note/8-steps-validatingmapping-chamber
13. **WHO, Technical supplement 7, Qualification of temperature-controlled storage areas, May 2015** (mapping, alarms, power failure, door recovery). https://log.logcluster.org/sites/default/files/2024-08/WHO%20-%20Supplement%2007%20-%20Qualification%20of%20Temperature-controlled%20Storage%20Areas%20-%20May%202015.pdf
14. **University of Nebraska Medical Center, Laboratory hood manual** (field tests, 100 fpm for Type A2, when to certify). https://www.unmc.edu/ehs/safety/lab-safety/laboratoryhoodmanual.pdf
15. **Stanford University, Biosafety cabinet testing and performance standards.** https://ehs.stanford.edu/wp-content/uploads/10.2.3-SU-BSC-testing-and-performance-standards.pdf
16. **Pharmaguideline, SOP for operation and calibration of a microscope** (stage micrometer formula, 10x, 40x and 100x, yearly). https://www.pharmaguideline.com/2011/02/sop-for-operation-and-calibration-of.html
