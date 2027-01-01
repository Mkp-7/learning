# Tablet hardness tester: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The load cell is checked with weights or a reference load cell. Weights are in kilograms, but the result is in newtons: 1 kg pulls with about 9.81 N.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-HARD-1 and OQ-HARD-2 |
| PQ | none | PQ-HARD-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## HARD: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Jaws:** Check that jaws are clean, flat and parallel, with a feeler gauge or light gap. | Parallel [1] |
| IQ-4 | **Settings:** Record unit (N), test mode (constant speed or constant force) and its value. | 20 N per second or less, or 3.5 mm per second or less [1] |

## HARD: own scripts

### OQ-HARD-1: Force verification

**Objective:** To verify that the load cell shows the true force.

**Prerequisites:** Certified weights from 1 to 30 kg, or a reference load cell.

**Procedure:**

1. Set zero and check that the display step is 1 N or finer.
2. Put on at least three weights that cover your range and read each, going up and down.
3. Measure one weight ten times.

**Acceptance criteria:**

- Within 0.25 kg over 1 to 30 kg [2]; at least three points and 1 N resolution [1]
- RSD of ten readings 1 % or less (typical)

### OQ-HARD-2: Jaw speed and size measurement verification

**Objective:** To verify the jaw speed and, if fitted, the thickness and diameter gauge.

**Prerequisites:** Stopwatch, calliper, gauge blocks, for example 5, 10 and 20 mm.

**Procedure:**

1. Time the jaw over a known distance.
2. Measure each gauge block five times.

**Acceptance criteria:**

- Speed: within the maker's limit (typical)
- Size: within 0.05 to 0.1 mm (typical)

### PQ-HARD-1: Comparison on real tablets

**Objective:** To show that the tester agrees with another qualified tester. A tablet breaks, so the means are compared.

**Prerequisites:** OQ passed. One batch, a second qualified tester.

**Procedure:**

1. Break ten tablets on each tester and compare the means.

**Acceptance criteria:**

- Difference 10 % or less (typical)

**When to repeat.** Once or twice a year; weight check monthly.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |

## Sources

Read on 30 and 31 Dec 2026.

1. **USP <1217> Tablet breaking force** (older official text, copy). https://www.drugfuture.com/Pharmacopoeia/usp38/data/v38332/usp38nf33s2_c1217.html
2. **Qualification of laboratory equipments** (slides: hardness, friability and disintegration testers). https://www.slideshare.net/VaishaliDandge/qualification-of-laboratory-equipments-249516111
