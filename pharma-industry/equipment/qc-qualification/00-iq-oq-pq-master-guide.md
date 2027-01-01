# IQ, OQ and PQ: Master Guide for QC Equipment

*Qualification file · how it works, documents, shared test scripts · Written 31 Dec 2026, shortened 1 Jan 2027*

Before a QC (Quality Control) instrument may test a medicine, the company must prove on paper that it was installed correctly, that it works, and that it works for its real job. This proof is called **qualification**. This page explains the whole way and gives the 11 shared scripts, written once. The own scripts of each of the 26 instruments are in five more pages.

| Page | Instruments |
|---|---|
| [Chemistry Instruments](01-chemistry-instruments.md) | HPLC / UPLC system, LC-MS (mass spectrometer), Headspace gas chromatograph (GC-FID), UV-Vis spectrophotometer, FT-IR spectrometer with ATR, ICP-MS, TOC analyser |
| [Physical and Wet Chemistry Instruments](02-physical-instruments.md) | pH meter, Karl Fischer titrator, Freezing point osmometer, Analytical balance, Moisture analyser (loss on drying), Rotational viscometer |
| [Tablet and Capsule Testers](03-tablet-testers.md) | Dissolution tester, Disintegration tester, Tablet hardness tester, Friability tester |
| [Microbiology and Particle Instruments](04-microbiology-and-particle-instruments.md) | Liquid particle counter (light obscuration), Endotoxin reader (LAL test), Sterility test pump and canisters, Microbial air sampler and plates, Airborne particle counter, Microbiological incubator, Biosafety cabinet (Class II), Light microscope |
| [Stability Chamber](05-stability-chamber.md) | Stability chamber |

