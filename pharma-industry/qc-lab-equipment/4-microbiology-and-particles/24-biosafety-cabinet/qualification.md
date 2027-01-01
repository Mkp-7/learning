# Biosafety cabinet (Class II): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

These tests protect people. They are done by a certified field tester, after installation, every year, after moving and after a repair [1].

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-BSC-1 and OQ-BSC-2 |
| PQ | none | PQ-BSC-1 |

## BSC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Type and connection:** Record type (for example A2), serial number, filter certificates and exhaust connection. | As ordered |
| IQ-5 | **Place:** Check distance from doors, windows, air outlets and walkways, and the space above the exhaust. | No draught in front (typical) |
| IQ-5 | **Services:** Check level stand, power, lamp, socket and gas valve. | Work |
| OQ-1 | **Sash and exhaust alarm:** raise the sash; lower the exhaust flow if the cabinet is connected to a duct | Sash alarm works; exhaust alarm at 20 % loss of flow [2] |
| OQ-1 | **Light, noise, UV lamp:** measure at the work surface | As in the protocol (typical) |

## BSC: own scripts

### OQ-BSC-1: Airflow verification

**Objective:** To verify that the air protects both the product and the analyst.

**Prerequisites:** Certified field tester, calibrated anemometer or flow hood, smoke stick. Sash at working height.

**Procedure:**

1. **Downflow:** measure on a grid at the height named by the maker and calculate the average.
2. **Inflow:** measure the air drawn in at the front.
3. **Smoke:** test along the sash, the middle line, the edges and the front opening.

**Acceptance criteria:**

- Downflow: average within 5 % of the certified value in this guide, single points within 25 % or 16 fpm, whichever is larger [2]
- Inflow, type A2: 100 feet per minute (0.51 m/s) or more [1]
- Smoke: none comes out, no dead zone, none passes over the grille to the work [2]

### OQ-BSC-2: HEPA filter leak verification

**Objective:** To verify that both filters and their seals have no hole.

**Prerequisites:** Aerosol, for example PAO oil, and a calibrated photometer.

**Procedure:**

1. Fill the space before the filter with aerosol.
2. Scan filter, frame and seal slowly. Test the downflow and the exhaust filter.

**Acceptance criteria:**

- 0.01 % or less at every point [2]

### PQ-BSC-1: Air quality during normal work

**Objective:** To show that the cabinet keeps the work area clean.

**Prerequisites:** OQ passed. Particle counter, air sampler, settle plates and contact plates.

**Procedure:**

1. Measure particles and microbes at rest and during normal work, on three days.
2. Take contact plates before and after the cleaning.

**Acceptance criteria:**

- Particle and microbe limits of grade A (typical)
- No growth after cleaning (typical)

**When to repeat.** Every year, after moving and after repair [1].

---

## Full forms used on this page

| Short | Full form |
|---|---|
| BSC | Biosafety Cabinet |
| fpm | Feet Per Minute (100 fpm = 0.51 m/s) |
| HEPA | High Efficiency Particulate Air (filter) |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PAO | Polyalphaolefin, an oil used to test HEPA filters |
| PQ | Performance Qualification |
| UV | Ultraviolet |

## Sources

Read on 30 and 31 Dec 2026.

1. **University of Nebraska Medical Center, Laboratory hood manual** (field tests, 100 fpm for Type A2, when to certify). https://www.unmc.edu/ehs/safety/lab-safety/laboratoryhoodmanual.pdf
2. **Stanford University, Biosafety cabinet testing and performance standards.** https://ehs.stanford.edu/wp-content/uploads/10.2.3-SU-BSC-testing-and-performance-standards.pdf
