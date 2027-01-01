# Microbiological incubator: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B or C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The display shows one point only. Mapping with many probes shows the coldest and the hottest place. Then these places get the permanent sensor.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 and OQ-2 | OQ-INC-1 to OQ-INC-3 |
| PQ | none | PQ-INC-1 |

IQ-8 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## INC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Door, shelves and seals:** Check seals with a strip of paper, count the shelves. | Paper is held on all sides |
| IQ-5 | **Place and power:** Check free space around the cabinet, level feet, no direct sun, emergency power socket. | As in the manual [1] |
| IQ-7 | **Sensors:** Record controller, built-in probe and independent probe with calibration certificates. | In date |
| OQ-2 | **Holding time:** leave the mapping probes in, switch the power off and note when the first probe leaves the range | Holding time recorded; same setpoint after restart [2] |

## INC: own scripts

### OQ-INC-1: Setpoint and alarm verification

**Objective:** To verify the settings and that a fault reaches a person.

**Prerequisites:** Approved list of setpoints and alarm limits, calibrated logger next to the built-in probe.

**Procedure:**

1. Compare setpoint, alarm limits and delays with the approved list.
2. Compare the display with the logger for one hour.
3. Challenge the high, low, door and power alarm and check the phone message. Restore the settings.

**Acceptance criteria:**

- All settings agree with the list
- Display: within 0.5 to 1.0 °C (typical)
- Each alarm sounds and reaches the person on duty [3]

### OQ-INC-2: Empty chamber temperature distribution study

**Objective:** To verify that every place in the empty chamber stays in the range.

**Prerequisites:** Setpoint script passed. Calibrated probes, checked before and after the study (typical); approved probe layout.

**Procedure:**

1. Put at least 9 probes, 15 in larger cabinets [2], in all corners and the centre, without touching the walls.
2. Set 32.5 °C and wait until steady.
3. Record every 1 to 5 minutes for at least 24 hours [2].
4. Report lowest and highest value and their places.

**Acceptance criteria:**

- All probes 30 to 35 °C (or 20 to 25 °C) during the whole study

### OQ-INC-3: Open door and recovery study

**Objective:** To verify that the chamber returns to its range after a normal door opening.

**Prerequisites:** Empty chamber study passed, same probes.

**Procedure:**

1. Open the door for one minute [2] and close it.
2. Measure the time until the last probe is back in the range.

**Acceptance criteria:**

- Recovery time as in the protocol, often 15 to 30 minutes (typical)

### PQ-INC-1: Loaded chamber study with growth test

**Objective:** To show that a full load stays in the range and that microbes really grow.

**Prerequisites:** OQ passed. Calibrated probes, checked before and after the study (typical); approved probe layout. Normal full load; plates with 100 CFU or less of two or three organisms.

**Procedure:**

1. Load the cabinet as the SOP says and take a picture.
2. Record at least 24 hours, better 48 to 72 hours [2], with normal door openings.
3. Put the inoculated plates at the hottest and the coldest place.

**Acceptance criteria:**

- All probes in the range
- Normal colonies, 50 to 200 % of the control (typical)

**When to repeat.** Mapping again every one to three years by risk, and after moving, repair or a new load pattern (typical).

---

## Full forms used on this page

| Short | Full form |
|---|---|
| CFU | Colony Forming Unit |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| SOP | Standard Operating Procedure |

## Sources

Read on 30 and 31 Dec 2026.

1. **Eupry, IQ, OQ and PQ for incubators.** https://eupry.com/iq-oq-pq/incubators/
2. **Vaisala, Eight steps for validating and mapping a chamber.** https://www.vaisala.com/en/application-note/8-steps-validatingmapping-chamber
3. **WHO, Technical supplement 7, Qualification of temperature-controlled storage areas, May 2015** (mapping, alarms, power failure, door recovery). https://log.logcluster.org/sites/default/files/2024-08/WHO%20-%20Supplement%2007%20-%20Qualification%20of%20Temperature-controlled%20Storage%20Areas%20-%20May%202015.pdf
