# Microbial air sampler and plates: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The two questions are: is the air volume right, and does the sampler catch living microbes? The user tests the first. The maker proves the second.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-MAS-1 |
| PQ | none | PQ-MAS-1 |

## MAS: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-1 | **Maker's efficiency report:** File the reports on physical efficiency (d50) and biological efficiency. | Report according to EN 17141 or ISO 14698 [1] |
| IQ-4 | **Set:** Record sampler, head, battery and charger. Check that your plate size fits the head. | Correct distance between plate and lid |
| IQ-4 | **Head:** Check that all holes are open and that the head can be sterilised. | No blocked hole |
| OQ-1 | **Battery alarm:** run full cycles until the low-battery alarm, then measure the flow | Flow still within the limit at the alarm (typical) |

## MAS: own scripts

### OQ-MAS-1: Air flow and volume verification

**Objective:** To verify that the sampler draws the volume it shows, without disturbing the clean air.

**Prerequisites:** Calibrated anemometer or flow adapter, stopwatch, smoke generator, agar plate in place.

**Procedure:**

1. **Flow:** fit the adapter, start and read. Repeat three times.
2. **Volume:** run 100, 500 and 1,000 L and take the time.
3. **Smoke:** film the air around the sampler at its place in the room.

**Acceptance criteria:**

- Flow: within 5 % of 100 L/min, or the maker's limit [1] (typical)
- Time: within 2 % (typical)
- Smoke: no backflow over the product (typical)

### PQ-MAS-1: Sampling in the real room

**Objective:** To show that plates, cleaning and sampler work in normal use.

**Prerequisites:** OQ passed. Agar plates, test organisms, a second qualified sampler.

**Procedure:**

1. **Plates:** expose empty plates for the longest time used, add 100 CFU or less and incubate.
2. **Head cleaning:** load and unload a plate ten times without sampling.
3. **Comparison:** sample side by side at least ten times in a room with some microbes.

**Acceptance criteria:**

- Plates: 50 % or more, often 70 % or more, of the control plate (typical)
- Head cleaning: no growth (typical)
- Comparison: no large difference by the test in the protocol (typical)

**When to repeat.** Calibration once a year by an ISO 17025 laboratory [1].

---

## Full forms used on this page

| Short | Full form |
|---|---|
| CFU | Colony Forming Unit |
| d50 | The particle size that an air sampler catches with 50 % efficiency |
| IQ | Installation Qualification |
| ISO | International Organization for Standardization |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Merck, Guide to buying a microbial air sampler** (physical and biological efficiency, flow, calibration). https://www.sigmaaldrich.com/GB/en/technical-documents/technical-article/microbiological-testing/viable-air-monitoring/a-guide-to-buying-the-right-microbial-air-sampler
