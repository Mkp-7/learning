# Freezing point osmometer: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperature sensor must see differences of a thousandth of a degree. So the tests use standards below, at and above the value of blood.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-OSM-1 |
| PQ | none | PQ-OSM-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## OSM: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-5 | **Place and parts:** Check level bench, no draught, probe straight and clean, sample tubes or tips of the right type. | As in the manual |
| IQ-7 | **Standards:** Check certificates of 50, 290 and 850 mOsm/kg standards. | In date, traceable |

## OSM: own scripts

### OQ-OSM-1: Calibration, accuracy and precision verification

**Objective:** To verify correct and repeatable results below, at and above the value of blood.

**Prerequisites:** Certified standards: 50, 290 and 850 mOsm/kg; also 100, 500 and 1000 for linearity.

**Procedure:**

1. Calibrate with the 50 and 850 standards. Watch that each sample freezes on the trigger and not before.
2. **Accuracy:** measure 50 and 850 five times each, and the 290 reference.
3. **Precision:** measure ten fresh portions of 290.
4. **Linearity (if products are far from 290):** measure all levels and draw the line.

**Acceptance criteria:**

- 290 reference: within 2 mOsm/kg [1]
- 50 and 850: within the maker's limits, for example 2 mOsm/kg at 50 and about 1 % at 850 (typical) [1]
- Precision: standard deviation 2 mOsm/kg or less (typical)
- Linearity: r² 0.999 or more (typical)

### PQ-OSM-1: Measurement of your products

**Objective:** To show that thick or protein-rich samples also give steady results.

**Prerequisites:** OQ passed. Two or three products and a placebo.

**Procedure:**

1. Two analysts measure each sample three times.

**Acceptance criteria:**

- Range within 3 to 5 mOsm/kg (typical)

**When to repeat.** Once a year. The 290 reference is measured on every day of use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| mOsm/kg | Milliosmole per Kilogram |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| r, r² | Correlation Coefficient, Coefficient of Determination |

## Sources

Read on 30 and 31 Dec 2026.

1. **Advanced Instruments, OSMO1 procedure** (teaching copy; 50, 290 and 850 mOsm/kg checks). https://ltac.medtraining.org/ltac/docs/custom/154/92559_Advanced%20Instruments%20OSMO1-Troy.pdf
