# Pen Assembly, Labelling, Packaging and Serialisation Line: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 7 · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

The label describes single-dose pens and vials and a multi-dose KwikPen, stored refrigerated [1]. The assembly line itself is not public, so this file describes a typical autoinjector/pen assembly and packaging line (general knowledge, see Resources).

---

## 1. Job

Turn filled, inspected cartridges or syringes into finished, labelled, serialised, boxed units that a patient can use, and prove each one is correct and traceable.

## 2. Place in the process

```mermaid
flowchart LR
    A["Inspected filled<br/>containers"] --> B["Pen / device<br/>assembly machine"] --> C["Function and<br/>dose-accuracy test"] --> D["Labelling"] --> E["Cartoning"] --> F["Serialisation:<br/>print and verify code"] --> G["Case packing<br/>and palletising"] --> H["Cold storage<br/>2-8 C"]
```

## 3. Anatomy and parts

```
 infeed ─► [part feeders: housing, plunger, spring, needle shield, cap]
        ─► [assembly stations: insert container, snap parts together, fit mechanism]
        ─► [test stations: force, dose, visual] ─► [reject gate] ─► outfeed
```

| Part | What it is | How it works | How it fails |
|---|---|---|---|
| **Part feeders (bowl feeders, magazines)** | Vibrating bowls and stacks of plastic parts | Orient and deliver parts to the pick-up position | Jams, wrong orientation |
| **Pick-and-place robots / servo handlers** | Servo motors with grippers or vacuum cups | Move parts to exact positions repeatedly | Wear, vacuum leaks |
| **Rotary or linear indexing transport** | A table or belt that moves carriers station to station | Each carrier (nest) holds one device | Misindexing |
| **Press and snap-fit units** | Servo presses | Push parts together with a controlled force and distance | Over/under force |
| **Dose-setting / dial test rigs** | Mechanical drivers with torque sensors | Turn the dose knob and measure torque | Sensor drift |
| **Vision systems** | Cameras with lighting | Check part presence, orientation, label position | Lighting changes |
| **Labeller** | Label dispenser, peel plate, web drive, applicator | Peels label from web and applies to device | Label skew, adhesive issues |
| **Cartoner** | Folds and fills cartons; inserts leaflet | Magazines of cartons, pushers insert units | Jams |
| **Printer / verifier** | Inkjet or laser coder with camera | Prints lot, expiry and a unique serial code, then reads it back | Smudge, poor contrast |
| **Case packer and palletiser** | Robot or gantry | Group cartons into cases and onto pallets | Mis-stacking |

## 4. Operating principle

Assembly is repeatable mechanics: parts must be in the right place with controlled force, and every step is checked automatically because a pen delivering the wrong dose is a patient-safety failure. Serialisation gives every pack a unique identity so it can be verified and traced through the supply chain (general knowledge; a US law, the Drug Supply Chain Security Act, requires product tracing, general knowledge).

## 5. One full run

```mermaid
flowchart TB
    A["Release of filled containers by QA"] --> B["Line clearance: remove old labels and parts"] --> C["Assemble device"] --> D["Test force and dose function"] --> E{"Pass?"}
    E -->|"no"| R["Reject and count"]
    E -->|"yes"| F["Label with batch and expiry"] --> G["Insert into carton with leaflet"] --> H["Print and read serial code"] --> I{"Code readable and correct?"}
    I -->|"no"| R
    I -->|"yes"| J["Case pack, palletise, cold storage"]
```

**Line clearance** (removing labels and materials from the previous product so mix-ups cannot happen) is a key rule in packaging control. US rules for packaging and labelling operations require control of labelling issuance, examination of labels, and reconciliation of quantities. [2]

## 6. Connections

Electrical power, compressed air for pneumatics and grippers, vacuum for suction cups, network link to the line controller and to the serialisation server, which holds the code database. Signals pass between PLCs, the printer and verifier, and the batch record system.

## 7. Instrumentation

