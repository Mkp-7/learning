# LC-MS (mass spectrometer): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

First qualify the LC part with the HPLC scripts. The scripts here test only the mass spectrometer.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-LCMS-1 and OQ-LCMS-2 |
| PQ | none | PQ-LCMS-1 |

## LCMS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Vacuum system:** Record pump serial numbers, oil level and vent line. Pump down overnight. | Vacuum reaches the maker's value |
| IQ-5 | **Room and services:** Check nitrogen supply and pressure, collision gas, exhaust line, power line, floor load and room temperature. | As in the site preparation guide |
| IQ-8 | **Software and tune files:** Record versions of the acquisition and evaluation software and save the first tune report. | Versions recorded, tune report filed |
| OQ-1 | **Source and gas interlocks:** open the source while running; close the gas supply for a short time | High voltage switches off; alarm appears (typical) |

## LCMS: own scripts

### OQ-LCMS-1: Mass calibration, accuracy and resolution verification

**Objective:** To verify that the instrument finds the right mass and separates close masses.

**Prerequisites:** Maker's tuning mix, compound with a known exact mass, stable vacuum.

**Procedure:**

1. Run the automatic tune in positive and negative mode and print the report.
2. Measure the known compound and compare the measured with the true mass.
3. Measure the peak width at half height for a low, middle and high mass.

**Acceptance criteria:**

- Tune passes, all calibration masses found (typical)
- Mass accuracy: single and triple quadrupole within 0.2 m/z; TOF within 3 ppm; Q-TOF 0.5 m/z for the quadrupole and 3 ppm for the TOF [1]
- Peak widths within the maker's limit for the model (typical)

### OQ-LCMS-2: Sensitivity, precision and linearity verification

**Objective:** To verify that the system can measure small amounts again and again.

**Prerequisites:** Test compound named by the maker (for example reserpine), standards at several levels, blank.

**Procedure:**

1. **Sensitivity:** inject the named amount and calculate signal to noise.
2. **Precision:** inject six times and calculate the RSD of the area.
3. **Carryover:** inject the high standard, then a blank.
4. **Linearity:** inject each level and draw the line.

**Acceptance criteria:**

- Signal to noise: limit for the model, for example 100 or more for a TOF [1]
- Precision: RSD 10 % or less; Q-TOF 20 % or less [1]
- Carryover: 1.00 % or less [1]
- Linearity: r² 0.98 or more [1]

### PQ-LCMS-1: Identity test over a routine sequence

**Objective:** To show that your product is identified correctly and that the signal stays steady over a long run.

**Prerequisites:** OQ passed. Reference standard of your product, control sample, your own method.

**Procedure:**

1. Run the standard and compare the calculated molecular mass with the theoretical one.
2. Run a typical sequence with real samples.
3. Inject the control at the start, in the middle and at the end.

**Acceptance criteria:**

- Mass within the limit of the method, correct charge pattern (typical)
- Control stays within the method limit, for example 15 % (typical)

**When to repeat.** Once a year with the service. Mass calibration follows the maker's interval and is checked before use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| HPLC | High-Performance Liquid Chromatography |
| IQ | Installation Qualification |
| LC-MS | Liquid Chromatography-Mass Spectrometry |
| m/z | Mass-to-Charge Ratio |
| OQ | Operational Qualification |
| ppb, ppm | Parts Per Billion, Parts Per Million |
| PQ | Performance Qualification |
| Q-TOF | Quadrupole Time-Of-Flight |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| TOF | Time-Of-Flight |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, Standard equipment qualification plan for LC-MS.** https://www.agilent.com/cs/library/service/public/Standard_EQP_LCMS.pdf
