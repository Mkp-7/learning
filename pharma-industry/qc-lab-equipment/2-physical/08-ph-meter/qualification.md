# pH meter: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

A pH meter is simple, so most labs use one short protocol for IQ and OQ. The electrode is a wear part: it is checked with buffers at every use.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-PH-1 and OQ-PH-2 |
| PQ | none | PQ-PH-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## PH: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Parts:** Record meter, electrode and temperature probe with serial or lot numbers. Check the electrode for cracks and air bubbles. | Undamaged, recorded |
| IQ-4 | **Settings:** Check resolution, buffer list, date, time and automatic temperature compensation. | Resolution 0.01 pH or better [1] |
| IQ-7 | **Buffers:** Check at least four certified buffers, for example pH 2, 4, 7 and 10, and their expiry dates. | In date, traceable |

## PH: own scripts

### OQ-PH-1: Meter and temperature probe verification

**Objective:** To verify the meter and the temperature probe separately from the electrode.

**Prerequisites:** pH simulator (gives known millivolts), calibrated thermometer, water baths at two temperatures.

**Procedure:**

1. Connect the simulator and set 0 mV, +177.5 mV and −177.5 mV at 25 °C. Read the meter.
2. Put both temperature probes in the same bath and compare. Repeat in the second bath.

**Acceptance criteria:**

- Meter: pH 7.00, 4.00 and 10.00 within 0.02 (typical)
- Temperature: within 1 °C [1]

### OQ-PH-2: Electrode calibration and check buffer verification

**Objective:** To verify that the electrode is healthy and reads true.

**Prerequisites:** Certified buffers, one of them not used for the calibration.

**Procedure:**

1. Calibrate with two or three buffers and read slope and offset.
2. Measure the check buffer.
3. Measure the pH 7 buffer six times, rinse in between and note the time to a steady value.

**Acceptance criteria:**

- Slope 90 to 105 %, offset within 30 mV [1]
- Check buffer within 0.05 pH [1]
- Six readings within 0.05 pH, steady within about one minute (typical)

### PQ-PH-1: Measurement of real samples

**Objective:** To show that the meter works with your product.

**Prerequisites:** OQ passed. Product or buffer with a known pH.

**Procedure:**

1. Two analysts measure the sample three times each, following the SOP.

**Acceptance criteria:**

- Difference 0.1 pH or less (typical)

**When to repeat.** Calibration every day of use. Meter and temperature check once a year.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| pH | Usually read as Potential of Hydrogen |
| PQ | Performance Qualification |
| SOP | Standard Operating Procedure |

## Sources

Read on 30 and 31 Dec 2026.

1. **Thermo Fisher, pH measurement and USP <791>** (slope, offset, check buffer and temperature limits). https://documents.thermofisher.com/TFS-Assets/LED/brochures/pH-Measurement-in-Lab-Brochure-USP791-RevB-EN.pdf
