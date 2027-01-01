# Endotoxin reader (LAL test): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

Reader, incubator and software are one system. The maker sells a test plate with certified filters for the OQ.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-LAL-1 and OQ-LAL-2 |
| PQ | none | PQ-LAL-1 |

## LAL: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Reader and computer:** Record serial numbers, software version and filter wavelengths (405 nm). | As ordered [1] |
| IQ-7 | **Test plate:** Check the certificate of the absorbance test plate. | In date |
| IQ-8 | **Method files:** Check template, onset colour value, reading interval and who may change them. | Locked for analysts |
| OQ-1 | **Self test:** start the built-in test of lamp, filters and electronics | Pass [2] |

## LAL: own scripts

### OQ-LAL-1: Optical performance verification

**Objective:** To verify that every well is read at the right place with the right absorbance.

**Prerequisites:** Certified absorbance test plate; yellow or blue dye in rising strength.

**Procedure:**

1. **Alignment:** run the plate position test.
2. **Accuracy and repeatability:** read the test plate several times and compare with the certificate.
3. **Liquid test:** fill a plate with the dye as in the manual, read it and let the software calculate linearity and repeatability.

**Acceptance criteria:**

- Alignment: pass [2]
- Accuracy: within the plate certificate and the maker's limits [2], often 0.010 A plus 1 % (typical)
- Liquid test: within the maker's limits [2]

### OQ-LAL-2: Chamber temperature and timer verification

**Objective:** To verify the two conditions that control the enzyme reaction.

**Prerequisites:** Calibrated thin probes or a sensor plate, stopwatch.

**Procedure:**

1. Fill wells with water and measure centre and corners for 60 minutes at 37 °C.
2. Compare the timer with the stopwatch over 30 minutes.

**Acceptance criteria:**

- 37 ± 1 °C in all wells [3]
- Timer: within 1 % (typical)

### PQ-LAL-1: Standard curve and product recovery

**Objective:** To show that reader, reagent, analyst and product work together.

**Prerequisites:** OQ passed. LAL reagent, endotoxin standard, endotoxin-free water, three product batches.

**Procedure:**

1. Each analyst prepares a full standard curve alone: at least three levels, three wells each.
2. Test the diluted product with and without added endotoxin and calculate the recovery.

**Acceptance criteria:**

- Correlation |r| 0.980 or more; blank below the lowest standard [3]
- Recovery 50 to 200 % [3]

**When to repeat.** Service and OQ at least once a year [4]. A standard curve is run with every test or as your procedure allows.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| LAL | Limulus Amebocyte Lysate |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Lonza, What the PyroTec Pro IOPQ contains.** https://knowledge.lonza.com/faq?id=1419
2. **BioTek, Synergy H1 user manual** (system test, absorbance plate test, liquid tests, IQ/OQ/PQ package). https://cqls.oregonstate.edu/sites/cqls.oregonstate.edu/files/synergy_h1_user_manual_sd-xb000426.pdf
3. **Harmonised pharmacopoeia text, Bacterial endotoxins** (PMDA copy). https://www.pmda.go.jp/files/000280573.pdf
4. **Molecular Devices, GxP assessments of microplate readers** (service at least once a year, user is responsible for PQ). https://www.moleculardevices.com/sites/default/files/en/assets/white-paper/br/gxp-regulated-industry-assessments-of-microplate-readers.pdf
