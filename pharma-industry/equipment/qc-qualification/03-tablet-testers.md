# Tablet and Capsule Testers: IQ, OQ and PQ Test Scripts

*Qualification file · 4 instruments · 36 test scripts · Written 31 Dec 2026*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Every instrument needs the 12 common IQ scripts first, and the 12 common software scripts if it has a computer. They are in the [master guide](00-iq-oq-pq-master-guide.md). This page adds the scripts that are special for each instrument.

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

### DIS: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-DIS-01 | **Bench and vibration** | Check level bench and no vibration from pumps, shakers or a centrifuge nearby. | Level, quiet |
| IQ-DIS-02 | **Vessels, paddles, baskets** | Record a number for each vessel, shaft, paddle and basket. Check for scratches, rust and bent mesh. Check size certificates. | All parts numbered, certificates filed |
| IQ-DIS-03 | **Bath and heater** | Fill the bath, check for leaks, circulation and water cleaner. | No leak |

### DIS: operation (OQ)

#### OQ-DIS-01: Shaft wobble

| | |
|---|---|
| **Why** | A wobbling shaft stirs harder. |
| **You need** | Dial gauge |
| **Steps** | 1. Hold the gauge against the shaft about 20 mm above the paddle or basket.<br>2. Turn slowly and read the total movement. |
| **Accept if** | 1.0 mm or less [1] |
| **Record** | Six values |

#### OQ-DIS-02: Shaft and vessel verticality

| | |
|---|---|
| **Why** | Leaning parts change the flow. |
| **You need** | Digital level |
| **Steps** | 1. Measure each shaft and vessel in two directions at 90°. |
| **Accept if** | Shaft 0.5° or less, vessel 1.0° or less [1] |
| **Record** | Table |

#### OQ-DIS-03: Vessel centring

| | |
|---|---|
| **Why** | The shaft must be in the middle. |
| **You need** | Centring tool |
| **Steps** | 1. Measure the distance between shaft and vessel axis at the top and lower down. |
| **Accept if** | 1.0 mm or less [1] |
| **Record** | Table |

#### OQ-DIS-04: Basket or paddle depth

| | |
|---|---|
| **Why** | The height changes the result strongly. |
| **You need** | 25 mm depth gauge |
| **Steps** | 1. Lower the shaft on the gauge at the vessel bottom. |
| **Accept if** | 25 ± 2 mm [1] |
| **Record** | Six values |

#### OQ-DIS-05: Rotation speed

| | |
|---|---|
| **Why** | Faster stirring dissolves faster. |
| **You need** | Calibrated tachometer |
| **Steps** | 1. Measure each shaft at 50 and 100 rpm. |
| **Accept if** | Within 2 rpm [1] (4 % is the pharmacopoeia limit) |
| **Record** | Table |

#### OQ-DIS-06: Vessel temperature

| | |
|---|---|
| **Why** | The test imitates the body. |
| **You need** | Calibrated thermometer |
| **Steps** | 1. Fill all vessels with 900 mL.<br>2. Measure each at the start and at the end of the longest test. |
| **Accept if** | 37 ± 0.5 °C, all vessels alike within 0.5 °C [1] |
| **Record** | Table |

#### OQ-DIS-07: Timer and sampler

| | |
|---|---|
| **Why** | Late samples give high results. |
| **You need** | Stopwatch, balance |
| **Steps** | 1. Check three sampling times.<br>2. Weigh the drawn volume six times. |
| **Accept if** | Time within 2 %; volume within the maker's limit (typical) |
| **Record** | Table |

### DIS: performance (PQ)

#### PQ-DIS-01: Performance verification test, Apparatus 2 (paddle)

| | |
|---|---|
| **Why** | Tests the complete system, the medium and the analyst. |
| **You need** | USP Prednisone tablets and their certificate; degassed water; UV-Vis |
| **Steps** | 1. Run six tablets as the certificate says.<br>2. Do a second run (or use the two-stage plan).<br>3. Calculate geometric mean and %CV with the USP tool. |
| **Accept if** | Both within the limits printed on the lot certificate [2] |
| **Record** | Raw data and tool report |

#### PQ-DIS-02: Performance verification test, Apparatus 1 (basket)

| | |
|---|---|
| **Why** | Only if baskets are used. |
| **You need** | Same tablets |
| **Steps** | 1. Same steps with baskets. |
| **Accept if** | As on the certificate [2] |
| **Record** | Raw data |

#### PQ-DIS-03: Your product

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Batch with known profile |
| **Steps** | 1. Two analysts test the batch. |
| **Accept if** | Mean within 5 to 10 % at each time (typical) |
| **Record** | Profiles |

