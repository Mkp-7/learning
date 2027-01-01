# FT-IR spectrometer with ATR: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The instrument compares band positions with a reference spectrum. So wave number accuracy matters most. A polystyrene film is the standard for almost every test.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-FTIR-1 and OQ-FTIR-2 |
| PQ | none | PQ-FTIR-1 |

## FTIR: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **ATR accessory:** Record crystal type (diamond, zinc selenide, germanium). Look at the crystal with a magnifier. | No scratch, clamp moves freely |
| IQ-5 | **Dry air:** Check desiccant colour, purge gas or humidity indicator. | Dry |
| IQ-8 | **Spectral library:** Record name and version of the library and who may change it. | Locked for analysts |

## FTIR: own scripts

### OQ-FTIR-1: Wave number and resolution verification

**Objective:** To verify that bands appear at the right place and close bands stay separate.

**Prerequisites:** Certified polystyrene film. Instrument warm, fresh background.

**Procedure:**

1. Scan the film three to six times.
2. **Accuracy:** read the bands at 906.6, 1028.3, 1154.5, 1583.0, 1601.2, 2849.5 and 3060.0 cm⁻¹.
3. **Repeatability:** compare the positions between the scans.
4. **Resolution:** calculate the absorbance difference between 2870 and 2849.5 cm⁻¹, and between 1589 and 1583 cm⁻¹.

**Acceptance criteria:**

- Accuracy: each within 1.0 cm⁻¹ [1]. Check the wider limits of your pharmacopoeia for ATR
- Repeatability: often within 1 cm⁻¹ (typical)
- Resolution: more than 0.33 and more than 0.08 [1]

### OQ-FTIR-2: Signal and ATR contact verification

**Objective:** To verify energy, stability and a repeatable sample contact.

**Prerequisites:** Clean, empty ATR accessory; powder standard.

**Procedure:**

1. **Signal to noise:** take two backgrounds one after the other and divide them (100 % line).
2. **Stability:** record 100 % lines over the time in the protocol.
3. **Contact force:** press the powder with the normal setting, scan, clean and repeat three times.

**Acceptance criteria:**

- Signal to noise: limit for the accessory, for example more than 8,500 to 1 for a diamond ATR [1]
- Stability: change of less than 1 % [1]
- Contact: band height similar each time, for example within 10 % (typical)

### PQ-FTIR-1: Identification of known materials

**Objective:** To show that the right material is accepted and a wrong one is rejected.

**Prerequisites:** OQ passed. Reference standards of three to five materials you use, and one similar but wrong material.

**Procedure:**

1. Scan each material with the routine method and search the library.
2. Scan the wrong material against the right reference.

**Acceptance criteria:**

- Correct name is first in the list; match value above your limit, often 0.95 (typical)
- The wrong material is rejected

**When to repeat.** Once a year. A polystyrene check is often done daily or weekly.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| ATR | Attenuated Total Reflectance |
| FTIR, FT-IR | Fourier Transform Infrared |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, Standard equipment qualification plan for FT-IR.** https://www.agilent.com/cs/library/service/public/Standard_EQP_IR.pdf
