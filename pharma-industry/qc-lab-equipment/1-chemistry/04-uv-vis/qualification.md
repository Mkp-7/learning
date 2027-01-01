# UV-Vis spectrophotometer: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

Two things must be right: the wavelength and the absorbance. All tests use certified reference materials, sealed cells or filters with a certificate.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-UV-1 to OQ-UV-3 |
| PQ | none | PQ-UV-1 |

## UV: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Cell holder and lamp:** Record lamp type and hours. Check that the cell holder is clean and holds the cell without play. | Recorded, no play |
| IQ-5 | **Place:** Level bench, no direct sun, no vibration, no draught. | As in the manual |
| IQ-7 | **Reference materials:** Check certificates of the holmium, dichromate and stray light cells. | In date, traceable |

## UV: own scripts

### OQ-UV-1: Wavelength and resolution verification

**Objective:** To verify that the wavelength scale is right and close peaks are separated.

**Prerequisites:** Certified holmium oxide cell; 0.02 % toluene in hexane. Lamps warm.

**Procedure:**

1. **Wavelength:** scan the holmium cell from 240 to 650 nm six times and compare the peaks, for example 241, 287, 361, 451 and 537 nm, with the certificate.
2. **Resolution:** scan toluene from 260 to 280 nm and divide the maximum near 269 nm by the minimum near 266 nm.

**Acceptance criteria:**

- Wavelength: within 1 to 2 nm depending on range and model, standard deviation 0.5 nm or less [1]
- Resolution: ratio 1.6 or more, or as the method requires [1]

### OQ-UV-2: Photometric performance verification

**Objective:** To verify that the absorbance is true, repeatable and linear.

**Prerequisites:** Certified potassium dichromate cells in rising strength or neutral glass filters, blank cell.

**Procedure:**

1. **Accuracy:** zero with the blank, then measure each cell at 235, 257, 313 and 350 nm.
2. **Precision:** measure one cell six times without moving it, then six times taking it out.
3. **Linearity:** draw absorbance against concentration for the set of cells.

**Acceptance criteria:**

- Accuracy: within 0.010 A or 1.0 %, whichever is larger; glass filters within 0.008 A [1]
- Precision: standard deviation 0.005 A or less, or 0.5 % [1]
- Linearity: r² 0.999 or more [1]

### OQ-UV-3: Stray light and baseline verification

**Objective:** To verify that unwanted light and baseline noise do not change the result.

**Prerequisites:** 1.2 % potassium chloride (198 nm), sodium iodide (220 nm), sodium nitrite (340 nm), each with its blank.

**Procedure:**

1. **Stray light:** measure each solution against its blank at its wavelength.
2. **Baseline:** with the cell compartment empty, record the full range, then follow one wavelength for one hour.

**Acceptance criteria:**

- Stray light: absorbance 2.0 or more in the classic method (typical); 0.7 or more in the two-cell ratio method [1]
- Baseline: flat within about ±0.001 A; noise and drift within the maker's limit [1]

### PQ-UV-1: Assay of a known solution

**Objective:** To show that instrument, cuvettes and analyst together give the right result.

**Prerequisites:** OQ passed. Reference standard and your method.

**Procedure:**

1. Prepare the standard twice, independently.
2. Measure both and compare the response factors.
3. Repeat on another day with a second analyst.

**Acceptance criteria:**

- Agreement within 2.0 % (typical)

**When to repeat.** Once or twice a year, and after a lamp change (wavelength and noise only).

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, Standard equipment qualification plan for UV-Vis.** https://www.agilent.com/cs/library/service/public/Standard_EQP_UVVIS.pdf