### DIS: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-DIS-01 | Bench and vibration | | | | |
| IQ-DIS-02 | Vessels, paddles, baskets | | | | |
| IQ-DIS-03 | Bath and heater | | | | |
| OQ-DIS-01 | Shaft wobble | | | | |
| OQ-DIS-02 | Shaft and vessel verticality | | | | |
| OQ-DIS-03 | Vessel centring | | | | |
| OQ-DIS-04 | Basket or paddle depth | | | | |
| OQ-DIS-05 | Rotation speed | | | | |
| OQ-DIS-06 | Vessel temperature | | | | |
| OQ-DIS-07 | Timer and sampler | | | | |
| PQ-DIS-01 | Performance verification test, Apparatus 2 (paddle) | | | | |
| PQ-DIS-02 | Performance verification test, Apparatus 1 (basket) | | | | |
| PQ-DIS-03 | Your product | | | | |

**When to repeat.** USP recommends the PVT every six months [2]. Repeat mechanical checks after moving or repair.

---

## 15. Disintegration tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#62-disintegration-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pharmacopoeia fixes stroke rate, stroke length, temperature and the size of tubes and mesh. The OQ simply measures all of them.

### DT: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-DT-01 | **Basket parts** | Measure tubes, discs and mesh opening with a calliper or gauge. | Mesh 1.8 to 2.2 mm [3] [4] |
| IQ-DT-02 | **Bath** | Fill, check for leaks, check circulation. | No leak |

### DT: operation (OQ)

#### OQ-DT-01: Strokes per minute

| | |
|---|---|
| **Why** | Faster movement breaks tablets earlier. |
| **You need** | Stopwatch |
| **Steps** | 1. Count the strokes for three minutes at each station.<br>2. Divide by three. |
| **Accept if** | 29 to 32 per minute [4] |
| **Record** | Counts |

#### OQ-DT-02: Stroke length

| | |
|---|---|
| **Why** | A short stroke is too gentle. |
| **You need** | Ruler or height gauge |
| **Steps** | 1. Measure the highest and lowest point of the basket. |
| **Accept if** | 53 to 57 mm [4] |
| **Record** | Values |

#### OQ-DT-03: Lowest and highest position

| | |
|---|---|
| **Why** | Tablets must stay under the liquid. |
| **You need** | Ruler |
| **Steps** | 1. Check that the mesh stays at least 15 mm below the surface at the top and at least 25 mm above the bottom. |
| **Accept if** | At least 15 mm and 25 mm [4] |
| **Record** | Values |

#### OQ-DT-04: Temperature

| | |
|---|---|
| **Why** | The test imitates the body. |
| **You need** | Calibrated thermometer |
| **Steps** | 1. Measure each beaker at the start and after 60 minutes. |
| **Accept if** | 37 ± 2 °C [4] |
| **Record** | Table |

#### OQ-DT-05: Timer and automatic stop

| | |
|---|---|
| **Why** | The end time is the result. |
| **You need** | Stopwatch |
| **Steps** | 1. Run 5 and 30 minutes. |
| **Accept if** | Within 1 to 2 seconds per 5 minutes; basket lifts at the end (typical) |
| **Record** | Times |

### DT: performance (PQ)

#### PQ-DT-01: Known tablets

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Batch that passes, and slow tablets if you have them |
| **Steps** | 1. Test six tablets of each on every station. |
| **Accept if** | Same decision as the reference result |
| **Record** | Times |

### DT: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-DT-01 | Basket parts | | | | |
| IQ-DT-02 | Bath | | | | |
| OQ-DT-01 | Strokes per minute | | | | |
| OQ-DT-02 | Stroke length | | | | |
| OQ-DT-03 | Lowest and highest position | | | | |
| OQ-DT-04 | Temperature | | | | |
| OQ-DT-05 | Timer and automatic stop | | | | |
| PQ-DT-01 | Known tablets | | | | |

**When to repeat.** Once a year; temperature is recorded in every test.

---

## 16. Tablet hardness tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#63-tablet-hardness-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

The load cell is checked with weights or a reference load cell. Weights are in kilograms, but the result is in newtons: 1 kg pulls with about 9.81 N.

### HARD: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-HARD-01 | **Jaws** | Check that jaws are clean, flat and parallel, with a feeler gauge or light gap. | Parallel [5] |
| IQ-HARD-02 | **Settings** | Record unit (N), test mode (constant speed or constant force) and its value. | 20 N per second or less, or 3.5 mm per second or less [5] |

### HARD: operation (OQ)

#### OQ-HARD-01: Force accuracy (static)

| | |
|---|---|
| **Why** | The force is the result. |
| **You need** | Certified weights from 1 to 30 kg, or a reference load cell |
| **Steps** | 1. Set zero.<br>2. Put on at least three weights that cover your range.<br>3. Read each, going up and down. |
| **Accept if** | Within 0.25 kg over 1 to 30 kg [3]; at least three points [5] |
| **Record** | Table |

#### OQ-HARD-02: Force resolution

