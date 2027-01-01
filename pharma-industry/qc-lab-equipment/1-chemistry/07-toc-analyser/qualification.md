# TOC analyser: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The analyser must find every kind of organic carbon. So it is tested with one compound that is easy and one that is hard to oxidise.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-TOC-1 and OQ-TOC-2 |
| PQ | none | PQ-TOC-1 |

## TOC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Reagents:** Check acid and oxidiser cartridges, lamp hours and membrane or resin. | In date, recorded |
| IQ-5 | **Water and waste lines:** Check sample line material, waste line, and vial or online connection. | As in the manual |
| IQ-8 | **Data output:** Check date, time, units (ppb or mg/L) and printer or network link. | Correct |

## TOC: own scripts

### OQ-TOC-1: Accuracy, precision and linearity verification

**Objective:** To verify that known amounts of carbon are found over the working range.

**Prerequisites:** Reagent water with 0.10 mg/L carbon or less; certified standards, for example 250, 500, 750 and 1000 ppb.

**Procedure:**

1. **Blank:** measure the reagent water until the values are steady.
2. **Accuracy and precision:** measure the 500 ppb standard at least three times and subtract the blank.
3. **Linearity:** measure each level and draw the line.

**Acceptance criteria:**

- Blank: steady and within the protocol limit (typical)
- Accuracy: within the maker's limit, often 5 to 10 % (typical)
- Precision: RSD 3 % or less [1]
- Linearity: r² 0.99 or more (typical)

### OQ-TOC-2: Inorganic carbon and conductivity verification

**Objective:** To verify that carbonate is not counted as organic carbon, and that the built-in conductivity sensor is right.

**Prerequisites:** Sodium bicarbonate solution with a known amount, certified conductivity standard.

**Procedure:**

1. Measure the bicarbonate solution and read the organic carbon result.
2. If the conductivity value is used, measure the standard at 25 °C.

**Acceptance criteria:**

- Organic carbon result stays close to the blank (typical)
- Conductivity: within the maker's limit, often 2 % (typical)

### PQ-TOC-1: System suitability and real water points

**Objective:** To show that the analyser passes the pharmacopoeia test and works for your water system.

**Prerequisites:** OQ passed. Reagent water (rw), sucrose (rs) and 1,4-benzoquinone (rss), both at 0.50 mg/L carbon [2].

**Procedure:**

1. Measure the three solutions and calculate the response efficiency = 100 × (rss − rw) / (rs − rw).
2. Collect samples from the water loop on several days with the normal procedure.
3. Compare with a second qualified analyser or an outside laboratory.

**Acceptance criteria:**

- Response efficiency 85 to 115 % [3]
- Water below 0.50 mg/L [2]; both analysers agree within the protocol limit

**When to repeat.** Once a year. System suitability is repeated at the interval in your procedure, often monthly or before use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| ppb, ppm | Parts Per Billion, Parts Per Million |
| PQ | Performance Qualification |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| TOC | Total Organic Carbon |

## Sources

Read on 30 and 31 Dec 2026.

1. **GE Sievers 900 manual, page 151** (relative standard deviation of 3 % or less for each standard). https://manualslib.com/manual/1461675/Ge-Sievers-900-Series.html?page=151
2. **Lab Manager, USP <643> and pharmaceutical water** (limit and suitability solutions). https://www.labmanager.com/usp-643-and-pharmaceutical-water-using-toc-for-purified-water-and-wfi-36132
3. **ERA, TOC accuracy, calibration, system suitability and verification essentials.** https://info.eraqc.com/hubfs/2026/pdf/TOC-Accuracy-Calibration-System-Suitability-Verification-Essentials.pdf?hsLang=en
