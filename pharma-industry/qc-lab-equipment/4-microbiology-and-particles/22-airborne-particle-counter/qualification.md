# Airborne particle counter: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The full calibration needs a laboratory with known particles, so it goes to a service. The user checks the certificate, the flow and the zero count.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-APC-1 and OQ-APC-2 |
| PQ | none | PQ-APC-1 |

## APC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Set:** Record counter, probe, tubing length, zero filter, printer and battery. | Tubing short, as the maker allows |
| IQ-7 | **Certificate:** File the ISO 21501-4 calibration certificate. | In date, no failed point |
| OQ-1 | **Count alarm:** set a low alarm limit and draw room air | Alarm sounds (typical) |

## APC: own scripts

### OQ-APC-1: Service calibration review

**Objective:** To verify that size, resolution and counting efficiency were calibrated and passed.

**Prerequisites:** ISO 21501-4 certificate of the service laboratory for this serial number.

**Procedure:**

1. Compare serial number and date with the counter.
2. Check each result on the certificate against the limits.

**Acceptance criteria:**

- Size error 10 % or less [1]
- Counting efficiency 50 ± 20 % at the smallest size, 100 ± 10 % at 1.5 to 2 times this size [1]
- Size resolution 15 % or less [1]

### OQ-APC-2: Flow and zero count verification

**Objective:** To verify that the air volume is right and that the counter shows no false particles.

**Prerequisites:** Calibrated flow meter with low resistance, zero filter.

**Procedure:**

1. **Flow:** connect the meter to the inlet and read after one minute.
2. **Zero count:** fit the filter, let the counter clean itself, then count for five minutes or longer.

**Acceptance criteria:**

- Flow: within 5 % [1]
- Zero count: no more than about 1 count in 5 minutes (typical)

### PQ-APC-1: Room classification exercise

**Objective:** To show that the counter gives the right room class in normal use.

**Prerequisites:** OQ passed. Cleanroom plan with positions, tubing as used, a second qualified counter.

**Procedure:**

1. Measure all positions of one room with the normal method and compare with the second counter.
2. Compare the counts at 5 µm with and without the tubing.

**Acceptance criteria:**

- Same room class with both counters
- Tubing loss 20 % or less, or as set in the protocol (typical)

**When to repeat.** Calibration once a year; zero count before each use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| APC | Airborne Particle Counter |
| IQ | Installation Qualification |
| ISO | International Organization for Standardization |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Particle Measuring Systems, ISO 21501-4 calibration overview.** https://www.pmeasuring.com/blog-iso-21501-4-calibration-overview/
