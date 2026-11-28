# 02 · Departments in a Pharmaceutical Manufacturing Organisation

*Domain: pharma manufacturing · Level: foundations, in depth · Written 28 Nov 2026 · Builds on [01-pharma-industry-overview.md](01-pharma-industry-overview.md)*

Numbers in square brackets, like [1], point to the Resources section at the end. Anything not tied to a numbered source is general industry knowledge, and the Resources section says which parts those are.

---

## Contents

1. [The core idea: separate the people who make from the people who approve](#1-the-core-idea)
2. [The organisation at a glance](#2-the-organisation-at-a-glance)
3. [Each department in depth](#3-each-department-in-depth)
4. [The quality unit: authority, independence, and what it can stop](#4-the-quality-unit)
5. [How the departments hand work to each other](#5-how-the-departments-hand-work-to-each-other)
6. [Documentation: who owns which record](#6-documentation-who-owns-which-record)
7. [People: qualifications, training, hygiene](#7-people-qualifications-training-and-hygiene)
8. [The quality system that ties it together (ICH Q10)](#8-the-quality-system-that-ties-it-together)
9. [Contract manufacturing: when part of the organisation belongs to someone else](#9-contract-manufacturing)
10. [How real organisations vary](#10-how-real-organisations-vary)
11. [Glossary](#11-glossary)
12. [Self-check questions](#12-self-check-questions)
13. [Resources](#13-resources)

---

## 1. The core idea

A pharmaceutical factory is organised around one rule: **the people who make the product must not be the only people who decide whether it is good enough to sell.**

You can see this rule written into law in both major regulatory systems:

- In the United States, the CGMP regulation for finished drugs (21 CFR Part 211) requires a **quality control unit** with "the responsibility and authority to approve or reject" components, containers, closures, in-process materials, packaging and labelling materials, and drug products. [1]
- In the European Union, EU GMP Chapter 2 states that "the heads of Production and Quality Control must be independent from each other." [7]

Every department described below exists either to **make** the product, to **support** making it (equipment, materials, people, safety), or to **check and approve** it. Learning which of the three a department does tells you most of what you need to know about how it behaves.

| Role | Departments |
|---|---|
| Make | Production / Operations |
| Support | Engineering and Maintenance, Warehouse and Supply Chain, Validation and Technical Services, EHS, Regulatory Affairs |
| Check and approve | Quality Control (QC) and Quality Assurance (QA), together often called the quality unit |

---

## 2. The organisation at a glance

```
                     Site Head / General Manager
                                 │
   ┌──────────────┬──────────────┼───────────────┬───────────────┬──────────────┐
   │              │              │               │               │              │
Production    Quality Unit   Engineering &   Supply Chain &   Technical /     Regulatory
/ Operations  (QA + QC)      Maintenance     Warehouse        Validation      Affairs
                                                              (MS&T)
                                      EHS (Environment, Health & Safety)
```

Where each function reports varies by company, but the quality unit is normally set up so that its approval decisions are not controlled by production management. Section 4 explains why.

Titles also vary. What the FDA regulation calls the "quality control unit" is, in everyday industry language, usually the **quality unit**: QA and QC together. Always check how a particular company uses the words.

---

## 3. Each department in depth

### 3.1 Production / Operations

**Purpose.** Carry out the manufacturing process exactly as it was approved, and record that it was done.

**What the department does.**
- Executes the approved manufacturing and packaging instructions for each batch. US rules require written production and process control procedures, approved by the quality control unit, followed and "documented at the time of performance." If anything departs from the written procedure, "any deviation from the written procedures shall be recorded and justified." [4]
- Performs or arranges the in-process checks the procedures call for. Written procedures must describe the in-process controls and tests on samples from each batch to assure uniformity. The regulation gives examples such as tablet or capsule weight variation, disintegration time, adequacy of mixing, dissolution time and rate, clarity, completeness or pH of solutions, and bioburden testing. [4]
- Calculates and records yield. Actual yields and percentages of theoretical yield are determined at the end of each appropriate phase, and a second person independently verifies the calculation (or one person verifies it if automated equipment did the calculation). [4]
- Keeps rejected in-process material identified and in quarantine so it cannot be used by mistake. [4]
- Does not reprocess a failed batch on its own authority: "Reprocessing shall not be performed without the review and approval of the quality control unit." [4]

**Typical roles** (general knowledge): production operators, line leaders or supervisors, shift managers, production planners, head of production.

**Under EU rules**, the head of Production is a named key post. That person ensures products are produced and stored to the required quality, approves the production instructions, ensures production records are evaluated and signed, ensures the department's premises and equipment are qualified and maintained, ensures the right validations are done, and ensures initial and continuing training of department staff. [7]

**Works closely with:** QA (approvals, deviations), QC (in-process samples), Warehouse (materials in, finished goods out), Engineering (equipment).

### 3.2 Quality Control (QC)

**Purpose.** Generate trustworthy test data about materials and products.

**What the department does.**
- Tests incoming materials, in-process samples, finished product, and stability samples.
- Writes and uses laboratory specifications, sampling plans and test procedures. US rules say these are drafted by the appropriate organisational unit and reviewed and approved by the quality control unit, and the same applies to changes. [5]
- Confirms, for every batch, "satisfactory conformance to final specifications," including the identity and strength of each active ingredient, before release. [5]
- Establishes and documents the accuracy, sensitivity, specificity and reproducibility of its test methods. [5]
- Calibrates instruments and gauges on a written schedule, and does not use any that fail their specifications. [5]
- Runs the **stability programme**. The written programme's results are used "in determining appropriate storage conditions and expiration dates," tested in the same container-closure system used for marketing. [5]
- Keeps **reserve samples**: for active ingredients, at least twice the quantity needed for all required tests (excluding sterility and pyrogen tests), retained for one year after the expiration date of the last lot that used them (longer in some cases). Retained drug product samples must be examined visually at least once a year for signs of deterioration. [5]
- Keeps complete laboratory records, which a second person reviews for accuracy and compliance. Records include sample identification, methods, weights, raw data, calculations, results against standards, and analyst initials and dates. [6]
- Handles special tests where the product type demands them: sterility and pyrogen testing, particulate checks for ophthalmic ointments, release-rate testing for controlled-release forms. [5]

**Typical roles** (general knowledge): analysts (chemists, microbiologists), reviewers, stability coordinators, QC manager, head of QC.

**Under EU rules**, the head of Quality Control is a key post responsible for approving or rejecting starting materials, packaging materials, intermediates, bulk and finished products, approving specifications, sampling instructions and test methods, and overseeing contract analysts. [7]

### 3.3 Quality Assurance (QA)

**Purpose.** Make sure the whole system works, and decide, with authority, whether materials and batches may be used or released.

**What the department does.**
- Approves the procedures and specifications that affect identity, strength, quality and purity. [1]
- Reviews and approves production and control records before a batch is released or distributed. If there is an "unexplained discrepancy" or a batch fails to meet specifications, it must be "thoroughly investigated, whether or not the batch has already been distributed," and the investigation must extend to other batches or products that may be associated with the same failure. The investigation and its conclusions and follow-up must be recorded. [6]
- Reviews records to confirm errors were fully investigated. [1]
- Approves or rejects drugs manufactured, processed, packed or held under contract by another company. [1]
- Reviews customer complaints. Written complaint procedures must exist, quality control must review any complaint that may involve failure to meet a specification, and each complaint is recorded in a file kept at least one year after the product's expiration date. [6]
- Oversees the quality system: deviations, corrective and preventive actions (CAPA), change control, audits, training programmes, supplier qualification, and management review (Section 8). Under EU rules these shared quality duties include approval of suppliers, approving and monitoring contract manufacturers, retention of records, training and management review. [7]

**Typical roles** (general knowledge): QA specialists, batch record reviewers, documentation controllers, auditors, validation reviewers, QA manager, head of quality.

**QA versus QC in one sentence.** QC produces the *test evidence*; QA owns the *system and the decision* that the product was made correctly. In small organisations one team may do both, and in the US regulation both functions sit inside the single "quality control unit."

### 3.4 Engineering and Maintenance

**Purpose.** Keep buildings, utilities and equipment fit for use, reliable and under control.

**What the department does.**
- Designs, installs and maintains the buildings and facilities. US rules require buildings of suitable size, construction and location to permit cleaning and maintenance and to prevent mix-ups and contamination, with defined areas and adequate lighting, ventilation, plumbing, sewage and refuse disposal, washing facilities, sanitation and maintenance in "a good state of repair." For aseptic processing the regulation calls for an air supply filtered through high-efficiency particulate air (HEPA) filters under positive pressure. [2]
- Controls air quality: ventilation must control air pressure, microorganisms, dust, humidity and temperature as appropriate. Potable water must be supplied under continuous positive pressure. [2]
- Maintains production and laboratory equipment, including preventive maintenance and calibration (general knowledge; US equipment requirements are in 21 CFR 211 Subpart D, §§ 211.63–211.72 [see Resources note on Subpart D]).
- Supports qualification of equipment and utilities together with the Validation team (Section 3.7).

**Typical roles** (general knowledge): maintenance technicians, automation and instrument engineers, utilities operators (water, compressed air, HVAC), facilities engineers, calibration technicians, head of engineering.

**Works closely with:** Production (breakdowns, planned maintenance), QA (change control on any equipment change), Validation.

### 3.5 Warehouse and Supply Chain

**Purpose.** Make sure the right materials arrive, are held safely and are only used when approved.

**What the department does.**
- Receives and identifies materials under written procedures for receipt, identification, storage, handling, sampling, testing, and approval or rejection. Materials must be "handled and stored in a manner to prevent contamination," and each lot is identified as to its status. [3]
- Examines incoming containers for labelling, damage, broken seals and contamination, and keeps untested materials in **quarantine** until they are tested or examined and released. [3]
- Releases materials to production only after the quality control unit has approved the lot (sampling, at least one identity test per component, approval or rejection). [3]
- Rotates stock so the oldest approved stock is used first, and arranges retesting of materials stored for long periods or exposed to adverse conditions, with re-approval by quality. [3]
- Plans production schedules and material requirements, manages inventory, and handles shipping of finished goods (general knowledge). Distribution is further governed by Good Distribution Practice (see file 01).

**Typical roles** (general knowledge): warehouse operators, dispensing (weighing) staff, inventory controllers, demand and production planners, procurement and supplier managers, logistics coordinators.

### 3.6 Regulatory Affairs

**Purpose.** Be the link between the company and the regulators: make sure what is made matches what was approved, and that changes are properly notified.

**What the department does (general knowledge).**
- Prepares and maintains marketing applications and approvals. In the US the application types are the NDA (new drugs), ANDA (generics) and BLA (biologics). [9]
- Assesses every proposed change to a process, site, material or specification to decide whether regulators must be told or must approve it first.
- Manages communication with regulators during inspections and in response to their questions.
- Keeps product registration status per country.

**Why it matters for manufacturing.** A manufacturer that changes a process without checking what was filed can end up making a product that no longer matches its approval. Regulatory Affairs is therefore a mandatory reviewer in change control (Section 8).

### 3.7 Validation, Technical Services and MS&T

**Purpose.** Prove, with documented evidence, that processes, equipment, utilities and test methods do what they are supposed to do consistently.

**What the department does.**
- Writes and executes qualification and validation protocols for equipment, utilities, cleaning, manufacturing processes and analytical methods. The US rules specifically require "validation of all aseptic and sterilization processes" for sterile drugs [4], and require test methods to have established accuracy, sensitivity, specificity and reproducibility [5]. EU rules make the head of Production responsible for validation of the department's equipment and processes. [7]
- Supports **technology transfer**: moving a process from development into a commercial site, or from one site to another (general knowledge).
- Monitors process performance over time and leads process improvement. ICH Q10 describes this as monitoring process performance and product quality to confirm the process stays in a state of control. [8]

The name varies: *Validation*, *Technical Operations*, *Manufacturing Science and Technology (MS&T)*, *Process Engineering*. Some sites place validation inside QA, others in Engineering or Technical Services (general knowledge).

### 3.8 Environment, Health and Safety (EHS)

**Purpose.** Protect people and the environment.

**What the department does (general knowledge).**
- Safe handling of potent or hazardous materials, solvents and waste.
- Occupational safety programmes, incident investigation, emergency response.
- Environmental permits and waste and emissions management.

EHS is not part of GMP as such, because GMP focuses on product quality and patient safety, but it works at the same site and the two sets of rules interact. For example, US GMP requires safe and sanitary disposal of sewage and refuse. [2] And containment of potent compounds protects both workers (EHS) and other products (GMP cross-contamination control).

### 3.9 Support functions you will also meet (general knowledge)

Human Resources and Training, IT and Data Integrity, Finance, Procurement, Project Management. Of these, **training** is a GMP requirement (Section 7), and **IT systems** that create GMP records are subject to GMP expectations for the integrity of data.

---

## 4. The quality unit

### 4.1 What the US regulation requires

21 CFR 211.22 gives the quality control unit these duties [1]:

1. Responsibility and authority to approve or reject components, drug product containers, closures, in-process materials, packaging material, labelling and drug products.
2. Responsibility for reviewing production records to assure that no errors have occurred, or, if errors have occurred, that they have been fully investigated.
3. Responsibility for approving or rejecting drug products manufactured, processed, packed or held under contract by another company.
4. Adequate laboratory facilities available for testing and approval or rejection.
5. Responsibility for approving or rejecting all procedures or specifications affecting the identity, strength, quality and purity of the drug product.
6. Its responsibilities and procedures must be in writing, and the written procedures must be followed.

Point 3 is why a product owner cannot simply hand the problem to a contract manufacturer: the owner's quality unit still has to approve or reject what the contractor made. (File 01, Section 3.3.)

The regulation does not use the word "independent" in this section. What gives the unit independence in practice is the authority to approve or reject, together with a reporting line that does not depend on production management (general knowledge).

### 4.2 What the EU rules require

EU GMP Chapter 2 names three key roles: the head of Production, the head of Quality Control, and one or more **Qualified Persons (QPs)**. Senior management appoints them, they should normally be full-time, and "the heads of Production and Quality Control must be independent from each other." [7]

The Qualified Person ensures that each batch has been "manufactured and checked in compliance with the laws in force" and must be "permanently and continuously at the disposal of the holder of the Manufacturing Authorisation." The QP's duties may be delegated only to other QPs. [7]

So the answer to a question raised in file 01: in the EU a *named individual* carries the batch-certification duty personally, whereas the US regulation places approval authority on the *quality control unit* as an organisation. (For the detailed legal basis and procedures of QP certification, read EU GMP Annex 16, which was not reviewed for this file.)

### 4.3 What the quality unit can stop

From the sections above, the quality unit's approval is required at these gates, and without it work cannot proceed:

| Gate | Rule |
|---|---|
| Use of a raw material | Lot withheld from use until sampled, tested or examined, and released by the quality control unit [3] |
| Production procedures | Written production and process control procedures must be approved by the quality control unit [4] |
| Rejected in-process material | Identified and quarantined [4] |
| Reprocessing | Not allowed without quality unit review and approval [4] |
| Batch release | Production and control records reviewed and approved before release or distribution; discrepancies investigated [6] |
| Contract work | Quality unit approves or rejects what contractors make [1] |

---

## 5. How the departments hand work to each other

This is a map of **who passes what to whom** for any batch. It describes responsibilities, not the technical steps of making a particular medicine.

```
Warehouse ──receive & quarantine──▶ QC ──sample, test, report──▶ QA ──approve lot──▶ Warehouse
                                                                                      │ issue
                                                                                      ▼
                                                              Production ◀── Engineering (equipment ready)
                                                                  │  in-process samples
                                                                  ▼
                                                                 QC ──results──▶ Production (continue / stop)
                                                                  │
                                                  completed batch record
                                                                  ▼
                                                                 QA ── review record, deviations closed? ──▶ release / reject
                                                                  │
                                                                  ▼
                                                      Warehouse ── ship ──▶ distributor
```

Step by step:

1. **Materials arrive.** Warehouse examines, labels and quarantines them. [3]
2. **Sampling and testing.** QC samples representatively, tests at least one identity test per component, and reports. [3]
3. **Approval.** The quality unit approves or rejects the lot; only approved stock is used, oldest first. [3]
4. **Production is carried out** under approved written procedures on qualified equipment. Engineering keeps equipment and utilities ready, and any deviation is recorded and justified. [4]
5. **In-process checks** are run to the written plan. QC or production performs them as the procedure assigns. The quality unit approves or rejects in-process material. [4]
6. **Finished-product testing.** QC confirms conformance to final specifications for each batch. [5]
7. **Record review.** QA reviews the batch production and control records and confirms that all discrepancies were investigated and closed. [6]
8. **Release or rejection.** QA releases, rejects, or sends for reprocessing only with approval. In the EU a Qualified Person certifies the batch. [4][7]
9. **After release.** Stability testing continues, reserve samples are kept, and complaints flow back to QA. [5][6]

---

## 6. Documentation: who owns which record

US rules set out the main records [6]:

| Record | What it is | Key requirement |
|---|---|---|
| **Master production and control record** (§ 211.186) | The approved "recipe and instructions" for a product and batch size | Prepared and signed by one person, then independently checked, dated and signed by a second person |
| **Batch production and control record** (§ 211.188) | The record of one actual batch | Reproduces the master record and documents each significant step, with dates, equipment, component lot identities, weights, test results, yields, and who performed and checked each step |
| **Production record review** (§ 211.192) | QA's review before release | Done by the quality unit before release; discrepancies investigated |
| **Laboratory records** (§ 211.194) | QC's complete test data | Complete data, with a second person reviewing for accuracy and compliance |
| **Complaint files** (§ 211.198) | Customer complaints and responses | Written procedures; kept at least one year past expiry |
| **General retention** (§ 211.180) | How long records are kept | At least one year after the expiration date of the batch |

Two patterns are worth remembering: **two-person checks** (master record, yield, lab record review) and **contemporaneous documentation** ("documented at the time of performance" [4]). The informal saying "if it isn't written down, it didn't happen" (file 01) is a summary of these requirements.

---

## 7. People: qualifications, training and hygiene

**US requirements (21 CFR 211.25, 211.28, 211.34)** [1]:
- Everyone who manufactures, processes, packs or holds a drug must have the education, training and experience to do their job.
- Training must cover the operations each person performs and CGMP, "conducted by qualified individuals on a continuing basis."
- There must be enough qualified people for each product.
- Personnel wear clean clothing and protective apparel, keep good sanitation and health habits, and only authorised people enter limited-access areas.
- People with apparent illness or open lesions that could harm product quality must be kept out of direct contact with drug products until the condition is corrected or medical staff say it is safe. Staff must be told to report such conditions.
- Consultants must have the education, training and experience for the advice they give, and records of their qualifications and services must be kept.

**EU requirements (Chapter 2)** [7]:
- Training for everyone whose duties take them into production, storage or control areas, and for others whose work could affect quality. New staff get training suited to their duties, continuing training is given, and "its practical effectiveness should be periodically assessed."
- Specific training for staff in areas where contamination is a hazard (for example clean or high-potency areas).
- Visitors should be briefed in advance, supervised, and kept out of production and QC areas where possible.
- Detailed hygiene programmes adapted to the needs of the factory, medical examination of new staff, exclusion from manufacturing of staff with infectious disease or open lesions, protective garments, a ban on eating, drinking, smoking and storing personal items in production areas, and avoiding direct hand contact with exposed product.

---

## 8. The quality system that ties it together

ICH Q10 describes a **pharmaceutical quality system** that applies across the entire product lifecycle, from development to discontinuation. It says it is not intended to create new expectations beyond existing regulatory requirements. [8]

Its main elements, and the departments that typically own them:

| Element | What it means | Typical owners |
|---|---|---|
| **Management responsibility** | "Senior management has the ultimate responsibility to ensure an effective pharmaceutical quality system is in place." Management sets policy and objectives, provides resources, defines roles and carries out reviews. [8] | Site head, with QA |
| **Process performance and product quality monitoring** | Plan and run a system to monitor process performance, using risk-based control strategies, to confirm the process stays in a state of control and find sources of variation. Feedback comes from complaints, deviations, recalls, audits and inspections. [8] | Production, QC, MS&T, QA |
| **Corrective and preventive action (CAPA)** | A structured approach to investigating complaints, deviations, audit findings and trends, aimed at finding the root cause, with effort proportionate to risk. [8] | QA, with the owning department |
| **Change management** | All changes should be evaluated by the company's change management system, using quality risk management and expert review, and checked after implementation to confirm objectives were met. [8] | QA, Regulatory Affairs, Engineering, Production |
| **Management review** | Review of inspection results, audits, complaints, recalls, monitoring conclusions and CAPA effectiveness, with actions tracked. [8] | Site leadership, QA |
| **Knowledge management** | Capturing product and process knowledge from development onward. One of two "enablers", alongside quality risk management. [8] | MS&T, QA, all departments |

Two terms to learn now because you will meet them constantly:
- **Deviation:** a departure from an approved procedure or specification. US rules require deviations from production and laboratory procedures to be recorded and justified. [4][5]
- **CAPA:** the corrective action fixes this occurrence, and the preventive action stops it recurring.

---

## 9. Contract manufacturing

When another company makes or tests part of the product, the departments above exist at **both** companies, and the owner's quality unit stays responsible:

- The US regulation makes the quality control unit "responsible for approving or rejecting drug products manufactured, processed, packed, or held under contract by another company." [1]
- EU rules list approval and monitoring of contract manufacturers and the supervision of contract analysts among the head of Quality Control's and the shared quality responsibilities. [7]

In practice (general knowledge) this means the product owner audits the contractor, signs a **quality agreement** that divides responsibilities, reviews the contractor's batch records and holds the final release decision (or the contractor's QA releases, depending on the agreement).

---

## 10. How real organisations vary

All general knowledge, so treat these as typical patterns, not rules:

- **Small companies** combine roles: one team may do both QA and QC; one person may lead several functions. The regulatory principle (independent approval) still applies, so the approver should not be the person who did the work being approved.
- **Large multi-site companies** add a corporate quality function above sites, plus global regulatory, supply chain and technical groups.
- **CDMOs/CMOs** place heavy emphasis on project management and client-facing quality, because each client's quality agreement differs.
- **Different product types** shift the weight between departments. Sterile injectables and biologics need far more contamination control and microbiology; tablets put more emphasis on powder handling and dissolution testing. (See [medicine-types.md](medicine-types.md).)
- **Names differ.** QA/QC, "quality unit," "quality control unit," "Quality Operations," "Technical Services," "MS&T" are used differently from company to company, so learn the function, not just the title.

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Quality control unit / quality unit** | The organisational unit with authority to approve or reject materials, procedures and products. [1] |
| **QA / QC** | Quality Assurance (system, review and decisions) / Quality Control (laboratory testing). |
| **Qualified Person (QP)** | EU key post: ensures each batch is manufactured and checked in compliance with the law. [7] |
| **Batch record** | The record documenting one batch. [6] |
| **Master record** | The approved instructions from which batch records are produced. [6] |
| **Quarantine** | Holding status for material that has not yet been released. [3][4] |
| **Deviation** | Departure from an approved procedure or specification. |
| **CAPA** | Corrective and preventive action. [8] |
| **Change control** | Formal evaluation and approval of changes. [8] |
| **Qualification / validation** | Documented proof that equipment, utilities, processes or methods work as intended. |
| **Reserve sample** | A retained sample kept for later examination. [5] |
| **Stability programme** | Testing used to set storage conditions and expiry. [5] |
| **MS&T** | Manufacturing Science and Technology: process-technical support function. |
| **EHS** | Environment, Health and Safety. |

---

## 12. Self-check questions

1. Which departments make, which support, and which approve? Why is the approval group kept separate from production?
2. Name three things the US quality control unit can approve or reject.
3. What is the difference between QC and QA, and why do small companies often blur it?
4. Why must production not reprocess a failed batch without approval?
5. What is a Qualified Person, and how does the EU approach differ from the US wording?
6. Trace a raw material from the loading dock to the first production step. Which departments touch it and what status does it have at each point?
7. Why does a product owner stay responsible when a contractor makes the batch?
8. What is the difference between a master record and a batch record?
9. Give an example of a change that Regulatory Affairs would need to review.

---

## 13. Resources

Access dates: all web pages below were read on 28 Nov 2026.

### Numbered sources used above

1. **US eCFR, 21 CFR Part 211, Subpart B, "Organization and Personnel"** (§§ 211.22, 211.25, 211.28, 211.34). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-B
2. **US eCFR, 21 CFR Part 211, Subpart C, "Buildings and Facilities"** (§§ 211.42–211.58). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-C
3. **US eCFR, 21 CFR Part 211, Subpart E, "Control of Components and Drug Product Containers and Closures"** (§§ 211.80–211.87). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-E
4. **US eCFR, 21 CFR Part 211, Subpart F, "Production and Process Controls"** (§§ 211.100, 211.103, 211.110, 211.113, 211.115). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
5. **US eCFR, 21 CFR Part 211, Subpart I, "Laboratory Controls"** (§§ 211.160–211.176). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
6. **US eCFR, 21 CFR Part 211, Subpart J, "Records and Reports"** (§§ 211.180–211.198). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
7. **European Commission, EudraLex Volume 4, EU GMP Guide, Part I, Chapter 2 "Personnel"** (paragraphs 2.5–2.21). https://health.ec.europa.eu/system/files/2016-11/2014-03_chapter_2_0.pdf
8. **ICH Q10 "Pharmaceutical Quality System"** (copy hosted by US HHS guidance repository). https://www.hhs.gov/guidance/sites/default/files/hhs-guidance-documents/FDA/Q10-Pharmaceutical-Quality-System.pdf
9. **US FDA, Drugs@FDA Glossary of Terms** (definitions of NDA, ANDA, BLA, generic, OTC, prescription). https://www.fda.gov/drugs/drug-approvals-and-databases/drugsfda-glossary-terms

Additional internal reference: [01-pharma-industry-overview.md](01-pharma-industry-overview.md).

### Material from general knowledge (no single source consulted)

These parts of the file reflect widely held industry practice. They were not checked against a specific document and should be verified before relying on them for anything formal:

- Typical job titles within each department.
- Descriptions of Regulatory Affairs, EHS and Technical/MS&T/Validation work, technology transfer, and where those functions typically report.
- The statement that equipment preventive maintenance and calibration are Engineering's responsibility, and the reference to 21 CFR 211 Subpart D (§§ 211.63–211.72). Subpart D was **not** read for this file. Read it directly at https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-D
- The practical meaning of independence of the quality unit (reporting lines), contract quality agreements and audit practice, and the variations in Section 10.
- The note that EU Annex 16 governs QP certification in detail. Annex 16 was not read for this file.
- The supply-chain items (planning, procurement, logistics) in Section 3.5.
