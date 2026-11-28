# 02 · Departments in a Pharma Manufacturing Organisation

*Knowledge-base note · Domain: pharma manufacturing · Created 28 Nov 2026*

**Tags used in this note** (same convention as the Working with AI workflow):
**Checked** = I read a source and it says this. **My reading** = interpretation, a view. **Example** = illustration, not data. **Open** = still to learn.

---

## In one sentence

**My reading:** A pharma manufacturing site is split into departments so that the people who *make* the product are not the same people who *decide whether it is good enough to sell*.

## Why it matters

Everything else in manufacturing (batch records, SOPs, deviations, validation) belongs to one of these departments. Knowing who owns what lets you place any future note in the right folder and know who to ask. *(My reading)*

---

## The departments at a glance

| Department | Core question it answers | Typical work | Tag |
|---|---|---|---|
| **Production / Operations** | How do we make it? | Runs the equipment, follows the approved process, fills in the records as it goes | My reading |
| **Quality Assurance (QA)** | Did we follow the rules, and is the system sound? | Approves procedures, reviews records, handles deviations and changes, decides batch release | My reading, partly Checked (below) |
| **Quality Control (QC)** | What do the test results say? | Lab testing of raw materials, in-process samples, finished product, stability | My reading |
| **Engineering & Maintenance** | Do the machines and building work and stay reliable? | Equipment upkeep, calibration, utilities (water, air), facility | My reading |
| **Supply Chain, Warehouse & Planning** | Do we have the right materials at the right time, stored correctly? | Receiving, storing, issuing materials, scheduling, shipping | My reading |
| **Regulatory Affairs** | What have we promised regulators, and do we still match it? | Submissions, approvals, change notifications | My reading |
| **EHS** (Environment, Health & Safety) | Is it safe for people and the environment? | Safety rules, waste, handling of hazardous materials | My reading |
| **Technical / Validation / MS&T** (name varies) | Does the process and equipment demonstrably work? | Process transfer, validation, process improvement | My reading |

**Example:** Production makes a batch of tablets. QC tests samples from it. QA reviews the whole record and decides whether the batch can be released. Engineering keeps the tablet press calibrated. Warehouse supplied the ingredients. Regulatory Affairs makes sure the process matches what was approved. *(Example, illustrative)*

---

## The key idea: the quality unit is separate from production

**Checked** · US FDA's GMP rule for finished drugs, 21 CFR 211.22 (eCFR, read 28 Nov 2026):
- There must be a quality control unit with "the responsibility and authority to approve or reject" components, containers, closures, in-process materials, packaging and labelling materials, and drug products.
- It must also review production records to make sure errors were fully investigated.
- It is responsible for approving or rejecting products made or held under contract by **another company** (this links to the contract manufacturer question in file 01).
- It approves or rejects all procedures or specifications that affect identity, strength, quality, and purity.
- Its responsibilities and procedures must be in writing and followed.

**My reading:** In everyday industry language the FDA's "quality control unit" is what most companies call **Quality Assurance** (and often QC together with QA, "the quality unit"). Titles differ by company, so confirm the local meaning. The rule itself doesn't use the word "independent", but giving this unit the power to approve or reject is what creates the separation from production.

**Why it matters:** It is the reason a production manager under deadline pressure cannot simply ship a batch.

## QA vs QC (the most common beginner confusion)

- **QC** = the testing laboratory: *measures* things. *(My reading)*
- **QA** = the system and decision side: *makes sure the rules are followed and approves release*. *(My reading)*
- Simple memory aid: QC finds out, QA decides it was done right. *(My reading, simplification; in practice the roles overlap in small companies)*

## Regional note on release

**Open / to verify:** In the EU, a named **Qualified Person (QP)** certifies each batch before release. In the US, release is done under the quality unit. I wrote this in file 01 from general knowledge and have **not yet checked** it in EudraLex Vol. 4 (Chapter 2 and Annex 16). Check before relying on it.

---

## Still open (next things to learn)

- Who exactly signs batch release at a typical site, and who can stop a batch?
- How do departments hand over work (e.g. production to QC samples to QA review)? *(feeds a future file on batch records)*
- Where do validation and "technical services" sit in different companies?
- How do CDMOs organise differently from product owners?
- What jobs exist in each department (useful for choosing a career path)?

## Links (future notes)

- ← [01-pharma-industry-overview.md](01-pharma-industry-overview.md) (industry across; Section 7 lists these departments briefly)
- → future: `batch-records.md`, `deviations-and-capa.md`, `sops.md`, `qa-vs-qc.md`, `medicine-types/`
- → future skill idea: *"which department owns this?"* helper, built after you've handled this question twice (rule of the workflow: make a skill for a task you've done twice)

## Sources

- US eCFR, 21 CFR § 211.22 "Responsibilities of quality control unit": https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-B/section-211.22 (read 28 Nov 2026)
- US FDA, "Current Good Manufacturing Practice (CGMP) Regulations": https://www.fda.gov/drugs/pharmaceutical-quality-resources/current-good-manufacturing-practice-cgmp-regulations (read 28 Nov 2026; describes CGMP as minimum requirements for methods, facilities and controls; does not itself detail departments)
- Department list and roles above are my general industry knowledge, not yet source-checked.