| | |
|---|---|
| **Why** | Small differences must be visible. |
| **You need** | None |
| **Steps** | 1. Check the display step. |
| **Accept if** | 1 N or finer [5] |
| **Record** | Display |

#### OQ-HARD-03: Jaw speed

| | |
|---|---|
| **Why** | A faster jaw gives a higher force. |
| **You need** | Stopwatch and calliper |
| **Steps** | 1. Measure the time for a known way. |
| **Accept if** | Within the maker's limit (typical) |
| **Record** | Calculation |

#### OQ-HARD-04: Diameter and thickness

| | |
|---|---|
| **Why** | Many testers measure the size too. |
| **You need** | Gauge blocks, for example 5, 10 and 20 mm |
| **Steps** | 1. Measure each block five times. |
| **Accept if** | Within 0.05 to 0.1 mm (typical) |
| **Record** | Table |

#### OQ-HARD-05: Repeatability

| | |
|---|---|
| **Why** | The same force must give the same number. |
| **You need** | One weight or spring standard |
| **Steps** | 1. Measure ten times. |
| **Accept if** | RSD 1 % or less (typical) |
| **Record** | Readings |

### HARD: performance (PQ)

#### PQ-HARD-01: Comparison on real tablets

| | |
|---|---|
| **Why** | Tablets break, so no tablet can be tested twice. |
| **You need** | One batch, a second qualified tester |
| **Steps** | 1. Break ten tablets on each tester.<br>2. Compare the means. |
| **Accept if** | Difference 10 % or less (typical) |
| **Record** | Results |

### HARD: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-HARD-01 | Jaws | | | | |
| IQ-HARD-02 | Settings | | | | |
| OQ-HARD-01 | Force accuracy (static) | | | | |
| OQ-HARD-02 | Force resolution | | | | |
| OQ-HARD-03 | Jaw speed | | | | |
| OQ-HARD-04 | Diameter and thickness | | | | |
| OQ-HARD-05 | Repeatability | | | | |
| PQ-HARD-01 | Comparison on real tablets | | | | |

**When to repeat.** Once or twice a year; weight check monthly.

---

## 17. Friability tester

[Picture, video and explanation](../qc-equipment-visual-guide.md#64-friability-tester) · Instrument group B ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Drum size, speed and number of turns are fixed by the pharmacopoeia. A calibrated balance is needed as well.

### FRI: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-FRI-01 | **Drum dimensions** | Measure inner diameter (283 to 291 mm), depth (36 to 40 mm) and arm radius. | As in the pharmacopoeia [6] |
| IQ-FRI-02 | **Surface** | Check that the drum is clear, smooth and free of static dust. | No scratch, no crack |

### FRI: operation (OQ)

#### OQ-FRI-01: Rotation speed

| | |
|---|---|
| **Why** | Speed controls how the tablets fall. |
| **You need** | Stopwatch or tachometer |
| **Steps** | 1. Count the turns for four minutes. |
| **Accept if** | 25 ± 1 rpm [6] [3] |
| **Record** | Count |

#### OQ-FRI-02: Turn counter

| | |
|---|---|
| **Why** | 100 turns is the test. |
| **You need** | None |
| **Steps** | 1. Set 100 turns and count. |
| **Accept if** | Exactly 100, stops by itself (4 minutes) [3] |
| **Record** | Count |

#### OQ-FRI-03: Drop height and level

| | |
|---|---|
| **Why** | A tilted tester changes the fall. |
| **You need** | Level, ruler |
| **Steps** | 1. Check the level.<br>2. Check that tablets fall from the arm on every turn. |
| **Accept if** | Level; free fall on each turn (typical) |
| **Record** | Observation |

#### OQ-FRI-04: Two drums alike

| | |
|---|---|
| **Why** | Many testers have two drums. |
| **You need** | Same batch |
| **Steps** | 1. Run half of the sample in each drum. |
| **Accept if** | Difference 0.1 to 0.2 % or less (typical) |
| **Record** | Results |

### FRI: performance (PQ)

#### PQ-FRI-01: Known tablets

| | |
|---|---|
| **Why** | Shows normal use. |
| **You need** | Batch with low friability; about 6.5 g, or ten tablets if one weighs more than 650 mg [6] |
| **Steps** | 1. Dust, weigh, 100 turns, dust, weigh.<br>2. Repeat with a second analyst. |
| **Accept if** | 1.0 % or less, no broken tablet; both analysts agree [6] |
| **Record** | Weights |

### FRI: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-FRI-01 | Drum dimensions | | | | |
| IQ-FRI-02 | Surface | | | | |
| OQ-FRI-01 | Rotation speed | | | | |
| OQ-FRI-02 | Turn counter | | | | |
| OQ-FRI-03 | Drop height and level | | | | |
| OQ-FRI-04 | Two drums alike | | | | |
| PQ-FRI-01 | Known tablets | | | | |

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
