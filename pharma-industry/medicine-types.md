# Medicine Types: A Beginner's Map

*Knowledge-base note · Domain: pharma manufacturing · Created 28 Nov 2026*

**Tags:** **Checked** = I read a source and it says this. **My reading** = interpretation or general knowledge, not yet source-checked. **Example** = illustration. **Open** = still to learn.

Everything in this note is currently **My reading** unless a line says Checked. Sources to check are listed at the end.

---

## In one sentence

Medicines can be grouped in three different ways at once: **what they are made of** (chemical or biological), **what form the patient receives** (tablet, injection, cream...), and **how they are sold** (prescription, over the counter, generic...).

## Why it matters

How a medicine is made, tested and inspected depends mostly on its type. A tablet and an injectable follow the same core GMP rules but need very different factories, skills and controls. Each type below can become its own file or folder later (`medicine-types/`). *(My reading)*

---

## Way 1: By what it is made of

| Type | Plain meaning | Example | Tag |
|---|---|---|---|
| **Small molecules** | Made by chemistry. Small, simple, well-defined structure. | Aspirin, paracetamol (acetaminophen), metformin | My reading |
| **Biologics** | Made using living cells. Large, complex, harder to copy exactly. | Insulin, monoclonal antibodies (e.g. adalimumab) | My reading |
| **Vaccines** | Train the immune system against a disease. Can be weakened or inactivated germs, proteins, or mRNA. | Flu vaccine, COVID-19 mRNA vaccines | My reading |
| **Cell and gene therapies** | Treatments that use a patient's or donor's cells, or change genes. Often made one patient at a time. | CAR-T cell therapies | My reading |
| **Plasma-derived products** | Made from human blood plasma. | Immunoglobulins | My reading |
| **Herbal / traditional / supplements** | Plant-based or nutritional products. Rules differ greatly by country. | Herbal remedies | Open |

Copies: a copy of a small-molecule medicine is a **generic**. A copy of a biologic is a **biosimilar** (highly similar, not identical). *(My reading; consistent with section 4 of file 01)*

## Way 2: By dosage form (what the patient receives)

| Form family | Examples | Why it matters for manufacturing | Tag |
|---|---|---|---|
| **Solid oral** | Tablets, capsules | Most common, high volume, mixing and pressing powders | My reading |
| **Liquid oral** | Syrups, suspensions | Mixing, preservation, stable liquids | My reading |
| **Sterile injectables** | Vials, pre-filled syringes, infusion bags | Must be sterile, so strict clean rooms and contamination control | My reading |
| **Topical** | Creams, ointments, gels, patches | Semi-solids, skin absorption | My reading |
| **Inhalation / nasal** | Inhalers, nasal sprays | Precise dose delivery devices | My reading |
| **Other** | Eye drops, suppositories, implants | Special requirements each | My reading |

**Example:** One active ingredient can come in several forms: a tablet for adults, a liquid for children, an injection for hospital use. *(Example)*

## Way 3: By how it is sold and controlled

| Category | Meaning | Tag |
|---|---|---|
| **Prescription (Rx)** | Needs a doctor's prescription | My reading |
| **Over the counter (OTC)** | Sold without a prescription | My reading |
| **Innovator / brand** | The original, patent-protected medicine | My reading |
| **Generic** | Off-patent copy proven equivalent | My reading |
| **Biosimilar** | Highly similar copy of a biologic | My reading |
| **Controlled substances** | Extra legal controls (e.g. strong painkillers) | My reading |
| **Orphan drugs** | For rare diseases, with special incentives | My reading |

---

## How the types connect to the department structure

Every type goes through the same departments (see `02-manufacturing-organisation-departments.md`), but the **weight** shifts. For example, sterile injectables and biologics put much more effort into contamination control and QC testing than a simple tablet. *(My reading)*

## Suggested order to expand (your choice)

1. Solid oral (tablets and capsules): simplest to start
2. Sterile injectables
3. Biologics
4. Vaccines, then cell and gene therapy

Possible structure: `medicine-types/solid-oral.md`, `sterile-injectables.md`, `biologics.md` and so on, each with the same note layout (one sentence, why it matters, checked / my reading / example / source / still open).

## Still open

- How exactly do FDA and EMA define and classify dosage forms?
- Where is the line between small molecules and biologics (e.g. peptides)?
- How do supplements and herbal products fit in regulation, by country?
- Which types do CDMOs specialise in?

## Links

- ← `01-pharma-industry-overview.md` (industry across)
- ← `02-manufacturing-organisation-departments.md`
- → future: `medicine-types/` files per type

## Sources to check before marking anything Checked

- US FDA, Drugs@FDA glossary and "Dosage forms" definitions: https://www.fda.gov/drugs
- US FDA, "What are biologics?" / Purple Book: https://www.fda.gov/vaccines-blood-biologics
- EMA, medicines overview: https://www.ema.europa.eu
- WHO Essential Medicines List: https://www.who.int
