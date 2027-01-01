# Rotational viscometer: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The spring measures the drag. A standard fluid with a certified viscosity shows whether spring, bearing and speed are right.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-VISC-1 and OQ-VISC-2 |
| PQ | none | PQ-VISC-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## VISC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Set-up:** Level the instrument. Check guard leg, spindle set, coupling thread and temperature probe. | Level, no bent spindle |
| IQ-5 | **Temperature bath:** Check bath, tubing and thermometer. | Steady at 25.0 °C |

## VISC: own scripts

### OQ-VISC-1: Mechanical verification

**Objective:** To verify bearing, zero, speed and temperature probe before a fluid is measured.

**Prerequisites:** Tachometer or stopwatch, calibrated thermometer. Instrument level.

**Procedure:**

1. **Bearing:** switch off the motor, turn the coupling by hand to a few percent, let go and watch it swing.
2. **Zero:** run the auto-zero without spindle.
3. **Speed:** time ten turns at a low and a high speed.
4. **Temperature probe:** compare with the thermometer in the bath.

**Acceptance criteria:**

- Bearing: swings freely and returns to zero [1]
- Zero: 0.0 % ± 0.1 % (typical)
- Speed: within 1 % (typical)
- Probe: within 0.5 °C or better (typical)

### OQ-VISC-2: Viscosity accuracy verification

**Objective:** To verify the reading with a fluid of known viscosity.

**Prerequisites:** Certified oil in a 600 mL beaker, bath at 25.0 °C.

**Procedure:**

1. Bring fluid and spindle to 25.0 ± 0.1 °C and lower the spindle to the mark, without bubbles.
2. Choose speeds that give 10 to 100 % torque.
3. Wait at least five turns and read. Repeat five times.

**Acceptance criteria:**

- Error within 1 % of the full scale range plus 1 % of the fluid value [1]
- RSD 1 to 2 % or less (typical)

### PQ-VISC-1: Viscosity of your product

**Objective:** To show that real products, which change when stirred, give steady results.

**Prerequisites:** OQ passed. One product batch.

**Procedure:**

1. Two analysts follow the full method: spindle, speed, time and temperature.

**Acceptance criteria:**

- Difference 5 to 10 % or less (typical)

**When to repeat.** Once a year; standard fluid check monthly or before use.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |

## Sources

Read on 30 and 31 Dec 2026.

1. **Brookfield, DV2T/DV2Pro manual** (calibration check, tolerance, oscillation test). https://www.eng.uc.edu/~beaucag/Classes/Characterization/DV2Pro_Manual.pdf
