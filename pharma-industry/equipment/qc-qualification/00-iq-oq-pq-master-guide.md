# IQ, OQ and PQ: Master Guide for QC Equipment

*Qualification file · how it works, documents, common test scripts · Written 31 Dec 2026*

Before a QC (Quality Control) instrument may test a medicine, the company must prove on paper that it was installed correctly, that it works, and that it works for its real job. This proof is called **qualification**. This page explains the whole way and gives the scripts that every instrument needs. The special scripts for each of the 26 instruments are in five more pages.

| Page | Instruments |
|---|---|
| [Chemistry Instruments](01-chemistry-instruments.md) | HPLC / UPLC system, LC-MS (mass spectrometer), Headspace gas chromatograph (GC-FID), UV-Vis spectrophotometer, FT-IR spectrometer with ATR, ICP-MS, TOC analyser |
| [Physical and Wet Chemistry Instruments](02-physical-instruments.md) | pH meter, Karl Fischer titrator, Freezing point osmometer, Analytical balance, Moisture analyser (loss on drying), Rotational viscometer |
| [Tablet and Capsule Testers](03-tablet-testers.md) | Dissolution tester, Disintegration tester, Tablet hardness tester, Friability tester |
| [Microbiology and Particle Instruments](04-microbiology-and-particle-instruments.md) | Liquid particle counter (light obscuration), Endotoxin reader (LAL test), Sterility test pump and canisters, Microbial air sampler and plates, Airborne particle counter, Microbiological incubator, Biosafety cabinet (Class II), Light microscope |
| [Stability Chamber](05-stability-chamber.md) | Stability chamber |

