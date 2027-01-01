# Liquid particle counter (light obscuration): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

Three things must be right: the volume that is drawn, the size that is reported and the number that is counted. Standards are tiny plastic beads of known size and number.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-LPC-1 and OQ-LPC-2 |
| PQ | none | PQ-LPC-1 |

## LPC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Sensor and syringe:** Record sensor range, serial number, syringe size and probe length. | Sensor covers 10 µm and 25 µm |
| IQ-5 | **Clean place:** Set up in filtered air, away from printers and paper. | Low dust |

## LPC: own scripts

### OQ-LPC-1: Sample volume and flow verification

**Objective:** To verify that the counted volume is right and the flow suits the sensor.

**Prerequisites:** Balance, stopwatch, filtered water.

**Procedure:**

1. Weigh a beaker with water, draw the set volume, for example 5 mL, and weigh again. Repeat.
2. Time each draw and calculate the flow.

**Acceptance criteria:**

- Volume: within 5 % [1]
- Flow: within the range given for the sensor [1]

### OQ-LPC-2: Particle size and count verification

**Objective:** To verify that the counter reports the right size and the right number.

**Prerequisites:** Certified beads of at least 10, 15 and 25 µm; USP Particle Count reference standard (blank and suspension).

**Procedure:**

1. **Size calibration:** measure each bead size and let the software build the curve.
2. **Resolution:** measure the spread of the signal for the 10 µm beads.
3. **Threshold:** count above and below one bead size.
4. **Count:** degas and swirl gently, measure blank and suspension, and calculate the count per mL and the ratio of 10 µm to 15 µm.

**Acceptance criteria:**

- Curve accepted by the software [1]
- Resolution: 10 % or less [1]
- Threshold: close to half on each side, as in the maker's limit (typical)
- Count and ratio: within the limits on the certificate [1]

### PQ-LPC-1: Blank and product test

**Objective:** To show that the full method works with clean glassware and your product.

**Prerequisites:** OQ passed. Rinsed glassware, filtered water, one product batch.

**Procedure:**

1. Run a water blank.
2. Test the product by the full method: four portions of 5 mL or more, the first one thrown away [2].
3. A second analyst repeats the test.

**Acceptance criteria:**

- Blank within the limit of the method
- Both analysts agree within the protocol limit

**When to repeat.** Calibration at least every six months [1]; count standard at the same time.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| USP | United States Pharmacopeia |

## Sources

Read on 30 and 31 Dec 2026.

1. **USP <1788> Methods for the determination of particulate matter** (older official text, copy). https://drugfuture.com/Pharmacopoeia/usp38/data/v38332/usp38nf33s2_c1788.html
2. **Harmonised pharmacopoeia text, Sub-visible particles** (PMDA copy). https://www.pmda.go.jp/files/000283856.pdf