### 7.1 Press force and position
**Station 1 physical quantity:** force pushing a part (newtons) and position (mm). **Station 2 sensing:** a **load cell or piezoelectric force sensor** converts force to a small electrical signal; the physics is strain on a bridge circuit (chain explained in the [lyophiliser file's load cell section](freeze-dryer.md) and the [compounding file](compounding-vessel-and-sterilising-filter.md), Section 7.1). Position comes from a **servo encoder** that counts shaft rotation (optical disc with slots, light on and off pulses). **Stations 3–5:** amplifier and digitiser. **Station 6:** controller compares the force-position curve with a stored "good" window. **Station 7:** screen shows the curve and pass/fail. **Station 8 (action):** if outside window, the reject gate fires; the servo drive changes motor current to change force.

### 7.2 Torque (dial and click tests)
A **reaction torque transducer** (strain gauge on a shaft) gives torque; same bridge chain; limits set from the device specification (general knowledge).

### 7.3 Vision
CMOS camera → digitised image → software checks → screen shows image and result → reject gate.

### 7.4 Barcode / 2D code verification
A camera or laser scanner reads the printed code; software checks the code's content against the serialisation database and grades print quality (general knowledge). Mismatch triggers reject and an alarm.

### 7.5 Presence and position sensors
Photoelectric (light beam broken by a part), inductive (metal detection) or capacitive sensors give simple on/off signals to the PLC as 24 V digital inputs.

### 7.6 Weight check (checkweigher)
A load cell under the belt weighs the full carton; wrong weight shows a missing leaflet or device.

### 7.7 Temperature and humidity of the packaging hall
RTD and humidity sensors with trend recording for environmental conditions (general knowledge); the product must not sit out of its storage temperature for longer than validated.

## 8. Control

Recipe-based PLC control; user levels (operator, supervisor, maintenance); electronic records; audit trails. Changes to inspection thresholds or recipe require approval. Packaging control records need to show label reconciliation and quality checks. [2][3]

## 9. Cleaning, changeover and maintenance

Format change parts for each strength and pack size; line clearance at every changeover; lubrication of mechanics; calibration of force, torque and weight sensors; periodic verification with reference "challenge" devices that are deliberately faulty to prove rejects work. [4]

## 10. Qualification and rules

Equipment qualification, calibration with traceable standards, validated serialisation, packaging and labelling controls [2], calibration [4], records [3], and regulatory device requirements for the combination product (general knowledge; the pen is a drug-device combination).

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| Wrong label on pack | Vision or reconciliation mismatch | Stop, clear line, investigate |
| Dose mechanism out of force window | Reject spikes | Check part lots and tooling |
| Unreadable serial code | Verifier rejects | Clean printer, check contrast |
| Missing leaflet | Checkweigher rejects | Fix feeder |
| Cold-chain excursion at pack-out | Temperature log | Quarantine, assess |

## 12. Variants and scale

Manual and semi-automatic assembly for small lots; high-speed lines produce many units per minute; vials use only labelling and cartoning without a pen mechanism; contract packagers can do this step.

## 13. Glossary

| Term | Meaning |
|---|---|
| **Line clearance** | Checking that the line holds nothing from the previous batch |
| **Serialisation** | Giving each pack a unique code |
| **Reconciliation** | Counting labels or units in and out to catch mix-ups |
| **Checkweigher** | A machine that weighs each pack |
| **Encoder** | A sensor that counts shaft rotation to give position |
| **Combination product** | A drug plus a device |

## 14. Self-check questions

1. Why is a force-versus-position curve better than a single force reading?
2. What is line clearance and which mistake does it prevent?
3. How does a checkweigher notice a missing leaflet?
4. What does a serialisation verifier compare the printed code to?
5. Trace a force reading from the press to the reject gate.

## 15. Resources

All pages read on 29 Nov 2026.

1. **US FDA, Mounjaro prescribing information**: presentations and storage. https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
2. **US eCFR, 21 CFR Part 211 Subpart G** (§ 211.122 labelling and packaging materials, § 211.130 packaging and labelling operations). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-G
3. **US eCFR, 21 CFR Part 211 Subpart J** (§ 211.188 batch records). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
4. **US eCFR, 21 CFR Part 211 Subpart D** (§ 211.68 automatic equipment; calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-D (note: this page could not be fetched by my tools, so the references to it rest on general knowledge of the rule, not a reading)

### General knowledge (verify before formal use)

- All assembly machine parts, sensor chains, serialisation law mention, drug-device combination remarks, failure modes, and the stations' descriptions.
- Lilly's actual pen assembly line is not public.
