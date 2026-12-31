# Stability Chamber: IQ, OQ and PQ Test Scripts

*Qualification file · 1 instrument · 13 test scripts · Written 31 Dec 2026*

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Every instrument needs the 12 common IQ scripts first, and the 12 common software scripts if it has a computer. They are in the [master guide](00-iq-oq-pq-master-guide.md). This page adds the scripts that are special for each instrument.

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

## 26. Stability chamber

[Picture, video and explanation](../qc-equipment-visual-guide.md#81-stability-chamber) · Instrument group C ([what is this?](00-iq-oq-pq-master-guide.md#3-how-much-testing-does-an-instrument-need))

Samples stay inside for years. So the PQ must prove temperature and humidity on every shelf with a full load, and the alarm must work day and night.

### STAB: installation (IQ)

| Script | Test | What to do | Accept if |
|---|---|---|---|
| IQ-STAB-01 | **Building and services** | Check floor load, drain, power with emergency supply, and free space. | As in the site guide |
| IQ-STAB-02 | **Water** | Check the quality of the water for the humidifier and its filter. | As in the manual |
| IQ-STAB-03 | **Sensors and monitoring** | Record control probes and independent monitoring probes with certificates. | In date; two separate systems |
| IQ-STAB-04 | **Door and seals** | Check seals, inner door and lock. | Tight, access limited |

### STAB: operation (OQ)

#### OQ-STAB-01: Controller and sensor accuracy

| | |
|---|---|
| **Why** | The display is the daily proof. |
| **You need** | Calibrated temperature and humidity logger |
| **Steps** | 1. Compare next to the control probe at each setpoint. |
| **Accept if** | Within 0.5 °C and 3 % RH (typical) |
| **Record** | Table |

#### OQ-STAB-02: Empty mapping at each setpoint

| | |
|---|---|
| **Why** | Finds the worst places. |
| **You need** | At least 9 probes for a cabinet, 15 or more for a larger room [1] |
| **Steps** | 1. Place probes on three levels, in the corners and the centre.<br>2. Wait until steady.<br>3. Record every 1 to 5 minutes for 24 to 72 hours [1].<br>4. Repeat for 25 °C / 60 % RH, 30 °C / 65 % RH and 40 °C / 75 % RH if used. |
| **Accept if** | All probes within 2 °C and 5 % RH of the setpoint [2] |
| **Record** | Drawing, curves, minimum, maximum |

#### OQ-STAB-03: Door opening and recovery

| | |
|---|---|
| **Why** | Staff open the door on every pull date. |
| **You need** | Same probes |
| **Steps** | 1. Open the door for one minute or the longest normal time.<br>2. Close and measure the time to return. |
| **Accept if** | In range again within 30 minutes [3], or as set in the protocol |
| **Record** | Curve |

#### OQ-STAB-04: Power failure and restart

| | |
|---|---|
| **Why** | Power cuts happen. |
| **You need** | Same probes |
| **Steps** | 1. Switch off and record until the limits are passed.<br>2. Switch on again. |
| **Accept if** | Holding time known; same setpoint after restart [1] |
| **Record** | Curve |

#### OQ-STAB-05: Alarms

| | |
|---|---|
| **Why** | The samples cannot be replaced. |
| **You need** | None |
| **Steps** | 1. Test high and low for temperature and humidity, door, water and power alarm.<br>2. Check the message at night too. |
| **Accept if** | Alarm at the set limit; person on duty is reached [3] |
| **Record** | Print, message |

#### OQ-STAB-06: Ramp and overshoot

| | |
|---|---|
| **Why** | Shows good control after a change. |
| **You need** | Same probes |
| **Steps** | 1. Change from 25 °C to 40 °C and watch the curve. |
| **Accept if** | No long overshoot above the limit (typical) |
| **Record** | Curve |

### STAB: performance (PQ)

#### PQ-STAB-01: Loaded mapping

| | |
|---|---|
| **Why** | Cartons block the air. |
| **You need** | Same probes, dummy packs up to the largest load |
| **Steps** | 1. Load as in the procedure.<br>2. Record 24 to 72 hours or longer [1].<br>3. Do normal door openings. |
| **Accept if** | All probes within 2 °C and 5 % RH [2] |
| **Record** | Curves, load picture |

#### PQ-STAB-02: Hottest and coldest season

| | |
|---|---|
| **Why** | The room around the chamber matters too. |
| **You need** | Same probes |
| **Steps** | 1. Repeat the loaded mapping in summer and in winter, or show that the room is controlled. |
| **Accept if** | Same limits (typical) |
| **Record** | Curves |

#### PQ-STAB-03: Procedure run

| | |
|---|---|
| **Why** | People and paper are part of the system. |
| **You need** | Dummy samples |
| **Steps** | 1. Do a complete pull: door, log book, label check, sample list. |
| **Accept if** | No error in the records |
| **Record** | Copies |

### STAB: execution record

Copy this table into the protocol and fill it in by hand or on the screen while testing.

| Script | Test | Actual result | Pass or fail | Tester, date | Reviewer, date |
|---|---|---|---|---|---|
| IQ-STAB-01 | Building and services | | | | |
| IQ-STAB-02 | Water | | | | |
| IQ-STAB-03 | Sensors and monitoring | | | | |
| IQ-STAB-04 | Door and seals | | | | |
| OQ-STAB-01 | Controller and sensor accuracy | | | | |
| OQ-STAB-02 | Empty mapping at each setpoint | | | | |
| OQ-STAB-03 | Door opening and recovery | | | | |
| OQ-STAB-04 | Power failure and restart | | | | |
| OQ-STAB-05 | Alarms | | | | |
| OQ-STAB-06 | Ramp and overshoot | | | | |
| PQ-STAB-01 | Loaded mapping | | | | |
| PQ-STAB-02 | Hottest and coldest season | | | | |
| PQ-STAB-03 | Procedure run | | | | |

**When to repeat.** Mapping every one to three years by risk, after repair and after moving (typical). Sensors are calibrated once a year.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| RH | Relative Humidity |

## Resources

Read on 30 and 31 Dec 2026.

1. **Vaisala, Eight steps for validating and mapping a chamber.** https://www.vaisala.com/en/application-note/8-steps-validatingmapping-chamber
2. **EMA, ICH Q1A(R2) Stability testing** (storage conditions and tolerances). https://www.ema.europa.eu/system/files/documents/scientific-guideline/wc500002651_en.pdf
3. **WHO, Technical supplement 7, Qualification of temperature-controlled storage areas, May 2015** (mapping, alarms, power failure, door recovery). https://log.logcluster.org/sites/default/files/2024-08/WHO%20-%20Supplement%2007%20-%20Qualification%20of%20Temperature-controlled%20Storage%20Areas%20-%20May%202015.pdf
