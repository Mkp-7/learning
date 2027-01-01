# Dissolution tester: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

There are two ways to prove it works. Mechanical qualification measures every distance, angle and speed. The performance verification test (PVT) uses USP tablets with a known result. Many labs do both.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-DIS-1 and OQ-DIS-2 |
| PQ | none | PQ-DIS-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## DIS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Vessels, paddles, baskets:** Record a number for each vessel, shaft, paddle and basket. Check for scratches, rust and bent mesh. Check size certificates. | All parts numbered, certificates filed |
| IQ-4 | **Bath and heater:** Fill the bath, check for leaks, circulation and water cleaner. | No leak |
| IQ-5 | **Bench and vibration:** Check level bench and no vibration from pumps, shakers or a centrifuge nearby. | Level, quiet |

## DIS: own scripts

### OQ-DIS-1: Mechanical calibration verification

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

### OQ-DIS-2: Temperature, timer and sampler verification

**Objective:** To verify the conditions of the test run.

**Prerequisites:** Calibrated thermometer, stopwatch, balance. Vessels filled with 900 mL.

**Procedure:**

1. Measure every vessel at the start and at the end of the longest test.
2. Check three sampling times with the stopwatch.
3. Weigh the drawn volume six times (automatic sampler only).

**Acceptance criteria:**

- 37 ± 0.5 °C, all vessels alike within 0.5 °C [1]
- Time within 2 %; volume within the maker's limit (typical)

### PQ-DIS-1: Performance verification test (PVT)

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

## Full forms used on this page

| Short | Full form |
|---|---|
| CV, %CV | Coefficient of Variation (the same as RSD) |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| PVT | Performance Verification Test |
| rpm | Revolutions Per Minute |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, Dissolution mechanical qualification.** https://www.agilent.com/Library/service/Public/DissolutionMQ.pdf
2. **USP, Dissolution performance verification test (PVT).** https://www.usp.org/node/11391