Together: 8 shared IQ and 3 shared OQ scripts on this page, plus 50 OQ and 27 PQ scripts for the 26 instruments. So one instrument needs 2 to 5 scripts of its own. [Find your instrument](#12-find-your-instrument).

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
| Flow from 0.5 to 2.0 mL/min within 2 % | Methods use this range | OQ-HPLC-1 |
| Column at 30 to 60 °C | Two methods run at 60 °C | OQ-HPLC-2 |
| Audit trail for all changes | Data integrity | OQ-3 |
| Resolution of impurity A and B at least 2.0 | Main stability method | PQ-HPLC-1 |

Test the range that *you* use, and not only the standard values of the service company [4].

## 5. What does a test script look like?

Every script has the same four parts: **objective, prerequisites, procedure, acceptance criteria**.

### One script for one function, not for one reading

- **Group** checks that use the same set-up and prove the same function. Flow, leak and gradient are all "pump performance", so they are one script with three acceptance criteria.
- **Separate** checks that need another set-up, another person or another day, such as empty and loaded mapping.
- **Write shared checks once.** Documents, utilities, calibration and data integrity are the same for every instrument.
- **Refer, do not repeat.** If a service report or an earlier script already proves a point, write its number.
- **Keep one result for each criterion.** If one fails, only that part is investigated and repeated.

### Closing steps for every script

These steps are the same each time, so the scripts do not repeat them.

1. Record the ID and calibration date of every test tool.
2. Write the actual result next to each acceptance criterion.
3. Attach the evidence, such as prints, curves, photos and certificates.
4. Write a deviation for each result that does not meet its criterion.
5. Mark pass or fail, and sign. A second person reviews and signs.

### Empty form

| Field | Fill in |
|---|---|
| Script number and version | |
| Title | |
| Objective | |
| Requirement in the URS | |
| Prerequisites; test tools with ID and calibration date | |
| Procedure | 1. ... 2. ... 3. ... |
| Acceptance criteria | |
| **Actual result** (the real value, not only "OK") | |
| Pass or fail | |
| Deviation number, if any | |
| Attachments | |
| Tester: name, signature, date | |
| Reviewer: name, signature, date | |

### The same form, filled in (invented example)

| Field | Example |
|---|---|
| Script | OQ-HPLC-2, version 1, Temperature verification (column oven part) |
| Objective | Show that the oven is right at the temperatures we use |
| Requirement | URS 3.2: 30 to 60 °C |
| Test tool | Thermometer TH-017, certificate valid to 30 Sep 2027 |
| Procedure | 1. Probe at the column position. 2. Set 40.0 °C. 3. Wait until steady. 4. Read ten times, once a minute. |
| Acceptance criterion | Mean within 2.0 °C of 40.0 °C, change 1.0 °C or less |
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

## 6. Shared IQ scripts

For a simple instrument (group A or B), IQ-1 to IQ-7 fit on one checklist.

#### IQ-1: Documentation verification

**Objective:** To verify that the instrument's documents are complete and can be found.

**Prerequisites:** Purchase order, URS and document list.

**Procedure:**

1. List the manual, declaration of conformity, factory test report, drawings and certificates with number, version and storage place.
2. Check that each one belongs to this model and serial number.

**Acceptance criteria:**

- All required documents are present, are the right version and match the instrument

#### IQ-2: SOP verification

**Objective:** To verify that every needed SOP (Standard Operating Procedure) exists, is approved and fits this instrument.

**Prerequisites:** List of activities: use, cleaning, calibration, maintenance, data. Access to the document system.

**Procedure:**

1. Find the SOP for each activity. Record its number, version, status and effective date.
2. Take the operation SOP to the instrument and follow it step by step without a sample.
3. Look for open change requests and draft SOPs.

**Acceptance criteria:**

- One approved and effective SOP for each activity, or a draft that QA allows in writing for the qualification
- Each step of the SOP fits the instrument

#### IQ-3: SOP training verification

**Objective:** To verify that each person was trained on the current SOP version before doing the work.

**Prerequisites:** SOP verification passed. List of persons and their tasks, also of a service company. Access to the training records.

**Procedure:**

1. List each person, the task and the SOPs needed for it.
2. Compare the version and date in each training record with the current SOP.
3. Compare the names with the signature log. Training on the protocol itself is recorded there, separately.
4. If a training is missing, stop this person's work, train first and write a discrepancy.

**Acceptance criteria:**

- Every person was trained on the current version before the first task

#### IQ-4: Component and physical installation verification

**Objective:** To verify that the right instrument is installed correctly and is undamaged.

**Prerequisites:** Packing list, drawing from the manual.

**Procedure:**

1. Compare every part with the purchase order and look for damage.
2. Record maker, model, serial number, firmware, internal ID and location.
3. Check assembly, cables and tubes against the drawing.
4. Check covers, emergency stop and warning labels.
5. Switch it on and let the self test run.

**Acceptance criteria:**

- All parts are present, undamaged and installed as drawn
- Safety parts are in place
- Self test passes without an error

#### IQ-5: Utilities and environment verification

**Objective:** To verify that power, supplies and room meet the maker's requirements.

**Prerequisites:** Calibrated multimeter, thermometer and hygrometer; site guide of the maker.

**Procedure:**

1. Measure voltage and record circuit, fuse and emergency power.
2. Check type, quality and pressure of gas and water, leak-test the connections, and check exhaust and waste. Write "not applicable" with a reason if a supply is not used.
3. Record room temperature and humidity for one working day.
4. Check bench, level, free space, sun, draught and vibration.

**Acceptance criteria:**

- Every supply and room value is within the maker's limits
- No leak

#### IQ-6: Asset induction and preventive maintenance verification

**Objective:** To verify that the instrument is in the equipment system and will be maintained on time.

**Prerequisites:** ID number, maintenance plan.

**Procedure:**

1. Find the instrument in the asset system and compare the entry with the real one.
2. Check that maintenance tasks, interval and next date are entered.

**Acceptance criteria:**

- Entry is correct and the maintenance is scheduled

#### IQ-7: Critical instrument calibration verification

**Objective:** To verify that all built-in sensors that affect the result are calibrated.

**Prerequisites:** List of critical sensors, certificates.

**Procedure:**

1. Match each sensor with its certificate by serial number.
2. Check calibration date, next date, tested range and result.
3. Check that the next calibration is scheduled.

**Acceptance criteria:**

- All critical sensors are in date, traceable to a national standard and calibrated over the range you use

#### IQ-8: Software installation verification

**Objective:** To verify that the approved software is installed correctly. Only for instruments with a computer.

**Prerequisites:** Installation guide, administrator account.

**Procedure:**

1. Record software name, version, licence, computer name and operating system.
2. Run the maker's file check, if there is one.
3. Check that every module is connected and that date, time and time zone are right.

**Acceptance criteria:**

- Version is the approved one
- File check passes, all modules are online

---

## 7. Shared OQ scripts

OQ-2 and OQ-3 apply only to instruments with a computer or stored records. FDA (Food and Drug Administration) guidance on 21 CFR Part 11 (Title 21 of the Code of Federal Regulations, the American rule for electronic records) asks for access only for authorised people, and recommends audit trails based on a written risk assessment [5]. If several instruments use the same software, test OQ-3 once for the software and refer to that report (typical).

#### OQ-1: Equipment functionality verification

**Objective:** To verify that controls, safety stops and alarms work. Measured performance is tested in the instrument's own scripts.

**Prerequisites:** IQ passed. List of functions from the manual.

**Procedure:**

1. Operate each control, display and mode that you will use.
2. Trigger each safety stop and interlock that the manual allows you to test.
3. Trigger each alarm.

**Acceptance criteria:**

- Each function, stop and alarm reacts as the manual describes

#### OQ-2: Power loss and recovery verification

**Objective:** To verify that settings and data survive a power cut. Only for instruments with stored settings or a computer.

**Prerequisites:** OQ-1 passed. Settings recorded. The maker allows the test.

**Procedure:**

1. Cut the power during a test run, as the protocol allows.
2. Wait for the set time, then restore it.
3. Compare all settings and data with those before.
4. For a networked system, repeat with the network cable.

**Acceptance criteria:**

- Restarts safely with the same settings
- No data are lost, or the loss is clearly shown

#### OQ-3: Data integrity and security verification

**Objective:** To verify that electronic records are complete, protected and traceable. Only for instruments that store records.

**Prerequisites:** One test user for each role, a known data set, IT support for the backup.

**Procedure:**

1. **Access:** log in with a right password, a wrong password and a blocked user. Check password rules and automatic lock.
2. **Roles:** as analyst, try to delete a result, change a method and change the clock.
3. **Audit trail:** change one value and read the entry. Try to switch the audit trail off.
4. **Signature:** sign a result, then change it.
5. **Raw data:** do one normal, one stopped and one failed run and find all three.
6. **Calculation:** compare one result and its printed report with a hand calculation.
7. **Backup:** back up, remove and restore the test data.

**Acceptance criteria:**

- Only known users enter; analysts cannot delete data or change rules
- Audit trail shows who, when, old value, new value and reason, and users cannot switch it off
- The signature shows name, date, time and meaning, and is no longer valid after a change
- All three runs are stored
- Calculation and report agree to the last reported digit
- Restored data are complete and can be read

---

## 8. PQ and release

There is no shared PQ script, because PQ is the real job and every instrument has another one. Most instruments need one PQ script, done by two analysts with the approved SOP only.

After PQ, QA checks that all scripts passed and all deviations are closed. Then QA signs the report, and the label "Qualified, next due ..." goes on the instrument.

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

| No. | Instrument | Own scripts | Picture and video |
|---|---|---|---|
| 1 | HPLC / UPLC system | [4 OQ, 1 PQ](01-chemistry-instruments.md#1-hplc--uplc-system) | [Guide](../qc-equipment-visual-guide.md#41-hplc--uplc-system) |
| 2 | LC-MS (mass spectrometer) | [2 OQ, 1 PQ](01-chemistry-instruments.md#2-lc-ms-mass-spectrometer) | [Guide](../qc-equipment-visual-guide.md#42-lc-ms-mass-spectrometer) |
| 3 | Headspace gas chromatograph (GC-FID) | [3 OQ, 1 PQ](01-chemistry-instruments.md#3-headspace-gas-chromatograph-gc-fid) | [Guide](../qc-equipment-visual-guide.md#43-headspace-gas-chromatograph-gc-fid) |
| 4 | UV-Vis spectrophotometer | [3 OQ, 1 PQ](01-chemistry-instruments.md#4-uv-vis-spectrophotometer) | [Guide](../qc-equipment-visual-guide.md#44-uv-vis-spectrophotometer) |
| 5 | FT-IR spectrometer with ATR | [2 OQ, 1 PQ](01-chemistry-instruments.md#5-ft-ir-spectrometer-with-atr) | [Guide](../qc-equipment-visual-guide.md#45-ft-ir-spectrometer-with-atr) |
| 6 | ICP-MS | [2 OQ, 1 PQ](01-chemistry-instruments.md#6-icp-ms) | [Guide](../qc-equipment-visual-guide.md#46-icp-ms) |
| 7 | TOC analyser | [2 OQ, 1 PQ](01-chemistry-instruments.md#7-toc-analyser) | [Guide](../qc-equipment-visual-guide.md#47-toc-analyser) |
| 8 | pH meter | [2 OQ, 1 PQ](02-physical-instruments.md#8-ph-meter) | [Guide](../qc-equipment-visual-guide.md#51-ph-meter) |
| 9 | Karl Fischer titrator | [2 OQ, 1 PQ](02-physical-instruments.md#9-karl-fischer-titrator) | [Guide](../qc-equipment-visual-guide.md#52-karl-fischer-titrator) |
| 10 | Freezing point osmometer | [1 OQ, 1 PQ](02-physical-instruments.md#10-freezing-point-osmometer) | [Guide](../qc-equipment-visual-guide.md#53-freezing-point-osmometer) |
| 11 | Analytical balance | [1 OQ, 1 PQ](02-physical-instruments.md#11-analytical-balance) | [Guide](../qc-equipment-visual-guide.md#54-analytical-balance) |
| 12 | Moisture analyser (loss on drying) | [1 OQ, 1 PQ](02-physical-instruments.md#12-moisture-analyser-loss-on-drying) | [Guide](../qc-equipment-visual-guide.md#55-moisture-analyser-loss-on-drying) |
| 13 | Rotational viscometer | [2 OQ, 1 PQ](02-physical-instruments.md#13-rotational-viscometer) | [Guide](../qc-equipment-visual-guide.md#56-rotational-viscometer) |
| 14 | Dissolution tester | [2 OQ, 1 PQ](03-tablet-testers.md#14-dissolution-tester) | [Guide](../qc-equipment-visual-guide.md#61-dissolution-tester) |
| 15 | Disintegration tester | [1 OQ, 1 PQ](03-tablet-testers.md#15-disintegration-tester) | [Guide](../qc-equipment-visual-guide.md#62-disintegration-tester) |
| 16 | Tablet hardness tester | [2 OQ, 1 PQ](03-tablet-testers.md#16-tablet-hardness-tester) | [Guide](../qc-equipment-visual-guide.md#63-tablet-hardness-tester) |
| 17 | Friability tester | [1 OQ, 1 PQ](03-tablet-testers.md#17-friability-tester) | [Guide](../qc-equipment-visual-guide.md#64-friability-tester) |
| 18 | Liquid particle counter (light obscuration) | [2 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#18-liquid-particle-counter-light-obscuration) | [Guide](../qc-equipment-visual-guide.md#71-liquid-particle-counter-light-obscuration) |
| 19 | Endotoxin reader (LAL test) | [2 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#19-endotoxin-reader-lal-test) | [Guide](../qc-equipment-visual-guide.md#72-endotoxin-reader-lal-test) |
| 20 | Sterility test pump and canisters | [1 OQ, 2 PQ](04-microbiology-and-particle-instruments.md#20-sterility-test-pump-and-canisters) | [Guide](../qc-equipment-visual-guide.md#73-sterility-test-pump-and-canisters) |
| 21 | Microbial air sampler and plates | [1 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#21-microbial-air-sampler-and-plates) | [Guide](../qc-equipment-visual-guide.md#74-microbial-air-sampler-and-plates) |
| 22 | Airborne particle counter | [2 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#22-airborne-particle-counter) | [Guide](../qc-equipment-visual-guide.md#75-airborne-particle-counter) |
| 23 | Microbiological incubator | [3 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#23-microbiological-incubator) | [Guide](../qc-equipment-visual-guide.md#76-microbiological-incubator) |
| 24 | Biosafety cabinet (Class II) | [2 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#24-biosafety-cabinet-class-ii) | [Guide](../qc-equipment-visual-guide.md#77-biosafety-cabinet-class-ii) |
| 25 | Light microscope | [1 OQ, 1 PQ](04-microbiology-and-particle-instruments.md#25-light-microscope) | [Guide](../qc-equipment-visual-guide.md#78-light-microscope) |
| 26 | Stability chamber | [3 OQ, 1 PQ](05-stability-chamber.md#26-stability-chamber) | [Guide](../qc-equipment-visual-guide.md#81-stability-chamber) |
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

**Codes in script numbers.** No letters (IQ-1, OQ-1) = shared by every instrument, UV = UV-Vis, PH = pH meter, KF = Karl Fischer, OSM = osmometer, BAL = balance, LOD = moisture analyser (loss on drying), VISC = viscometer, DIS = dissolution, DT = disintegration tester, HARD = hardness, FRI = friability, LPC = liquid particle counter, LAL = endotoxin reader, STER = sterility test pump, MAS = microbial air sampler, APC = airborne particle counter, INC = incubator, BSC = biosafety cabinet, MIC = microscope, STAB = stability chamber.

## Resources

Read on 30 and 31 Dec 2026.

1. **European Commission, EU GMP Annex 15, Qualification and validation** (URS, DQ, FAT and SAT, IQ, OQ, PQ, change control, requalification). https://health.ec.europa.eu/document/download/7c6c5b3c-4902-46ea-b7ab-7608682fb68d_en
2. **Spectroscopy, Critical frameworks of analytical instrument qualification and computerised system validation** (4Qs model, groups A, B and C). https://www.spectroscopyonline.com/view/the-critical-frameworks-of-analytical-instrument-qualification-and-computerized-system-validation
3. **Lachman Consultants, Proposed update to USP on analytical instrument qualification** (proposed name and life-cycle approach). https://www.lachmanconsultants.com/2025/04/proposed-update-to-usp-on-analytical-instrument-qualification/
4. **Lab Manager, HPLC qualification under USP <1058> in practice** (status of the chapter in late 2026, what IQ, OQ and PQ contain). https://www.labmanager.com/hplc-qualification-under-usp-1058-analytical-instrument-qualification-in-practice-36323
5. **FDA, Guidance for Industry: Part 11, Electronic records; electronic signatures, scope and application** (audit trails, access, validation, record retention). https://fda.gov/media/75414/download

### General knowledge (verify before formal use)

- The shared scripts in sections 6 and 7, section 8, the example of a filled form, and sections 5, 9, 10 and 11, except the lines with a source number.
- Every limit marked "(typical)" on the instrument pages.
- The bakery example and the invented examples are for learning only.
