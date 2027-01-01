# Karl Fischer titrator: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The titrator is right when it finds the known amount of water in a certified standard. Room moisture is the main enemy.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-KF-1 and OQ-KF-2 |
| PQ | none | PQ-KF-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## KF: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Cell and electrodes:** Check glass cell, stirrer, generator electrode, double platinum electrode and drying tube. | Complete, tight, drying agent fresh |
| IQ-4 | **Reagent and safety:** Check reagent type, expiry date, waste bottle and extraction. | As in the manual |
| IQ-8 | **Balance and printer link:** Send a weight from the balance to the titrator. | Same value on both |

## KF: own scripts

### OQ-KF-1: Cell, burette and oven verification

**Objective:** To verify that the cell is dry and tight, and that the added volume and oven temperature are right.

**Prerequisites:** Fresh reagent, balance, water, calibrated thermometer.

**Procedure:**

1. **Drift:** start conditioning, wait until steady and record for ten minutes.
2. **Burette (volumetric type only):** dispense 10, 50 and 100 % of the volume into a weighed vessel and calculate the volume.
3. **Oven (only if fitted):** check the temperature at the setpoint used.

**Acceptance criteria:**

- Drift: low and steady, for a coulometer often 20 µg water per minute or less (typical)
- Burette: within 0.3 to 0.5 % at full volume (typical)
- Oven: within about 3 °C (typical)

### OQ-KF-2: Water recovery verification

**Objective:** To verify that the titrator finds the known amount of water.

**Prerequisites:** Certified water standard, for example 1.0 mg/g or 0.1 mg/g; gas-tight syringe; balance.

**Procedure:**

1. **Accuracy and precision:** weigh the syringe, inject, weigh again. Repeat at least five times and calculate recovery and RSD.
2. **Linearity:** measure five rising amounts and draw water found against water added.
3. If an oven is fitted, repeat the recovery test with an oven standard.

**Acceptance criteria:**

- Mean recovery 97.5 to 102.5 % [1]
- RSD 2 % or less for 1 mg water, wider for smaller amounts (typical)
- Slope 0.975 to 1.025 [1]

### PQ-KF-1: Water content of your product

**Objective:** To show that the method works with the real product.

**Prerequisites:** OQ passed. Product with a known water content.

**Procedure:**

1. Two analysts test the product on two days.
2. Add a known amount of water to one sample and calculate the recovery.

**Acceptance criteria:**

- Recovery 97.5 to 102.5 % [1]
- Difference between analysts within the protocol limit

**When to repeat.** Once a year. A water standard is measured daily or before each series.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| KF | Karl Fischer (a person's name, not an acronym) |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |

## Sources

Read on 30 and 31 Dec 2026.

1. **AZoM, Karl Fischer titration and Ph. Eur. 2.5.12** (recovery and slope limits). https://www.azom.com/article.aspx?ArticleID=24754
