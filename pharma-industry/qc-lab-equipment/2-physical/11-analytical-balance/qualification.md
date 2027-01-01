# Analytical balance: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

Almost every other result starts on the balance. The pharmacopoeia asks for two things: it must repeat well, and it must be accurate.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-BAL-1 |
| PQ | none | PQ-BAL-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## BAL: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Level and warm-up:** Set the bubble in the centre. Leave the balance switched on for the stated time, often overnight. | Level, warm |
| IQ-5 | **Table and room:** Check stone table, no vibration, no draught, no direct sun, steady temperature. | As in the manual |
| IQ-7 | **Weights:** Check the class and certificates of the test weights. | In date, class fits the balance |
| OQ-1 | **Internal adjustment:** start the built-in adjustment | Finishes without error |

## BAL: own scripts

### OQ-BAL-1: Weighing performance verification

**Objective:** To verify that the balance repeats well and shows the true weight, over its range and over the whole pan.

**Prerequisites:** Certified weights. Balance level, warm and adjusted.

**Procedure:**

1. **Repeatability:** weigh one weight ten times, set to zero in between, and calculate the standard deviation s. If s is below 0.41 d, use 0.41 d (d = the smallest step on the display).
2. **Accuracy:** weigh a certified weight between 5 and 100 % of the capacity.
3. **Linearity and sensitivity:** weigh 25, 50, 75 and 100 % of the capacity, going up and down.
4. **Eccentricity:** put a weight of about one third of the capacity in the centre, then on four corners.

**Acceptance criteria:**

- Repeatability: 2 × s ÷ the smallest net weight you use is 0.10 % or less [1]
- Accuracy: within 0.10 % [1]
- Sensitivity near the capacity: 0.05 % or less [1]; linearity 0.05 % or the maker's limit (typical)
- Eccentricity: each corner within 0.05 % of the centre (typical)

### PQ-BAL-1: Minimum weight and routine check

**Objective:** To show that the balance is good enough for your smallest weighing, on its real bench.

**Prerequisites:** OQ passed. Your weighing boat, small weights, daily check weights.

**Procedure:**

1. Repeat the repeatability test on the normal bench with the boat.
2. Calculate minimum weight = 2000 × s and multiply by a safety factor, for example 2 [1].
3. Do the daily check for two weeks and plot the values.

**Acceptance criteria:**

- Minimum weight is below the smallest amount you weigh
- All daily checks within the limits

**When to repeat.** Calibration by a service once or twice a year; daily or weekly check with weights.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **USP, Balances and weighing on an analytical balance, frequently asked questions** (chapter <41>, chapter <1251>). https://www.usp.org/frequently-asked-questions/balances-and-weighing-analytical-balance
