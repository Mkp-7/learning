# Tablet and Capsule Testers: IQ, OQ and PQ Test Scripts

*Qualification file · 4 instruments · 10 instrument scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-6 and OQ-1 to OQ-4) are written once, in the [master guide](00-iq-oq-pq-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and the instrument's own scripts. Every script ends with the same [closing steps](00-iq-oq-pq-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

**On this page**

- [Dissolution tester](#14-dissolution-tester)
- [Disintegration tester](#15-disintegration-tester)
- [Tablet hardness tester](#16-tablet-hardness-tester)
- [Friability tester](#17-friability-tester)

---

## 14. Dissolution tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#61-dissolution-tester) · Instrument group B or C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

There are two ways to prove it works. Mechanical qualification measures every distance, angle and speed. The performance verification test (PVT) uses USP tablets with a known result. Many labs do both.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-DIS-1 and OQ-DIS-2 |
| PQ | none | PQ-DIS-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### DIS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Vessels, paddles, baskets:** Record a number for each vessel, shaft, paddle and basket. Check for scratches, rust and bent mesh. Check size certificates. | All parts numbered, certificates filed |
| IQ-2 | **Bath and heater:** Fill the bath, check for leaks, circulation and water cleaner. | No leak |
| IQ-3 | **Bench and vibration:** Check level bench and no vibration from pumps, shakers or a centrifuge nearby. | Level, quiet |

### DIS: own scripts

#### OQ-DIS-1: Mechanical calibration verification

**Objective:** To verify that every vessel position has the right shape, height and speed.

**Prerequisites:** Dial gauge, digital level, centring tool, 25 mm depth gauge, calibrated tachometer.

**Procedure:**

1. Measure all six positions:
2. **Wobble:** hold the gauge about 20 mm above the paddle or basket and turn slowly.
3. **Verticality:** measure each shaft and vessel in two directions at 90°.
4. **Centring:** measure shaft against vessel axis at the top and lower down.
5. **Depth:** lower the shaft on the gauge at the vessel bottom.
6. **Speed:** measure at 50 and 100 rpm.

**Acceptance criteria:**

- Wobble: 1.0 mm or less [1]
- Verticality: shaft 0.5° or less, vessel 1.0° or less [1]
- Centring: 1.0 mm or less [1]
- Depth: 25 ± 2 mm [1]
- Speed: within 2 rpm [1] (4 % is the pharmacopoeia limit)

#### OQ-DIS-2: Temperature, timer and sampler verification

**Objective:** To verify the conditions of the test run.

**Prerequisites:** Calibrated thermometer, stopwatch, balance. Vessels filled with 900 mL.

**Procedure:**

1. Measure every vessel at the start and at the end of the longest test.
2. Check three sampling times with the stopwatch.
3. Weigh the drawn volume six times (automatic sampler only).

**Acceptance criteria:**

- 37 ± 0.5 °C, all vessels alike within 0.5 °C [1]
- Time within 2 %; volume within the maker's limit (typical)

#### PQ-DIS-1: Performance verification test (PVT)

**Objective:** To show that tester, medium and analyst together give the known result.

**Prerequisites:** OQ passed. USP Prednisone tablets with their certificate, degassed water, UV-Vis, and a product batch with a known profile.

**Procedure:**

1. Run six tablets with the paddle (Apparatus 2) as the certificate says. Do a second run, or use the two-stage plan.
2. Calculate geometric mean and %CV with the USP tool.
3. Repeat with the basket (Apparatus 1) only if you use it.
4. Two analysts test the product batch.

**Acceptance criteria:**

- PVT: both values within the limits on the lot certificate [2]
- Product: mean within 5 to 10 % at each time (typical)

**When to repeat.** USP recommends the PVT every six months [2]. Repeat mechanical checks after moving or repair.

---

## 15. Disintegration tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#62-disintegration-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pharmacopoeia fixes stroke, temperature and the size of tubes and mesh. So one OQ script measures them all.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-DT-1 |
| PQ | none | PQ-DT-1 |

### DT: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Basket parts:** Measure tubes, discs and mesh opening with a calliper or gauge. | Mesh 1.8 to 2.2 mm [3] [4] |
| IQ-2 | **Bath:** Fill, check for leaks, check circulation. | No leak |

### DT: own scripts

#### OQ-DT-1: Movement, temperature and timer verification

**Objective:** To verify that the basket moves and the bath heats as the pharmacopoeia asks.

**Prerequisites:** Stopwatch, ruler or height gauge, calibrated thermometer.

**Procedure:**

1. **Strokes:** count for three minutes at each station and divide by three.
2. **Stroke length:** measure the highest and lowest point of the basket.
3. **Position:** measure the mesh below the surface at the top, and above the bottom at the lowest point.
4. **Temperature:** measure each beaker at the start and after 60 minutes.
5. **Timer:** run 5 and 30 minutes.

**Acceptance criteria:**

- Strokes: 29 to 32 per minute [4]
- Stroke length: 53 to 57 mm [4]
- Position: at least 15 mm below the surface and 25 mm above the bottom [4]
- Temperature: 37 ± 2 °C [4]
- Timer: within 1 to 2 seconds per 5 minutes, basket lifts at the end (typical)

#### PQ-DT-1: Test of known tablets

**Objective:** To show that the tester gives the right decision.

**Prerequisites:** OQ passed. A batch that passes, and slow tablets if you have them.

**Procedure:**

1. Test six tablets of each kind on every station.

**Acceptance criteria:**

- Same decision as the reference result

**When to repeat.** Once a year; temperature is recorded in every test.

---

## 16. Tablet hardness tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#63-tablet-hardness-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The load cell is checked with weights or a reference load cell. Weights are in kilograms, but the result is in newtons: 1 kg pulls with about 9.81 N.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-HARD-1 and OQ-HARD-2 |
| PQ | none | PQ-HARD-1 |

IQ-6, OQ-3 and OQ-4 are added only if the instrument has a computer or stores electronic records.

### HARD: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Jaws:** Check that jaws are clean, flat and parallel, with a feeler gauge or light gap. | Parallel [5] |
| IQ-2 | **Settings:** Record unit (N), test mode (constant speed or constant force) and its value. | 20 N per second or less, or 3.5 mm per second or less [5] |

### HARD: own scripts

#### OQ-HARD-1: Force verification

**Objective:** To verify that the load cell shows the true force.

**Prerequisites:** Certified weights from 1 to 30 kg, or a reference load cell.

**Procedure:**

1. Set zero and check that the display step is 1 N or finer.
2. Put on at least three weights that cover your range and read each, going up and down.
3. Measure one weight ten times.

**Acceptance criteria:**

- Within 0.25 kg over 1 to 30 kg [3]; at least three points and 1 N resolution [5]
- RSD of ten readings 1 % or less (typical)

#### OQ-HARD-2: Jaw speed and size measurement verification

**Objective:** To verify the jaw speed and, if fitted, the thickness and diameter gauge.

**Prerequisites:** Stopwatch, calliper, gauge blocks, for example 5, 10 and 20 mm.

**Procedure:**

1. Time the jaw over a known distance.
2. Measure each gauge block five times.

**Acceptance criteria:**

- Speed: within the maker's limit (typical)
- Size: within 0.05 to 0.1 mm (typical)

#### PQ-HARD-1: Comparison on real tablets

**Objective:** To show that the tester agrees with another qualified tester. A tablet breaks, so the means are compared.

**Prerequisites:** OQ passed. One batch, a second qualified tester.

**Procedure:**

1. Break ten tablets on each tester and compare the means.

**Acceptance criteria:**

- Difference 10 % or less (typical)

**When to repeat.** Once or twice a year; weight check monthly.

---

## 17. Friability tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#64-friability-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pharmacopoeia fixes drum size, speed and number of turns. So one OQ script is enough.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-5 | none |
| OQ | OQ-1 and OQ-2 | OQ-FRI-1 |
| PQ | none | PQ-FRI-1 |

### FRI: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Drum dimensions:** Measure inner diameter (283 to 291 mm), depth (36 to 40 mm) and arm radius. | As in the pharmacopoeia [6] |
| IQ-2 | **Surface:** Check that the drum is clear, smooth and free of static dust. | No scratch, no crack |

### FRI: own scripts

#### OQ-FRI-1: Rotation and drop verification

**Objective:** To verify speed, number of turns and the free fall of the tablets.

**Prerequisites:** Stopwatch or tachometer, level. Drum size already checked in IQ.

**Procedure:**

1. Count the turns for four minutes.
2. Set 100 turns and count them.
3. Check the level, and watch that tablets fall from the arm on every turn.
4. If there are two drums, run half of one sample in each.

**Acceptance criteria:**

- 25 ± 1 rpm [6] [3]
- Exactly 100 turns, stops by itself [3]
- Level; free fall on each turn (typical)
- Two drums differ by 0.1 to 0.2 % or less (typical)

#### PQ-FRI-1: Test of known tablets

**Objective:** To show that the full test gives the right result.

**Prerequisites:** OQ passed. Calibrated balance; about 6.5 g of tablets, or ten tablets if one weighs more than 650 mg [6].

**Procedure:**

1. Dust, weigh, run 100 turns, dust and weigh again.
2. Repeat with a second analyst.

**Acceptance criteria:**

- Loss 1.0 % or less, no broken tablet, both analysts agree [6]

**When to repeat.** Once a year.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| CV, %CV | Coefficient of Variation (the same as RSD) |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| PVT | Performance Verification Test |
| rpm | Revolutions Per Minute |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |

## Resources

Read on 30 and 31 Dec 2026.

1. **Agilent, Dissolution mechanical qualification.** https://www.agilent.com/Library/service/Public/DissolutionMQ.pdf
2. **USP, Dissolution performance verification test (PVT).** https://www.usp.org/node/11391
3. **Qualification of laboratory equipments** (slides: hardness, friability and disintegration testers). https://www.slideshare.net/VaishaliDandge/qualification-of-laboratory-equipments-249516111
4. **Harmonised pharmacopoeia text, Disintegration** (PMDA copy). https://www.pmda.go.jp/files/000276109.pdf
5. **USP <1217> Tablet breaking force** (older official text, copy). https://www.drugfuture.com/Pharmacopoeia/usp38/data/v38332/usp38nf33s2_c1217.html
6. **Harmonised pharmacopoeia text, Tablet friability** (PMDA copy). https://www.pmda.go.jp/files/000237659.pdf