Together: 70 IQ, 159 OQ and 50 PQ scripts for the instruments, plus 12 common IQ, 12 common software and 2 common PQ scripts on this page. [Find your instrument](#12-find-your-instrument).

**About the content.** The scripts are written for learning. They show what is really tested, but they are not a copy of one company's protocol. A number in square brackets points to a source. "(typical)" means general knowledge. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

## 1. The idea in one minute

Think of buying an oven for a bakery.

| Step | Question | Bakery | QC laboratory |
|---|---|---|---|
| **URS**, User Requirement Specification | What do we need? | An oven for 50 loaves at 230 °C | An HPLC (High-Performance Liquid Chromatography) system for assay and impurities |
| **DQ**, Design Qualification | Does this model fit? | Read the data sheet | Compare the offer with the URS |
| **IQ**, Installation Qualification | Is it installed correctly? | Right model, right plug, level floor | Right modules, gases, software, documents |
| **OQ**, Operational Qualification | Does each function work? | Empty oven reaches 230 °C everywhere | Flow, temperature, wavelength and injection are right |
| **PQ**, Performance Qualification | Does it do our real job? | Our bread comes out well, every day | Our method gives right results, with our analysts |

EU GMP (Good Manufacturing Practice) Annex 15 describes these steps [1]. The United States Pharmacopeia (USP) uses the same four steps for laboratory instruments in chapter <1058>, called the 4Qs model [2].

**A change is coming.** USP has proposed a new version of <1058> with the name "Analytical Instrument and System Qualification". It keeps the 4Qs but puts them into a life cycle from buying to retirement [3]. Late in 2026 the 2017 text was still the official one [4]. Check the current status before you use it.

### Four words that people mix up

| Word | Meaning | Example |
|---|---|---|
| **Calibration** | Compare a reading with a known true value | Balance with a certified weight |
| **Qualification** | Prove that an *instrument* is fit for use | IQ, OQ and PQ of the balance |
| **Validation** | Prove that a *method, process or software* is fit for use | Assay method for tablets |
| **System suitability** | Short check on the day of the test | Six injections before the HPLC run |

## 2. The whole way, step by step

```mermaid
flowchart TD
    U["URS<br/>what do we need?"] --> DQ["DQ<br/>does the model fit?"]
    DQ --> F["FAT and SAT<br/>tests at the maker and on site<br/>only for large or special systems"]
    F --> P["Protocol is written<br/>and approved by QA"]
    P --> I["IQ<br/>installed correctly?"]
    I --> O["OQ<br/>every function works?"]
    O --> Q["PQ<br/>works for our job?"]
    Q --> R["Report and label<br/>QA releases the instrument"]
    R --> M["Daily checks, calibration,<br/>maintenance, change control"]
    M --> RQ{"Yearly review,<br/>repair, move<br/>or change?"}
    RQ -->|"yes"| O
    I -. "test fails" .-> DEV["Deviation:<br/>find cause, fix, test again"]
    O -.-> DEV
    Q -.-> DEV
```

FAT means Factory Acceptance Test and SAT means Site Acceptance Test. QA means Quality Assurance. Annex 15 allows IQ and OQ to be done together where this makes sense (IOQ) [1]. The next step normally starts only when the step before is finished. If a small deviation is still open, QA can allow the next step in writing, when there is no large effect on it [1].

### Who does what?

| Person | Task |
|---|---|
| **QC (user)** | Writes the URS, does PQ, owns the instrument |
| **Maker or service company** | Often does IQ and OQ with its own approved protocol |
| **Metrology or engineering** | Calibrates sensors, supplies gas, power and water |
| **IT (Information Technology)** | Installs software, sets up backup and user accounts |
| **QA** | Approves protocol, deviations and report |

If a service company does the test, the laboratory is still responsible. QC reads and approves the protocol *before* the test and checks the raw data *after* it.

## 3. How much testing does an instrument need?

USP <1058> puts instruments into three groups [2]. The group depends on the use, so the same instrument can be in two groups.

| Group | What it is | What is done | Examples from the guide |
|---|---|---|---|
| **A** | Simple tool, no measured value | Look at it and write it down | Vortex mixer, microscope used only to look |
| **B** | Measures or controls something simple | Calibration plus short IQ and OQ | Balance, pH meter, osmometer, friability tester |
| **C** | Complex system with computer | Full DQ, IQ, OQ, PQ and software tests | HPLC, GC (Gas Chromatography), ICP-MS (Inductively Coupled Plasma-Mass Spectrometry), stability chamber |

## 4. What must be in a protocol?

A protocol is the plan. It is approved *before* testing starts. Limits are never written after the results are known.

1. **Cover page:** title, number, version, signatures of author, QC, engineering and QA.
2. **Purpose and scope:** which instrument, which room, which use.
3. **Description:** modules, software, range of use.
4. **Responsibilities.**
5. **References:** URS, manuals, SOPs (Standard Operating Procedures), pharmacopoeia chapters.
6. **Test tools:** ID, certificate, next calibration date.
7. **Test scripts** with acceptance criteria.
8. **Deviation form.**
9. **Attachments:** prints, photos, certificates.
10. **Report:** summary, open points, decision, next due date.

### Link each need to a test

A traceability matrix shows that nothing was forgotten. Example for an HPLC system:

| Need in the URS | Why | Tested in |
|---|---|---|
| Flow from 0.5 to 2.0 mL/min within 2 % | Methods use this range | OQ-HPLC-01 |
| Column at 30 to 60 °C | Two methods run at 60 °C | OQ-HPLC-04 |
| Audit trail for all changes | Data integrity | OQ-SW-04, OQ-SW-05 |
| Resolution of impurity A and B at least 2.0 | Main stability method | PQ-HPLC-01 |

Test the range that *you* use, and not only the standard values of the service company [4].

## 5. What does a test script look like?

Every script answers the same questions. This is an empty form:

| Field | Fill in |
|---|---|
| Script number and version | |
| Title | |
| Purpose | |
| Requirement in the URS | |
| Test tools with ID and calibration date | |
| Steps | 1. ... 2. ... 3. ... |
| Expected result (acceptance criterion) | |
| **Actual result** (the real value, not only "OK") | |
| Pass or fail | |
| Deviation number, if any | |
| Attachments | |
| Tester: name, signature, date | |
| Reviewer: name, signature, date | |

### The same form, filled in (invented example)

| Field | Example |
|---|---|
| Script | OQ-HPLC-04, version 1, Column oven temperature |
| Purpose | Show that the oven is right at the temperatures we use |
| Requirement | URS 3.2: 30 to 60 °C |
| Test tool | Thermometer TH-017, certificate valid to 30 Sep 2027 |
| Steps | 1. Probe at the column position. 2. Set 40.0 °C. 3. Wait until steady. 4. Read ten times, once a minute. |
| Expected | Mean within 2.0 °C of 40.0 °C, change 1.0 °C or less |
| Actual | Mean 40.4 °C, lowest 40.3 °C, highest 40.5 °C, change 0.2 °C |
| Result | Pass |
| Deviation | None |
| Attachment | A-12, print of the thermometer |
| Tester | A. Example, 14 Jan 2027 |
| Reviewer | B. Example, 15 Jan 2027 |

### Rules for writing results

- Write the real number with its unit. "OK" is not a result.
- Write at once, in ink or in the approved system.
- Correct with a single line, the new value, the date, initials and the reason.
- Attach every print, also those of failed runs.
- The reviewer is never the tester.

---

## 6. Common IQ scripts (for every instrument)

#### IQ-ALL-01: Delivery check

| | |
|---|---|
| **Why** | Damage or a wrong part must be found before the maker's warranty questions start. |
| **You need** | Purchase order, packing list, camera |
| **Steps** | 1. Look at the boxes before opening them.<br>2. Open them and compare every part with the packing list and the purchase order.<br>3. Take a photo of any damage. |
| **Accept if** | Every ordered part is there, no damage, or a deviation is written |
| **Record** | Packing list with tick marks, photos |

#### IQ-ALL-02: Identity of the instrument

| | |
|---|---|
| **Why** | The report must belong to this one instrument. |
| **You need** | Name plate, asset list |
| **Steps** | 1. Write down maker, model, serial number and firmware of each module.<br>2. Give it an internal ID number and fix the label. |
| **Accept if** | Model and serial number agree with the order; ID is in the equipment list |
| **Record** | Table, photo of the name plate |

#### IQ-ALL-03: Documents

| | |
|---|---|
| **Why** | Users and service need them for years. |
| **You need** | Document list |
| **Steps** | 1. Check that manual, declaration of conformity, factory test report and material certificates are there.<br>2. File them. |
| **Accept if** | Complete, right language, right version |
| **Record** | List with file location |

#### IQ-ALL-04: Place and room

| | |
|---|---|
| **Why** | Room conditions change results. |
| **You need** | Calibrated thermometer, hygrometer, level |
| **Steps** | 1. Measure temperature and humidity for at least one working day.<br>2. Check bench, level, free space, sun, draught and vibration. |
| **Accept if** | Inside the range in the manual |
| **Record** | Values, photo |

#### IQ-ALL-05: Power and earthing

| | |
|---|---|
| **Why** | Wrong voltage can destroy it. |
| **You need** | Multimeter, electrician |
| **Steps** | 1. Measure the voltage at the socket.<br>2. Check the fuse, earth and emergency power if needed. |
| **Accept if** | Within the range on the name plate |
| **Record** | Values, name of the electrician |

#### IQ-ALL-06: Gases, water, exhaust, waste

| | |
|---|---|
| **Why** | Most modules need clean supplies. |
| **You need** | Manual, pressure gauge, leak detector |
| **Steps** | 1. Check type, quality and pressure of every supply.<br>2. Leak-test each connection.<br>3. Check exhaust and waste line. |
| **Accept if** | As in the manual, no leak, lines labelled |
| **Record** | Values |

#### IQ-ALL-07: Assembly

| | |
|---|---|
| **Why** | A wrongly connected tube gives wrong results later. |
| **You need** | Drawing from the manual |
| **Steps** | 1. Follow the drawing and tick every connection, cable and tube. |
| **Accept if** | Installed as drawn |
| **Record** | Marked drawing |

#### IQ-ALL-08: First start

| | |
|---|---|
| **Why** | Shows that nothing is dead on arrival. |
| **You need** | None |
| **Steps** | 1. Switch it on.<br>2. Let the self test run.<br>3. Write down all messages. |
| **Accept if** | Self test passes, no error |
| **Record** | Print or screen copy |

#### IQ-ALL-09: Software installation

| | |
|---|---|
| **Why** | The version must be known for ever. |
| **You need** | Installation guide, administrator |
| **Steps** | 1. Install as described.<br>2. Write down name, version, licence, computer name and operating system.<br>3. Run the maker's file check if there is one. |
| **Accept if** | Version is the approved version; file check passes |
| **Record** | Screen copies |

#### IQ-ALL-10: Calibration of measuring parts and test tools

| | |
|---|---|
| **Why** | A test with an uncalibrated tool proves nothing. |
| **You need** | Certificates |
| **Steps** | 1. List every sensor and every test tool with ID, certificate and next date. |
| **Accept if** | All in date and traceable to a national standard |
| **Record** | List |

#### IQ-ALL-11: Safety

| | |
|---|---|
| **Why** | People come first. |
| **You need** | Safety officer |
| **Steps** | 1. Check emergency stop, covers, warning signs, hot and moving parts, laser and gas risks.<br>2. Do a risk assessment. |
| **Accept if** | Signed by the safety officer |
| **Record** | Form |

#### IQ-ALL-12: Procedures, maintenance, spare parts, training

| | |
|---|---|
| **Why** | An instrument without a procedure cannot be used. |
| **You need** | Draft SOPs |
| **Steps** | 1. Check drafts of the SOPs for use, cleaning, calibration and maintenance.<br>2. Enter the dates in the maintenance plan.<br>3. Train the test team. |
| **Accept if** | Drafts exist, plan is filled in, training is signed |
| **Record** | List |

---

## 7. Common software scripts (for every instrument with a computer)

FDA (Food and Drug Administration) guidance on 21 CFR Part 11 (Title 21 of the Code of Federal Regulations, the American rule for electronic records) asks for access only for authorised people, and recommends audit trails based on a written risk assessment [5]. The limits below are typical practice.

#### OQ-SW-01: User names and access

| | |
|---|---|
| **Why** | Only known people may enter. |
| **You need** | Two test users |
| **Steps** | 1. Log in with a right name and password.<br>2. Try a wrong password.<br>3. Try a user that is switched off. |
| **Accept if** | Right one enters; both others are refused and recorded |
| **Record** | Screen copies |

#### OQ-SW-02: Roles and rights

| | |
|---|---|
| **Why** | An analyst must not be able to change the rules. |
| **You need** | One user for each role: analyst, reviewer, administrator |
| **Steps** | 1. As analyst, try to delete a result, change a method, change the clock and create a user.<br>2. Try the same as administrator. |
| **Accept if** | Analyst is refused each time; administrator works in the lab only if the procedure allows it |
| **Record** | Table of rights: expected and seen |

#### OQ-SW-03: Password and automatic lock

| | |
|---|---|
| **Why** | Nobody may work under another name. |
| **You need** | One test user |
| **Steps** | 1. Try a password that is too short.<br>2. Enter a wrong password until the account locks.<br>3. Leave the screen alone for the set time. |
| **Accept if** | Short password refused; account locks; screen locks |
| **Record** | Screen copies |

#### OQ-SW-04: Audit trail: is every change recorded?

| | |
|---|---|
| **Why** | The audit trail is the diary of the data. |
| **You need** | Test data set |
| **Steps** | 1. Create a result.<br>2. Change one value, for example an integration line.<br>3. Open the audit trail. |
| **Accept if** | It shows who, when, old value, new value and the reason; the old result is still there |
| **Record** | Print of the audit trail |

#### OQ-SW-05: Audit trail: can it be switched off or edited?

| | |
|---|---|
| **Why** | A diary with an eraser is worthless. |
| **You need** | Analyst and administrator |
| **Steps** | 1. Try to switch it off, change it and delete it, in the program and in the file folder. |
| **Accept if** | Not possible for users; every switch-off by an administrator is itself recorded |
| **Record** | Screen copies |

#### OQ-SW-06: Electronic signature

| | |
|---|---|
| **Why** | It must be as strong as a signature on paper. |
| **You need** | Two users |
| **Steps** | 1. Sign a result.<br>2. Change the result after signing.<br>3. Try to sign with another person's password. |
| **Accept if** | Signature shows name, date, time and meaning (for example "reviewed"); it falls away or a new version starts when data change |
| **Record** | Report |

#### OQ-SW-07: Date and time

| | |
|---|---|
| **Why** | The order of events must be true. |
| **You need** | Clock of the network |
| **Steps** | 1. Compare the clock.<br>2. Try to change it as analyst.<br>3. Check the time zone. |
| **Accept if** | Difference one minute or less; change refused (typical) |
| **Record** | Screen copy |

#### OQ-SW-08: Raw data are complete

| | |
|---|---|
| **Why** | Failed runs count too. |
| **You need** | Short test run |
| **Steps** | 1. Do one normal run, one stopped run and one failed run.<br>2. Look for all three in the data list. |
| **Accept if** | All three are stored with status and reason |
| **Record** | Data list |

#### OQ-SW-09: Calculation check

| | |
|---|---|
| **Why** | The computer can calculate wrongly after a wrong setting. |
| **You need** | Known data set, calculator or checked spreadsheet |
| **Steps** | 1. Let the software calculate the result.<br>2. Calculate by hand.<br>3. Compare rounding too. |
| **Accept if** | Same result to the last reported digit |
| **Record** | Both calculations |

#### OQ-SW-10: Backup and restore

| | |
|---|---|
| **Why** | A backup that was never restored is only a hope. |
| **You need** | Test data, IT department |
| **Steps** | 1. Make a backup.<br>2. Delete or move the test data.<br>3. Restore them.<br>4. Open and compare. |
| **Accept if** | All data, methods and audit trails are back and can be read |
| **Record** | Backup record, comparison |

#### OQ-SW-11: Power cut and network loss

| | |
|---|---|
| **Why** | This happens in real life. |
| **You need** | Test run, IT department |
| **Steps** | 1. Pull the network cable during a run.<br>2. Plug it in again.<br>3. Repeat with a power cut if the maker allows it. |
| **Accept if** | No data are lost, or the loss is shown clearly; the system restarts safely |
| **Record** | Event list |

#### OQ-SW-12: Report and export

| | |
|---|---|
| **Why** | The reviewer must see everything. |
| **You need** | Finished test run |
| **Steps** | 1. Print and export the report.<br>2. Compare values, units, user, method version and file name with the screen. |
| **Accept if** | Everything agrees |
| **Record** | Report |

---

## 8. Common PQ scripts (for every instrument)

#### PQ-ALL-01: Work by the approved procedure

| | |
|---|---|
| **Why** | Shows that people, paper and instrument fit together. |
| **You need** | Approved SOP, two trained analysts |
| **Steps** | 1. Each analyst does one complete routine test with the SOP only, without help. |
| **Accept if** | No step is missing or unclear; results agree within the protocol limit |
| **Record** | Both records |

#### PQ-ALL-02: Release for use

| | |
|---|---|
| **Why** | The end of the project. |
| **You need** | All reports |
| **Steps** | 1. QA checks that all scripts passed and all deviations are closed.<br>2. Fix the status label "Qualified, next due ...". |
| **Accept if** | QA signature; label is on the instrument |
| **Record** | Report, photo of the label |

---

## 9. What if a test fails?

A failed test is not a disaster. A hidden failed test is.

1. **Stop** and write the real result. Do not simply repeat the test.
2. **Tell** the project leader and QA, and open a deviation with a number.
3. **Find the cause:** instrument, test tool, test person, procedure, or a wrong limit?
4. **Fix it** and write down what was done.
5. **Decide** which tests must be repeated. After a new pump seal, repeat flow and pressure, not the lamp test.
6. **Repeat** and attach both the failed and the passed result.
7. **Close** the deviation with a QA signature.

**Example (invented).** The flow at 0.5 mL/min was 0.46 mL/min, an error of 8 %. The limit is 5 %. A worn pump seal was found and changed. The flow, pressure and gradient tests were repeated and passed. Both sets of data are in the report.

If the instrument was already in use and fails the yearly test, one more question comes up: **were the results since the last good check still right?** QA must look at them.

## 10. After the first qualification

Equipment is checked again at planned times, and changes are judged under change control [1].

| What happened? | What is usually repeated? (typical) |
|---|---|
| One year has passed | Maintenance, then OQ; PQ by risk |
| Wear part changed, such as a lamp or seal | Only the tests that this part can affect |
| Main part changed, such as a detector | IQ for the part, OQ for its functions, short PQ |
| Moved inside the room | Level, connections, short OQ |
| Moved to another building | IQ for the place, full OQ, PQ |
| New software version | IQ of the software, risk-based software scripts, known data set |
| New use outside the tested range | OQ in the new range, PQ |
| Taken out of use | Last check, save the data so that they can still be read, remove the label |

## 11. Common mistakes

- The limit was changed after the result was known.
- The service report was filed, but nobody in the laboratory read it.
- The test tool was out of calibration on the test day.
- The OQ tested 1.0 mL/min only, but the methods use 0.3 mL/min.
- A chamber was mapped empty, but never with a full load.
- An alarm was tested at the display, but the phone message never reached anybody.
- All analysts used one shared password.

---

## 12. Find your instrument

| No. | Instrument | Scripts | Picture and video |
|---|---|---|---|
| 1 | HPLC / UPLC system | [16 scripts](01-chemistry-instruments.md#1-hplc--uplc-system) | [Guide](../qc-equipment-visual-guide.md#41-hplc--uplc-system) |
| 2 | LC-MS (mass spectrometer) | [13 scripts](01-chemistry-instruments.md#2-lc-ms-mass-spectrometer) | [Guide](../qc-equipment-visual-guide.md#42-lc-ms-mass-spectrometer) |
| 3 | Headspace gas chromatograph (GC-FID) | [16 scripts](01-chemistry-instruments.md#3-headspace-gas-chromatograph-gc-fid) | [Guide](../qc-equipment-visual-guide.md#43-headspace-gas-chromatograph-gc-fid) |
| 4 | UV-Vis spectrophotometer | [12 scripts](01-chemistry-instruments.md#4-uv-vis-spectrophotometer) | [Guide](../qc-equipment-visual-guide.md#44-uv-vis-spectrophotometer) |
| 5 | FT-IR spectrometer with ATR | [11 scripts](01-chemistry-instruments.md#5-ft-ir-spectrometer-with-atr) | [Guide](../qc-equipment-visual-guide.md#45-ft-ir-spectrometer-with-atr) |
| 6 | ICP-MS | [14 scripts](01-chemistry-instruments.md#6-icp-ms) | [Guide](../qc-equipment-visual-guide.md#46-icp-ms) |
| 7 | TOC analyser | [11 scripts](01-chemistry-instruments.md#7-toc-analyser) | [Guide](../qc-equipment-visual-guide.md#47-toc-analyser) |
| 8 | pH meter | [9 scripts](02-physical-instruments.md#8-ph-meter) | [Guide](../qc-equipment-visual-guide.md#51-ph-meter) |
| 9 | Karl Fischer titrator | [10 scripts](02-physical-instruments.md#9-karl-fischer-titrator) | [Guide](../qc-equipment-visual-guide.md#52-karl-fischer-titrator) |
| 10 | Freezing point osmometer | [8 scripts](02-physical-instruments.md#10-freezing-point-osmometer) | [Guide](../qc-equipment-visual-guide.md#53-freezing-point-osmometer) |
| 11 | Analytical balance | [11 scripts](02-physical-instruments.md#11-analytical-balance) | [Guide](../qc-equipment-visual-guide.md#54-analytical-balance) |
| 12 | Moisture analyser (loss on drying) | [7 scripts](02-physical-instruments.md#12-moisture-analyser-loss-on-drying) | [Guide](../qc-equipment-visual-guide.md#55-moisture-analyser-loss-on-drying) |
| 13 | Rotational viscometer | [9 scripts](02-physical-instruments.md#13-rotational-viscometer) | [Guide](../qc-equipment-visual-guide.md#56-rotational-viscometer) |
| 14 | Dissolution tester | [13 scripts](03-tablet-testers.md#14-dissolution-tester) | [Guide](../qc-equipment-visual-guide.md#61-dissolution-tester) |
| 15 | Disintegration tester | [8 scripts](03-tablet-testers.md#15-disintegration-tester) | [Guide](../qc-equipment-visual-guide.md#62-disintegration-tester) |
| 16 | Tablet hardness tester | [8 scripts](03-tablet-testers.md#16-tablet-hardness-tester) | [Guide](../qc-equipment-visual-guide.md#63-tablet-hardness-tester) |
| 17 | Friability tester | [7 scripts](03-tablet-testers.md#17-friability-tester) | [Guide](../qc-equipment-visual-guide.md#64-friability-tester) |
| 18 | Liquid particle counter (light obscuration) | [10 scripts](04-microbiology-and-particle-instruments.md#18-liquid-particle-counter-light-obscuration) | [Guide](../qc-equipment-visual-guide.md#71-liquid-particle-counter-light-obscuration) |
| 19 | Endotoxin reader (LAL test) | [12 scripts](04-microbiology-and-particle-instruments.md#19-endotoxin-reader-lal-test) | [Guide](../qc-equipment-visual-guide.md#72-endotoxin-reader-lal-test) |
| 20 | Sterility test pump and canisters | [11 scripts](04-microbiology-and-particle-instruments.md#20-sterility-test-pump-and-canisters) | [Guide](../qc-equipment-visual-guide.md#73-sterility-test-pump-and-canisters) |
| 21 | Microbial air sampler and plates | [10 scripts](04-microbiology-and-particle-instruments.md#21-microbial-air-sampler-and-plates) | [Guide](../qc-equipment-visual-guide.md#74-microbial-air-sampler-and-plates) |
| 22 | Airborne particle counter | [10 scripts](04-microbiology-and-particle-instruments.md#22-airborne-particle-counter) | [Guide](../qc-equipment-visual-guide.md#75-airborne-particle-counter) |
| 23 | Microbiological incubator | [10 scripts](04-microbiology-and-particle-instruments.md#23-microbiological-incubator) | [Guide](../qc-equipment-visual-guide.md#76-microbiological-incubator) |
| 24 | Biosafety cabinet (Class II) | [11 scripts](04-microbiology-and-particle-instruments.md#24-biosafety-cabinet-class-ii) | [Guide](../qc-equipment-visual-guide.md#77-biosafety-cabinet-class-ii) |
| 25 | Light microscope | [9 scripts](04-microbiology-and-particle-instruments.md#25-light-microscope) | [Guide](../qc-equipment-visual-guide.md#78-light-microscope) |
| 26 | Stability chamber | [13 scripts](05-stability-chamber.md#26-stability-chamber) | [Guide](../qc-equipment-visual-guide.md#81-stability-chamber) |
## 13. Self-check questions

1. A new balance shows the right weight on day one. Why is it still not qualified?
2. Which step finds out that the wrong model was delivered?
3. Why is a stability chamber mapped empty *and* loaded?
4. The service engineer writes "OK" for all tests. What is missing?
5. An HPLC lamp was replaced. Which OQ tests do you repeat?
6. Why must a sterility test have both growth promotion and negative controls?

## 14. Full forms (all pages and the picture guide)

| Short | Full form |
|---|---|
| 4Qs | Four Qualifications: DQ, IQ, OQ and PQ |
| AAS | Atomic Absorption Spectrophotometry (or Spectrophotometer) |
| AISQ | Analytical Instrument and System Qualification (proposed new name of USP <1058>) |
| amu | Atomic Mass Unit |
| APC | Airborne Particle Counter |
| ATR | Attenuated Total Reflectance |
| AU, mAU | Absorbance Unit, Milli-Absorbance Unit |
| BET | Bacterial Endotoxins Test |
| BMBL | Biosafety in Microbiological and Biomedical Laboratories (a handbook) |
| BSC | Biosafety Cabinet |
| CAPA | Corrective Action and Preventive Action |
| CDC | Centers for Disease Control and Prevention (United States) |
| CDS | Chromatography Data System |
| CFR | Code of Federal Regulations (United States) |
| CFU | Colony Forming Unit |
| CGMP | Current Good Manufacturing Practice |
| cP | Centipoise, a unit of viscosity (1 cP = 1 mPa·s) |
| CSE | Control Standard Endotoxin |
| CV, %CV | Coefficient of Variation (the same as RSD) |
| d50 | The particle size that an air sampler catches with 50 % efficiency |
| DAD | Diode Array Detector |
| DMF | Dimethylformamide |
| DNA | Deoxyribonucleic Acid |
| DQ | Design Qualification |
| EDQM | European Directorate for the Quality of Medicines and HealthCare |
| ELISA | Enzyme-Linked Immunosorbent Assay |
| EMA | European Medicines Agency |
| EN | European Standard (from the German and French "Europäische Norm, Norme Européenne") |
| EU | European Union. In an endotoxin result, EU means Endotoxin Unit |
| FAT | Factory Acceptance Test |
| FDA | Food and Drug Administration (United States) |
| FID | Flame Ionisation Detector |
| fpm | Feet Per Minute (100 fpm = 0.51 m/s) |
| FTIR, FT-IR | Fourier Transform Infrared |
| FTM | Fluid Thioglycollate Medium |
| GC | Gas Chromatography |
| GC-FID | Gas Chromatography with a Flame Ionisation Detector |
| GMP | Good Manufacturing Practice |
| HEPA | High Efficiency Particulate Air (filter) |
| HPLC | High-Performance Liquid Chromatography |
| HS | Headspace |
| ICH | International Council for Harmonisation of Technical Requirements for Pharmaceuticals for Human Use |
| ICP-MS | Inductively Coupled Plasma-Mass Spectrometry |
| ID | Identification (number) |
| IOPQ, IOQ | Installation, Operational and Performance Qualification in one document (IOQ: without PQ) |
| IQ | Installation Qualification |
| ISO | International Organization for Standardization |
| IT | Information Technology |
| KCl | Potassium Chloride |
| KF | Karl Fischer (a person's name, not an acronym) |
| LAL | Limulus Amebocyte Lysate |
| LC | Liquid Chromatography |
| LC-MS | Liquid Chromatography-Mass Spectrometry |
| LIMS | Laboratory Information Management System |
| LOD | Loss on Drying. In method validation, LOD means Limit of Detection |
| LRW | LAL Reagent Water (endotoxin-free water) |
| MIT | Massachusetts Institute of Technology |
| mOsm/kg | Milliosmole per Kilogram |
| m/z | Mass-to-Charge Ratio |
| N | Newton, the unit of force |
| NIH | National Institutes of Health (United States) |
| NIST | National Institute of Standards and Technology (United States) |
| NSF | An American standards organisation; the name comes from National Sanitation Foundation |
| OMCL | Official Medicines Control Laboratory |
| OOS | Out of Specification |
| OQ | Operational Qualification |
| PAO | Polyalphaolefin, an oil used to test HEPA filters |
| PCR | Polymerase Chain Reaction |
| pH | Usually read as Potential of Hydrogen |
| Ph. Eur. | European Pharmacopoeia |
| PM | Preventive Maintenance |
| PMDA | Pharmaceuticals and Medical Devices Agency (Japan) |
| ppb, ppm | Parts Per Billion, Parts Per Million |
| PQ | Performance Qualification |
| psi | Pound-force per Square Inch, a unit of pressure |
| PVT | Performance Verification Test |
| QA | Quality Assurance |
| QC | Quality Control |
| Q-TOF | Quadrupole Time-Of-Flight |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RH | Relative Humidity |
| rpm | Revolutions Per Minute |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| SAT | Site Acceptance Test |
| SCDM | Soybean Casein Digest Medium |
| SD | Standard Deviation |
| SOP | Standard Operating Procedure |
| TOC | Total Organic Carbon |
| TOF | Time-Of-Flight |
| TRS | Technical Report Series (of the WHO) |
| UPLC | Ultra-Performance Liquid Chromatography |
| URS | User Requirement Specification |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |
| VWD | Variable Wavelength Detector |
| WFI | Water for Injection |
| WHO | World Health Organization |

**Codes in script numbers.** ALL = every instrument, SW = software, UV = UV-Vis, PH = pH meter, KF = Karl Fischer, OSM = osmometer, BAL = balance, LOD = moisture analyser (loss on drying), VISC = viscometer, DIS = dissolution, DT = disintegration tester, HARD = hardness, FRI = friability, LPC = liquid particle counter, LAL = endotoxin reader, STER = sterility test pump, MAS = microbial air sampler, APC = airborne particle counter, INC = incubator, BSC = biosafety cabinet, MIC = microscope, STAB = stability chamber.

## Resources

Read on 30 and 31 Dec 2026.

1. **European Commission, EU GMP Annex 15, Qualification and validation** (URS, DQ, FAT and SAT, IQ, OQ, PQ, change control, requalification). https://health.ec.europa.eu/document/download/7c6c5b3c-4902-46ea-b7ab-7608682fb68d_en
2. **Spectroscopy, Critical frameworks of analytical instrument qualification and computerised system validation** (4Qs model, groups A, B and C). https://www.spectroscopyonline.com/view/the-critical-frameworks-of-analytical-instrument-qualification-and-computerized-system-validation
3. **Lachman Consultants, Proposed update to USP on analytical instrument qualification** (proposed name and life-cycle approach). https://www.lachmanconsultants.com/2025/04/proposed-update-to-usp-on-analytical-instrument-qualification/
4. **Lab Manager, HPLC qualification under USP <1058> in practice** (status of the chapter in late 2026, what IQ, OQ and PQ contain). https://www.labmanager.com/hplc-qualification-under-usp-1058-analytical-instrument-qualification-in-practice-36323
5. **FDA, Guidance for Industry: Part 11, Electronic records; electronic signatures, scope and application** (audit trails, access, validation, record retention). https://fda.gov/media/75414/download

### General knowledge (verify before formal use)

- The common scripts in sections 6, 7 and 8, the example of a filled form, and sections 5, 9, 10 and 11, except the lines with a source number.
- Every limit marked "(typical)" on the instrument pages.
- The bakery example and the invented examples are for learning only.
