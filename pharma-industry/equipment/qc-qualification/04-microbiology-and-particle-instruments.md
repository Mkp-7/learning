# Microbiology and Particle Instruments: IQ, OQ and PQ Test Scripts

*Qualification file · 8 instruments · 23 instrument scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-6 and OQ-1 to OQ-4) are written once, in the [master guide](00-iq-oq-pq-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and the instrument's own scripts. Every script ends with the same [closing steps](00-iq-oq-pq-master-guide.md#closing-steps-for-every-script).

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

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-LPC-1 and OQ-LPC-2 |
| PQ | none | PQ-LPC-1 |

### LPC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Sensor and syringe:** Record sensor range, serial number, syringe size and probe length. | Sensor covers 10 µm and 25 µm |
| IQ-3 | **Clean place:** Set up in filtered air, away from printers and paper. | Low dust |

### LPC: own scripts

#### OQ-LPC-1: Sample volume and flow verification

**Objective:** To verify that the counted volume is right and the flow suits the sensor.

**Prerequisites:** Balance, stopwatch, filtered water.

**Procedure:**

1. Weigh a beaker with water, draw the set volume, for example 5 mL, and weigh again. Repeat.
2. Time each draw and calculate the flow.

**Acceptance criteria:**

- Volume: within 5 % [1]
- Flow: within the range given for the sensor [1]

#### OQ-LPC-2: Particle size and count verification

**Objective:** To verify that the counter reports the right size and the right number.

**Prerequisites:** Certified beads of at least 10, 15 and 25 µm; USP Particle Count reference standard (blank and suspension).

**Procedure:**

1. **Size calibration:** measure each bead size and let the software build the curve.
2. **Resolution:** measure the spread of the signal for the 10 µm beads.
3. **Threshold:** count above and below one bead size.
4. **Count:** degas and swirl gently, measure blank and suspension, and calculate the count per mL and the ratio of 10 µm to 15 µm.

**Acceptance criteria:**

- Curve accepted by the software [1]
- Resolution: 10 % or less [1]
- Threshold: close to half on each side, as in the maker's limit (typical)
- Count and ratio: within the limits on the certificate [1]

#### PQ-LPC-1: Blank and product test

**Objective:** To show that the full method works with clean glassware and your product.

**Prerequisites:** OQ passed. Rinsed glassware, filtered water, one product batch.

**Procedure:**

1. Run a water blank.
2. Test the product by the full method: four portions of 5 mL or more, the first one thrown away [2].
3. A second analyst repeats the test.

**Acceptance criteria:**

- Blank within the limit of the method
- Both analysts agree within the protocol limit

**When to repeat.** Calibration at least every six months [1]; count standard at the same time.

---

## 19. Endotoxin reader (LAL test)

[Picture, video and explanation](../qc-equipment-visual-guide.md#72-endotoxin-reader-lal-test) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Reader, incubator and software are one system. The maker sells a test plate with certified filters for the OQ.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-LAL-1 and OQ-LAL-2 |
| PQ | none | PQ-LAL-1 |

### LAL: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Reader and computer:** Record serial numbers, software version and filter wavelengths (405 nm). | As ordered [3] |
| IQ-5 | **Test plate:** Check the certificate of the absorbance test plate. | In date |
| IQ-6 | **Method files:** Check template, onset colour value, reading interval and who may change them. | Locked for analysts |
| OQ-2 | **Self test:** start the built-in test of lamp, filters and electronics | Pass [4] |

### LAL: own scripts

#### OQ-LAL-1: Optical performance verification

**Objective:** To verify that every well is read at the right place with the right absorbance.

**Prerequisites:** Certified absorbance test plate; yellow or blue dye in rising strength.

**Procedure:**

1. **Alignment:** run the plate position test.
2. **Accuracy and repeatability:** read the test plate several times and compare with the certificate.
3. **Liquid test:** fill a plate with the dye as in the manual, read it and let the software calculate linearity and repeatability.

**Acceptance criteria:**

- Alignment: pass [4]
- Accuracy: within the plate certificate and the maker's limits [4], often 0.010 A plus 1 % (typical)
- Liquid test: within the maker's limits [4]

#### OQ-LAL-2: Chamber temperature and timer verification

**Objective:** To verify the two conditions that control the enzyme reaction.

**Prerequisites:** Calibrated thin probes or a sensor plate, stopwatch.

**Procedure:**

1. Fill wells with water and measure centre and corners for 60 minutes at 37 °C.
2. Compare the timer with the stopwatch over 30 minutes.

**Acceptance criteria:**

- 37 ± 1 °C in all wells [5]
- Timer: within 1 % (typical)

#### PQ-LAL-1: Standard curve and product recovery

**Objective:** To show that reader, reagent, analyst and product work together.

**Prerequisites:** OQ passed. LAL reagent, endotoxin standard, endotoxin-free water, three product batches.

**Procedure:**

1. Each analyst prepares a full standard curve alone: at least three levels, three wells each.
2. Test the diluted product with and without added endotoxin and calculate the recovery.

**Acceptance criteria:**

- Correlation |r| 0.980 or more; blank below the lowest standard [5]
- Recovery 50 to 200 % [5]

**When to repeat.** Service and OQ at least once a year [6]. A standard curve is run with every test or as your procedure allows.

---

## 20. Sterility test pump and canisters

[Picture, video and explanation](../qc-equipment-visual-guide.md#73-sterility-test-pump-and-canisters) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pump itself is simple, so it has one OQ script. The large part is PQ: proof that the method finds microbes and does not add any.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-STER-1 |
| PQ | none | PQ-STER-1 and PQ-STER-2 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### STER: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Pump and place:** Check pump, bottle holder, foot switch and drain. Check that it fits in the isolator or clean bench. | Complete, surfaces can be disinfected |
| IQ-2 | **Canister sets:** Record type, 0.45 µm membrane, sterility certificate and expiry date. | As in the method |
| OQ-2 | **Controls:** test start, stop, foot switch, open pump head and alarms | Each works; pump stops when the head is open (typical) |

### STER: own scripts

#### OQ-STER-1: Pump and filtration verification

**Objective:** To verify flow, equal filling, pressure stop and an undamaged membrane.

**Prerequisites:** Stopwatch, two measuring cylinders, water, pressure tool and integrity test of the maker.

**Procedure:**

1. **Flow:** set a low, middle and high speed (maximum for one model is 240 rpm [7]) and collect water for one minute.
2. **Equal split:** pump 200 mL through a set and collect each side.
3. **Pressure stop:** run the pressure sensor test in the menu.
4. **Membrane:** test used sets after the highest volume and speed.

**Acceptance criteria:**

- Flow: within the maker's limit, often 10 % (typical)
- Split: difference 10 % or less (typical)
- Pressure: 37 to 53 psi (2.5 to 3.6 bar) [7]
- Membrane: no defect (typical)

#### PQ-STER-1: Method suitability with your product

**Objective:** To show that microbes still grow when your product is tested.

**Prerequisites:** OQ passed. FTM and SCDM, rinse fluid, six named test organisms at 100 CFU or less.

**Procedure:**

1. **Growth promotion:** add each organism to a fresh bottle and incubate up to 3 days for bacteria and 5 days for fungi.
2. **Suitability:** filter the product and rinse, add the organism to the last rinse, add media and incubate up to 5 days. Compare with a control without product.

**Acceptance criteria:**

- Clear growth in every bottle (typical)
- Growth like the control for all organisms (typical)

#### PQ-STER-2: Negative control runs

**Objective:** To show that analyst, place and equipment add no microbes.

**Prerequisites:** Method suitability passed. Sterile rinse fluid; decontaminated isolator or clean bench.

**Procedure:**

1. Run at least three full tests with sterile fluid and incubate for 14 days [8].
2. If an isolator is used, put biological indicators (10⁶ spores) at the worst places of the full load and run the hydrogen peroxide cycle three times.

**Acceptance criteria:**

- No growth in any canister
- No indicator grows (typical)

**When to repeat.** Pump service once a year [7]. Method suitability again when product, volume or media change.

---

## 21. Microbial air sampler and plates

[Picture, video and explanation](../qc-equipment-visual-guide.md#74-microbial-air-sampler-and-plates) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The two questions are: is the air volume right, and does the sampler catch living microbes? The user tests the first. The maker proves the second.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-MAS-1 |
| PQ | none | PQ-MAS-1 |

### MAS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-1 | **Maker's efficiency report:** File the reports on physical efficiency (d50) and biological efficiency. | Report according to EN 17141 or ISO 14698 [9] |
| IQ-2 | **Set:** Record sampler, head, battery and charger. Check that your plate size fits the head. | Correct distance between plate and lid |
| IQ-2 | **Head:** Check that all holes are open and that the head can be sterilised. | No blocked hole |
| OQ-2 | **Battery alarm:** run full cycles until the low-battery alarm, then measure the flow | Flow still within the limit at the alarm (typical) |

### MAS: own scripts

#### OQ-MAS-1: Air flow and volume verification

**Objective:** To verify that the sampler draws the volume it shows, without disturbing the clean air.

**Prerequisites:** Calibrated anemometer or flow adapter, stopwatch, smoke generator, agar plate in place.

**Procedure:**

1. **Flow:** fit the adapter, start and read. Repeat three times.
2. **Volume:** run 100, 500 and 1,000 L and take the time.
3. **Smoke:** film the air around the sampler at its place in the room.

**Acceptance criteria:**

- Flow: within 5 % of 100 L/min, or the maker's limit [9] (typical)
- Time: within 2 % (typical)
- Smoke: no backflow over the product (typical)

#### PQ-MAS-1: Sampling in the real room

**Objective:** To show that plates, cleaning and sampler work in normal use.

**Prerequisites:** OQ passed. Agar plates, test organisms, a second qualified sampler.

**Procedure:**

1. **Plates:** expose empty plates for the longest time used, add 100 CFU or less and incubate.
2. **Head cleaning:** load and unload a plate ten times without sampling.
3. **Comparison:** sample side by side at least ten times in a room with some microbes.

**Acceptance criteria:**

- Plates: 50 % or more, often 70 % or more, of the control plate (typical)
- Head cleaning: no growth (typical)
- Comparison: no large difference by the test in the protocol (typical)

**When to repeat.** Calibration once a year by an ISO 17025 laboratory [9].

---

## 22. Airborne particle counter

[Picture, video and explanation](../qc-equipment-visual-guide.md#75-airborne-particle-counter) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The full calibration needs a laboratory with known particles, so it goes to a service. The user checks the certificate, the flow and the zero count.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-APC-1 and OQ-APC-2 |
| PQ | none | PQ-APC-1 |

### APC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Set:** Record counter, probe, tubing length, zero filter, printer and battery. | Tubing short, as the maker allows |
| IQ-5 | **Certificate:** File the ISO 21501-4 calibration certificate. | In date, no failed point |
| OQ-2 | **Count alarm:** set a low alarm limit and draw room air | Alarm sounds (typical) |

### APC: own scripts

#### OQ-APC-1: Service calibration review

**Objective:** To verify that size, resolution and counting efficiency were calibrated and passed.

**Prerequisites:** ISO 21501-4 certificate of the service laboratory for this serial number.

**Procedure:**

1. Compare serial number and date with the counter.
2. Check each result on the certificate against the limits.

**Acceptance criteria:**

- Size error 10 % or less [10]
- Counting efficiency 50 ± 20 % at the smallest size, 100 ± 10 % at 1.5 to 2 times this size [10]
- Size resolution 15 % or less [10]

#### OQ-APC-2: Flow and zero count verification

**Objective:** To verify that the air volume is right and that the counter shows no false particles.

**Prerequisites:** Calibrated flow meter with low resistance, zero filter.

**Procedure:**

1. **Flow:** connect the meter to the inlet and read after one minute.
2. **Zero count:** fit the filter, let the counter clean itself, then count for five minutes or longer.

**Acceptance criteria:**

- Flow: within 5 % [10]
- Zero count: no more than about 1 count in 5 minutes (typical)

#### PQ-APC-1: Room classification exercise

**Objective:** To show that the counter gives the right room class in normal use.

**Prerequisites:** OQ passed. Cleanroom plan with positions, tubing as used, a second qualified counter.

**Procedure:**

1. Measure all positions of one room with the normal method and compare with the second counter.
2. Compare the counts at 5 µm with and without the tubing.

**Acceptance criteria:**

- Same room class with both counters
- Tubing loss 20 % or less, or as set in the protocol (typical)

**When to repeat.** Calibration once a year; zero count before each use.

---

## 23. Microbiological incubator

[Picture, video and explanation](../qc-equipment-visual-guide.md#76-microbiological-incubator) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The display shows one point only. Mapping with many probes shows the coldest and the hottest place. Then these places get the permanent sensor.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 to OQ-3 | OQ-INC-1 to OQ-INC-3 |
| PQ | none | PQ-INC-1 |

IQ-6 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### INC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Door, shelves and seals:** Check seals with a strip of paper, count the shelves. | Paper is held on all sides |
| IQ-3 | **Place and power:** Check free space around the cabinet, level feet, no direct sun, emergency power socket. | As in the manual [11] |
| IQ-5 | **Sensors:** Record controller, built-in probe and independent probe with calibration certificates. | In date |
| OQ-3 | **Holding time:** leave the mapping probes in, switch the power off and note when the first probe leaves the range | Holding time recorded; same setpoint after restart [12] |

### INC: own scripts

#### OQ-INC-1: Setpoint and alarm verification

**Objective:** To verify the settings and that a fault reaches a person.

**Prerequisites:** Approved list of setpoints and alarm limits, calibrated logger next to the built-in probe.

**Procedure:**

1. Compare setpoint, alarm limits and delays with the approved list.
2. Compare the display with the logger for one hour.
3. Challenge the high, low, door and power alarm and check the phone message. Restore the settings.

**Acceptance criteria:**

- All settings agree with the list
- Display: within 0.5 to 1.0 °C (typical)
- Each alarm sounds and reaches the person on duty [13]

#### OQ-INC-2: Empty chamber temperature distribution study

**Objective:** To verify that every place in the empty chamber stays in the range.

**Prerequisites:** Setpoint script passed. Calibrated probes, checked before and after the study (typical); approved probe layout.

**Procedure:**

1. Put at least 9 probes, 15 in larger cabinets [12], in all corners and the centre, without touching the walls.
2. Set 32.5 °C and wait until steady.
3. Record every 1 to 5 minutes for at least 24 hours [12].
4. Report lowest and highest value and their places.

**Acceptance criteria:**

- All probes 30 to 35 °C (or 20 to 25 °C) during the whole study

#### OQ-INC-3: Open door and recovery study

**Objective:** To verify that the chamber returns to its range after a normal door opening.

**Prerequisites:** Empty chamber study passed, same probes.

**Procedure:**

1. Open the door for one minute [12] and close it.
2. Measure the time until the last probe is back in the range.

**Acceptance criteria:**

- Recovery time as in the protocol, often 15 to 30 minutes (typical)

#### PQ-INC-1: Loaded chamber study with growth test

**Objective:** To show that a full load stays in the range and that microbes really grow.

**Prerequisites:** OQ passed. Calibrated probes, checked before and after the study (typical); approved probe layout. Normal full load; plates with 100 CFU or less of two or three organisms.

**Procedure:**

1. Load the cabinet as the SOP says and take a picture.
2. Record at least 24 hours, better 48 to 72 hours [12], with normal door openings.
3. Put the inoculated plates at the hottest and the coldest place.

**Acceptance criteria:**

- All probes in the range
- Normal colonies, 50 to 200 % of the control (typical)

**When to repeat.** Mapping again every one to three years by risk, and after moving, repair or a new load pattern (typical).

---

## 24. Biosafety cabinet (Class II)

[Picture, video and explanation](../qc-equipment-visual-guide.md#77-biosafety-cabinet-class-ii) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

These tests protect people. They are done by a certified field tester, after installation, every year, after moving and after a repair [14].

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-BSC-1 and OQ-BSC-2 |
| PQ | none | PQ-BSC-1 |

### BSC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Type and connection:** Record type (for example A2), serial number, filter certificates and exhaust connection. | As ordered |
| IQ-3 | **Place:** Check distance from doors, windows, air outlets and walkways, and the space above the exhaust. | No draught in front (typical) |
| IQ-3 | **Services:** Check level stand, power, lamp, socket and gas valve. | Work |
| OQ-2 | **Sash and exhaust alarm:** raise the sash; lower the exhaust flow if the cabinet is connected to a duct | Sash alarm works; exhaust alarm at 20 % loss of flow [15] |
| OQ-2 | **Light, noise, UV lamp:** measure at the work surface | As in the protocol (typical) |

### BSC: own scripts

#### OQ-BSC-1: Airflow verification

**Objective:** To verify that the air protects both the product and the analyst.

**Prerequisites:** Certified field tester, calibrated anemometer or flow hood, smoke stick. Sash at working height.

**Procedure:**

1. **Downflow:** measure on a grid at the height named by the maker and calculate the average.
2. **Inflow:** measure the air drawn in at the front.
3. **Smoke:** test along the sash, the middle line, the edges and the front opening.

**Acceptance criteria:**

- Downflow: average within 5 % of the certified value in this guide, single points within 25 % or 16 fpm, whichever is larger [15]
- Inflow, type A2: 100 feet per minute (0.51 m/s) or more [14]
- Smoke: none comes out, no dead zone, none passes over the grille to the work [15]

#### OQ-BSC-2: HEPA filter leak verification

**Objective:** To verify that both filters and their seals have no hole.

**Prerequisites:** Aerosol, for example PAO oil, and a calibrated photometer.

**Procedure:**

1. Fill the space before the filter with aerosol.
2. Scan filter, frame and seal slowly. Test the downflow and the exhaust filter.

**Acceptance criteria:**

- 0.01 % or less at every point [15]

#### PQ-BSC-1: Air quality during normal work

**Objective:** To show that the cabinet keeps the work area clean.

**Prerequisites:** OQ passed. Particle counter, air sampler, settle plates and contact plates.

**Procedure:**

1. Measure particles and microbes at rest and during normal work, on three days.
2. Take contact plates before and after the cleaning.

**Acceptance criteria:**

- Particle and microbe limits of grade A (typical)
- No growth after cleaning (typical)

**When to repeat.** Every year, after moving and after repair [14].

---

## 25. Light microscope

[Picture, video and explanation](../qc-equipment-visual-guide.md#78-light-microscope) · Instrument group A or B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

If it is used only to look, a check is enough. If sizes are measured, the scale in the eyepiece or the software must be calibrated.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-MIC-1 |
| PQ | none | PQ-MIC-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### MIC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Parts:** Record stand, eyepieces, objectives and camera with serial numbers. | Complete, lenses clean, no scratch or fungus |
| IQ-3 | **Table:** Check steady table without vibration. | Image does not shake at the highest magnification |
| OQ-2 | **Light and mechanics:** look at an empty field with each objective; move focus and stage over the whole range; focus and wait five minutes | Even bright field; no jump, focus stays (typical) |

### MIC: own scripts

#### OQ-MIC-1: Magnification and measurement verification

**Objective:** To verify sizes in micrometres for each objective. Not needed if the microscope is used only to look.

**Prerequisites:** Certified stage micrometer (0.01 mm steps), test slide with lines.

**Procedure:**

1. **Eyepiece scale:** lay it over the stage scale and find two places where the lines meet. One eyepiece step = stage steps × 10 µm ÷ eyepiece steps [16]. Repeat for 10x, 40x and 100x.
2. **Camera software:** measure 100 µm five times with each objective.
3. **Resolution:** find the finest group of lines that is still separate.

**Acceptance criteria:**

- Scale and software: within 2 to 5 % of the expected value (typical)
- Resolution: as expected for the objective (typical)

#### PQ-MIC-1: Gram stain and size controls

**Objective:** To show that analysts get the right answer in normal use.

**Prerequisites:** OQ passed. Known Gram-positive and Gram-negative bacteria; certified beads, for example 10 and 25 µm, if sizes are measured.

**Procedure:**

1. Two analysts stain and judge coded slides.
2. Measure at least 20 beads.

**Acceptance criteria:**

- All slides correct
- Mean size within 5 to 10 % (typical)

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
| SOP | Standard Operating Procedure |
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
