# ICP-MS: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

It measures parts per billion, so the room, the acid and the tubes must be as clean as the instrument.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-ICPMS-1 and OQ-ICPMS-2 |
| PQ | none | PQ-ICPMS-1 |

## ICPMS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-5 | **Argon and exhaust:** Check argon purity and pressure, helium for the cell, exhaust flow above the torch. | As in the site guide |
| IQ-5 | **Cooling water:** Check chiller temperature, flow and pressure. | Within the maker's limits |
| IQ-5 | **Clean area:** Check air quality, acid grade and plastic ware. No glass for low levels. | As in the protocol |
| OQ-1 | **Plasma interlocks:** open the torch cover, stop the water or lower the argon, one at a time, as the manual allows | Plasma does not start, or goes off (typical) |
| OQ-1 | **Autosampler position:** move the needle to the corner positions and the rinse station | Needle enters the centre of each position [1] |

## ICPMS: own scripts

### OQ-ICPMS-1: Tune and mass calibration verification

**Objective:** To verify that each metal is read at its own mass and that false signals are low.

**Prerequisites:** Tuning solution with lithium, yttrium, cerium and thallium. Plasma on for 30 minutes.

**Procedure:**

1. Run the autotune.
2. Read peak width and mass position.
3. Read the CeO/Ce (oxide) and Ce²⁺/Ce (doubly charged) ratios.

**Acceptance criteria:**

- Peak width 0.65 to 0.80 amu, mass axis within 0.1 amu [1]
- Ratios within the maker's limits, often below 2 % and 3 % (typical)

### OQ-ICPMS-2: Sensitivity, background and stability verification

**Objective:** To verify a strong signal, a clean blank and steady readings.

**Prerequisites:** Tuning solution, for example 1 µg/L; clean dilute nitric acid.

**Procedure:**

1. **Sensitivity:** count lithium, yttrium and thallium.
2. **Background:** count the same masses in the acid blank.
3. **Stability:** measure the solution for 20 minutes and calculate the RSD.
4. **Precision:** measure the standard repeatedly from the autosampler.

**Acceptance criteria:**

- Sensitivity: above the maker's limit for the model [1]
- Background: for example 10 counts per second or less for lithium and yttrium, 30 or less for thallium [1]
- Stability: RSD 2.3 % or less, or 3.45 % or less, depending on the model [1]
- Precision: RSD 10 % or less [1]

### PQ-ICPMS-1: Elemental impurity test with your product

**Objective:** To show that the method finds the right amount of metal in the real product.

**Prerequisites:** OQ passed. Mixed standards at 0.5 and 1.5 times the limit, a second-source standard, product with known added metals.

**Procedure:**

1. Calibrate with the blank and standards, then measure the second-source standard.
2. Prepare three spiked product samples and calculate the recovery.
3. Measure the 1.5 times standard at the start and the end of the run.

**Acceptance criteria:**

- Second-source standard: within 20 % of the true value (typical)
- Recovery: 70 to 150 %, the range used in USP <233> (typical)
- Drift: 20 % or less (typical)

**When to repeat.** Once a year with the service. Tuning is checked every day of use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| amu | Atomic Mass Unit |
| ICP-MS | Inductively Coupled Plasma-Mass Spectrometry |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| USP | United States Pharmacopeia |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, ICP-MS operational qualification.** https://www.agilent.com/Library/service/Public/ICP%20Mass%20Spec%20Hardware_Operational%20Qual_Col2.pdf
