# Stability Chamber: IQ, OQ and PQ Test Scripts

*Qualification file · 1 instrument · 4 instrument scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-6 and OQ-1 to OQ-4) are written once, in the [master guide](00-iq-oq-pq-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and the instrument's own scripts. Every script ends with the same [closing steps](00-iq-oq-pq-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

## 26. Stability chamber

[Picture, video and explanation](../qc-equipment-visual-guide.md#81-stability-chamber) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Samples stay inside for years. So the PQ must prove temperature and humidity on every shelf with a full load, and the alarm must work day and night.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-6 | none |
| OQ | OQ-1 to OQ-4 | OQ-STAB-1 to OQ-STAB-3 |
| PQ | none | PQ-STAB-1 |

### STAB: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-2 | **Door and seals:** Check seals, inner door and lock. | Tight, access limited |
| IQ-3 | **Building and services:** Check floor load, drain, power with emergency supply, and free space. | As in the site guide |
| IQ-3 | **Water:** Check the quality of the water for the humidifier and its filter. | As in the manual |
| IQ-5 | **Sensors and monitoring:** Record control probes and independent monitoring probes with certificates. | In date; two separate systems |
| OQ-3 | **Holding time:** leave the mapping probes in, switch off and record until the limits are passed | Holding time known; same setpoint after restart [1] |

### STAB: own scripts

#### OQ-STAB-1: Setpoint and alarm verification

**Objective:** To verify the settings and that a fault reaches a person, day and night.

**Prerequisites:** Approved list of setpoints and alarm limits, calibrated temperature and humidity logger next to the control probe.

**Procedure:**

1. Compare setpoints, alarm limits and delays with the approved list.
2. Compare the display with the logger at each setpoint.
3. Challenge the high and low alarms for temperature and humidity, and the door, water and power alarm. Check the message at night too. Restore the settings.

**Acceptance criteria:**

- All settings agree with the list
- Display: within 0.5 °C and 3 % RH (typical)
- Alarm at the set limit; the person on duty is reached [2]

#### OQ-STAB-2: Empty chamber temperature and humidity distribution study

**Objective:** To verify that every place in the empty chamber stays in the range.

**Prerequisites:** Setpoint script passed, shelves in place. Calibrated probes, checked before and after the study (typical); approved probe layout.

**Procedure:**

1. Put at least 9 probes in a cabinet, 15 or more in a larger room [1], on three levels, in the corners and the centre.
2. Wait until steady and watch for overshoot.
3. Record every 1 to 5 minutes for 24 to 72 hours [1]. Report lowest and highest value and their places.
4. Repeat for each setpoint used: 25 °C / 60 % RH, 30 °C / 65 % RH, 40 °C / 75 % RH.

**Acceptance criteria:**

- All probes within 2 °C and 5 % RH of the setpoint [3]
- No long overshoot above the limit (typical)

#### OQ-STAB-3: Open door and recovery study

**Objective:** To verify that the chamber returns to its range after a normal door opening.

**Prerequisites:** Empty chamber study passed, same probes.

**Procedure:**

1. Open the door for one minute or the longest normal time, then close it.
2. Measure temperature and humidity separately until the last probe is back in the range.

**Acceptance criteria:**

- In range again within 30 minutes [2], or as set in the protocol

#### PQ-STAB-1: Loaded chamber temperature and humidity distribution study

**Objective:** To show that a full load stays in the range during normal use.

**Prerequisites:** OQ passed. Calibrated probes, checked before and after the study (typical); approved probe layout. Dummy packs up to the largest load.

**Procedure:**

1. Load as the SOP says and take a picture.
2. Record 24 to 72 hours or longer [1], with normal door openings.
3. During the study, do one complete sample pull: door, log book, label check, sample list.
4. Repeat in summer and winter, or show that the room is controlled.

**Acceptance criteria:**

- All probes within 2 °C and 5 % RH [3]
- Sample pull without an error in the records

**When to repeat.** Mapping every one to three years by risk, after repair and after moving (typical). Sensors are calibrated once a year.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RH | Relative Humidity |
| SOP | Standard Operating Procedure |

## Resources

Read on 30 and 31 Dec 2026.

1. **Vaisala, Eight steps for validating and mapping a chamber.** https://www.vaisala.com/en/application-note/8-steps-validatingmapping-chamber
2. **WHO, Technical supplement 7, Qualification of temperature-controlled storage areas, May 2015** (mapping, alarms, power failure, door recovery). https://log.logcluster.org/sites/default/files/2024-08/WHO%20-%20Supplement%2007%20-%20Qualification%20of%20Temperature-controlled%20Storage%20Areas%20-%20May%202015.pdf
3. **EMA, ICH Q1A(R2) Stability testing** (storage conditions and tolerances). https://www.ema.europa.eu/system/files/documents/scientific-guideline/wc500002651_en.pdf
