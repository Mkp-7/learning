# Moisture analyser (loss on drying): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

It is a balance and a heater in one box, so both parts are tested, and then both together.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-LOD-1 |
| PQ | none | PQ-LOD-1 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## LOD: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Parts:** Check pan holder, aluminium pans, lamp and draft ring. | Complete |
| IQ-5 | **Place:** Free space around the hot lid, level bench, no draught, nothing that can burn nearby. | As in the manual |
| OQ-1 | **Lid and switch-off:** open the lid while heating; run a program with a time limit | Heater goes off; program ends as set (typical) |

## LOD: own scripts

### OQ-LOD-1: Weighing and heating verification

**Objective:** To verify the balance part, the heater, and then both together.

**Prerequisites:** Certified 20 g weight, maker's temperature kit, SmartCal reference stick (about 8.5 g), thermometer and hygrometer.

**Procedure:**

1. **Balance:** weigh the 20 g weight ten times.
2. **Heater:** fit the temperature kit and check two temperatures, for example 100 and 160 °C.
3. **Whole system:** let the stick reach room temperature, set 10 minutes of standard drying, tare, spread the whole stick and start at once. Correct the result for room temperature and humidity.

**Acceptance criteria:**

- Balance: within 1 mg, standard deviation 1 mg or less (typical)
- Heater: within the kit limits, often 3 °C (typical)
- Whole system, example limits: 5.2 to 6.4 % at 100 °C, 9.9 to 11.7 % at 160 °C [1]

### PQ-LOD-1: Comparison with the oven method

**Objective:** To show that the fast analyser agrees with the official oven test.

**Prerequisites:** OQ passed. Three batches of your granules, drying oven at 105 °C.

**Procedure:**

1. Test each batch three times in the analyser and three times in the oven.
2. Compare the means.

**Acceptance criteria:**

- Difference of the means 0.2 to 0.5 % or less, as set in the protocol (typical)

**When to repeat.** Once a year; balance and reference check monthly or weekly.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| LOD | Loss on Drying. In method validation, LOD means Limit of Detection |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Mettler Toledo, SOP for the periodic SmartCal test** (steps and control limits for moisture analysers). https://www.mt.com/content/dam/non-indexed/po/labtec/05_Moisture_Analyzer/04_SOP/SOP_Periodic_SmartCal_Test_EN.pdf
