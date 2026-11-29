# 04 · Mounjaro (Tirzepatide) from Start to Finish: A Made-by-Chemistry Peptide, and the Equipment That Makes It

*Domain: pharma manufacturing · Level: in depth · Written 29 Nov 2026 · Builds on [01-pharma-industry-overview.md](01-pharma-industry-overview.md), [02-manufacturing-organisation-departments.md](02-manufacturing-organisation-departments.md), [medicine-types.md](medicine-types.md) and [03-mab-end-to-end-process-and-bioreactor.md](03-mab-end-to-end-process-and-bioreactor.md)*

Numbers in square brackets, like [1], point to the Resources section at the end. Statements without a number come from general knowledge, and the Resources section lists which parts.

---

## Read this first: three things that change the picture

**1. Mounjaro is not a biologic made in a bioreactor.** Its active ingredient, **tirzepatide**, is a **peptide**: a chain of 39 amino acids with a few chemical modifications. [1] At about 4.8 thousand daltons it is roughly 30 times smaller than a monoclonal antibody (about 150 thousand). Peptides of this size are normally built **by chemistry, one amino acid at a time on tiny plastic beads**, not grown inside living cells. So there is **no bioreactor** in this story. Section 4 and the later sections replace it with the equipment that really matters here: a **peptide synthesis reactor**, a **preparative HPLC system**, a **freeze dryer** and an **aseptic filling line**. File 03 stays as the contrast case (a cell-made biologic).

**2. What is public and what is not.** The FDA label tells us exactly what the molecule and the finished pen are. [1] The label does **not** state how tirzepatide is manufactured. [1] Lilly's actual commercial process is confidential. For the manufacturing sections I use (a) a published patent titled "Processes and intermediates for preparing tirzepatide" (US 12,304,938 B2), which describes synthetic routes with specific reagents and conditions [3], and (b) standard industry practice for making synthetic peptides. Treat the process as a **well-grounded teaching model, not Lilly's actual recipe**. Patent examples are laboratory-scale and the commercial plant will differ.

**3. A correction on revenue.** In Lilly's second-quarter 2026 results, **Mounjaro was Lilly's largest product**, not second: US$9,943 million in the quarter and US$18,605 million for the first half. **Zepbound** (which is also tirzepatide, sold under a different brand and for a different use, general knowledge) was second at US$4,928 million for the quarter and US$9,088 million for the half. [2] Lilly's total revenue for the quarter was US$22,974 million, so these two brands of the same molecule were roughly 65% of it. [2] (The release table I read lists Lilly's key products. Other older products such as Trulicity were not in it.)

---

## Full equipment deep-dives

This file tells the story of the process. Each major machine has its own **full deep-dive file** (parts, how it works, connections, every sensor from physics to screen, control, cleaning, rules, failure modes), following the standard in [equipment/00-equipment-depth-standard.md](equipment/00-equipment-depth-standard.md).

| Machine in this process | Deep-dive file |
|---|---|
| Peptide synthesis reactor (Section 5) | [equipment/peptide-synthesis-reactor.md](equipment/peptide-synthesis-reactor.md) |
| Preparative HPLC system (Section 7) | [equipment/preparative-hplc-system.md](equipment/preparative-hplc-system.md) |
| Freeze dryer (Section 8) | [equipment/freeze-dryer.md](equipment/freeze-dryer.md) |
| Isolator and aseptic filling line (Section 9) | [equipment/aseptic-filling-isolator-line.md](equipment/aseptic-filling-isolator-line.md) |
| Cleavage reactor and agitated filter-dryer | [equipment/cleavage-reactor-and-agitated-filter-dryer.md](equipment/cleavage-reactor-and-agitated-filter-dryer.md) |
| TFF skid | [equipment/tff-skid.md](equipment/tff-skid.md) |
| Compounding vessel and sterilising filter | [equipment/compounding-vessel-and-sterilising-filter.md](equipment/compounding-vessel-and-sterilising-filter.md) |
| Container prep, capping, visual inspection | [equipment/container-prep-capping-and-inspection.md](equipment/container-prep-capping-and-inspection.md) |
| Pen assembly, labelling, packaging, serialisation | [equipment/pen-assembly-and-packaging-line.md](equipment/pen-assembly-and-packaging-line.md) |
| QC laboratory instruments | [equipment/qc-laboratory-instruments.md](equipment/qc-laboratory-instruments.md) |
| Water, steam, nitrogen, air, HVAC, power | [equipment/water-and-utilities.md](equipment/water-and-utilities.md) |
| Dispensing, side-chain synthesis, solvent recovery, autoclave, cold storage | [equipment/supporting-equipment.md](equipment/supporting-equipment.md) |

The sections below remain as the summary level. For any detail on a machine, go to its deep-dive file.

---

## Contents

1. [What Mounjaro is](#1-what-mounjaro-is)
2. [Peptide versus antibody: why the factory looks different](#2-peptide-versus-antibody)
3. [The whole process on one page](#3-the-whole-process-on-one-page)
4. [Step 1: raw materials](#4-step-1-raw-materials)
5. [Step 2: building the peptide (solid-phase synthesis)](#5-step-2-building-the-peptide)
6. [Step 3: cutting the peptide off the beads (cleavage and isolation)](#6-step-3-cleavage-and-isolation)
7. [Step 4: purification by preparative HPLC](#7-step-4-purification-by-preparative-hplc)
8. [Step 5: freeze-drying into drug substance](#8-step-5-freeze-drying-into-drug-substance)
9. [Step 6: drug product, from solution to filled pen](#9-step-6-drug-product)
10. [Testing along the way](#10-testing-along-the-way)
11. [The rules over each stage](#11-the-rules-over-each-stage)
12. [Side by side: Mounjaro versus a monoclonal antibody](#12-side-by-side)
13. [Glossary](#13-glossary)
14. [Self-check questions](#14-self-check-questions)
15. [Where to go deeper next](#15-where-to-go-deeper-next)
16. [Resources](#16-resources)

---

## 1. What Mounjaro is

### 1.1 The molecule

Tirzepatide is a modified peptide. According to the FDA label: [1]
- It is "based on the GIP sequence" (GIP is a natural hormone), 39 amino acids long.
- It has an unusual amino acid, **aminoisobutyric acid (Aib)**, at positions 2 and 13.
- Its **C-terminal end is an amide** (the last amino acid ends in an amide group, not the usual acid group).
- The **lysine at position 20** carries a side chain: it is "attached to 1,20-eicosanedioic acid via a linker" (a fatty diacid with 20 carbons).
- Molecular weight is **4813.53 Da** and the empirical formula is **C₂₂₅H₃₄₈N₄₈O₆₈**.

```
  N-end                                                                    C-end
  1   2   3 ...                  13 ...        20 ...                 39
  ●───●───●─────────────────────●─────────────●─────────────────────●─NH2
      │                         │             │
     Aib                       Aib       Lys(20) ── linker ── C20 fatty diacid
  (unusual amino acid)   (unusual amino acid)      (the "tail" that makes it last longer)

  ● = amino acid. 39 in total.  Aib = aminoisobutyric acid.
```

**Why the fatty "tail"?** A fatty acid chain attached to a peptide lets it bind to albumin, a large blood protein, so the peptide is cleared more slowly. That is how a small peptide can work for a week instead of minutes (general knowledge). **Why Aib?** Unnatural amino acids like Aib make a peptide harder for the body's enzymes to chew up (general knowledge).

### 1.2 What it does, in one line

Tirzepatide acts on two natural hormone receptors (GIP and GLP-1), which is why it is called a "dual agonist" (general knowledge). It is used for type 2 diabetes under the Mounjaro brand. The label I read covers the product description and presentations; I did not review the clinical sections for this file, so I leave medical details out.

### 1.3 The finished product (from the label) [1]

| Feature | What the label says |
|---|---|
| **Form** | Clear solution for injection |
| **Single-dose pen or vial** | 0.5 mL per container, strengths 2.5, 5, 7.5, 10, 12.5 and 15 mg |
| **Multi-dose vial or single-patient-use KwikPen** | 2.4 mL container giving four doses of 0.6 mL each, with total strengths from 10 mg to 60 mg per container |
| **Single-dose composition (per 0.5 mL)** | Sodium chloride 4.1 mg, sodium phosphate dibasic heptahydrate 0.7 mg, water for injection |
| **Multi-dose composition (per 0.6 mL dose)** | Benzyl alcohol 5.4 mg, glycerin 4.8 mg, phenol 1.08 mg, sodium chloride 1.05 mg, sodium phosphate dibasic heptahydrate 0.8 mg, water for injection |
| **pH** | 6.5 to 7.5, adjusted with hydrochloric acid and/or sodium hydroxide if needed |
| **Storage** | Refrigerate 2–8 °C; do not freeze; keep in the original carton, away from light. Single-dose pens and vials may be kept up to 30 °C for a total of 21 days. Unopened multi-dose vials and KwikPens may be kept at room temperature for 30 days. |

In the multi-dose version, **benzyl alcohol and phenol are preservatives** that protect against microbes once the pen is in use, **glycerin** adjusts tonicity, and the salts are the **buffer** (general knowledge for the roles; the ingredients are from [1]).

---

## 2. Peptide versus antibody

Both are "injectable protein-like medicines," but they are made in different worlds. Medicines like this are a useful case for the "medicine types" idea in file `medicine-types.md`.

| | Monoclonal antibody (file 03) | Tirzepatide (this file) |
|---|---|---|
| **Size** | About 150,000 Da | About 4,800 Da (4813.53 [1]) |
| **Built by** | Living cells (CHO) in a bioreactor | Chemistry, step by step, on resin beads [3] |
| **Starting materials** | Medium, cells | Protected amino acids, resin, reagents, solvents |
| **Main hazard** | Microbes and cell-derived contaminants | Hazardous solvents and reagents; chemically similar impurities |
| **Key purification** | Protein A plus other columns | Reversed-phase HPLC [3] |
| **Heat sensitivity** | Often fragile | More robust, but kept cold for stability [1] |
| **US regulatory path** | Biologics licence (BLA) | A drug application (NDA, general knowledge) |

On the last row: FDA treats peptides and proteins differently by size. The commonly stated line is that a chain of **40 amino acids or fewer is a peptide regulated as a drug**, and longer chains are proteins regulated as biologics (general knowledge, verify in FDA guidance). Tirzepatide has **39**, just under the line. The FDA label for Mounjaro sits in the Drugs@FDA database under application number 215866. [1]

---

## 3. The whole process on one page

```mermaid
flowchart LR
    subgraph RAW["RAW MATERIALS"]
        A["Protected amino acids<br/>resin, reagents, solvents"]
        B["Side-chain building block<br/>C20 diacid with linker"]
    end
    subgraph SYN["SYNTHESIS"]
        C["Solid-phase peptide<br/>synthesis<br/>one amino acid per cycle"]
        D["Attach side chain<br/>to lysine 20"]
        E["Cleave from resin<br/>remove protecting groups"]
        F["Precipitate and dry<br/>crude peptide"]
    end
    subgraph PUR["PURIFICATION"]
        G["Preparative HPLC<br/>separate the right peptide"]
        H["Concentrate and<br/>freeze dry"]
    end
    subgraph DP["DRUG PRODUCT"]
        I["Dissolve in formulation<br/>buffer, adjust pH"]
        J["Sterile filter"]
        K["Aseptic fill<br/>into pen cartridge or vial"]
        L["Assemble pen<br/>inspect, label, pack"]
    end
    A --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L
    B --> D
```

Two names to know:
- **Drug substance (DS):** the purified peptide powder, after freeze-drying. (Also called the active pharmaceutical ingredient, API.)
- **Drug product (DP):** the final medicine in its pen or vial.

Rough timeline (illustrative, general knowledge):

```
 Synthesis (days) ──► Cleavage + isolation ──► Purification (days) ──► Freeze-dry (days) ──► DP fill (days)
```

---

## 4. Step 1: raw materials

Materials are received, quarantined, sampled, tested and released by the quality unit before use, exactly as described in file 02. [8][9] The special ones for this process:

| Material | What it is | Role (general knowledge) |
|---|---|---|
| **Fmoc-protected amino acids** | Amino acids with a temporary "cap" (Fmoc) on the nitrogen end and permanent caps on reactive side chains | Building blocks. Caps make sure each one attaches in the right place only. |
| **Resin** | Tiny polymer beads with a reactive handle (for example 2-chlorotrityl or Sieber amide resin in the patent examples [3]) | The solid anchor on which the peptide is built |
| **Coupling reagents** | For example DIC with OxymaPure, or HATU with DIEA, as named in the patent examples [3] | Activate an amino acid so it will bond to the growing chain |
| **Deprotection reagent** | 20% piperidine in DMF in the patent example [3] | Removes the Fmoc cap so the next amino acid can attach |
| **Solvents** | DMF, DCM, isopropanol, MTBE, acetonitrile [3] | Dissolve, wash, precipitate, and run the HPLC |
| **Cleavage cocktail** | Trifluoroacetic acid (TFA) mixed with scavengers [3] | Cuts the peptide off the resin and removes permanent caps |
| **Side-chain building block** | The C20 fatty diacid with its glutamic acid and polyether linker | Attached to lysine 20 [3] |
| **Water for injection and buffer salts** | For the final drug product | See Section 9 |

Many of these are **hazardous** (flammable, toxic or corrosive), so the plant uses explosion-protected equipment and good ventilation and containment (general knowledge). That is a different safety profile from a cell-culture plant.

---

## 5. Step 2: building the peptide

### 5.1 The idea in plain words

Imagine building a 39-bead necklace by threading beads one at a time, **but** the necklace is anchored on a tiny plastic ball so you can wash away the extras after every bead. That is **solid-phase peptide synthesis (SPPS)**. The Fmoc version has a simple repeating cycle: [3]

```mermaid
flowchart LR
    S0["Start: first amino acid<br/>anchored on resin"] --> D["1. Deprotect<br/>20 percent piperidine in DMF<br/>removes Fmoc cap"]
    D --> W1["2. Wash<br/>DMF"]
    W1 --> C["3. Couple<br/>activated next amino acid<br/>attaches to chain"]
    C --> W2["4. Wash<br/>DMF"]
    W2 --> Q{"All amino acids<br/>added?"}
    Q -->|"no"| D
    Q -->|"yes"| E["Finished chain<br/>still on resin"]
```

Details from the published example procedures [3] (laboratory scale):
- Resin is first **swollen** in DCM then DMF so reagents can reach inside the beads.
- **Deprotection:** 20% piperidine in DMF, in repeated treatments (for example 3 × 30 minutes, or 4 × 30 for difficult steps).
- **Coupling:** the next Fmoc-amino acid activated with DIC/OxymaPure (30-minute pre-activation) or HATU with DIEA (about 3 hours at ambient temperature).
- **Wash** with DMF between steps.
- At the end the resin is washed with DCM, then isopropanol, then MTBE, and **dried at about 40 °C under vacuum**.

### 5.2 Why caps (protecting groups) matter

An amino acid has several reactive spots. To make sure each new amino acid bonds only through the correct spot, every other reactive spot is capped: the nitrogen end with **Fmoc** (removed each cycle), and the side chains with permanent caps such as tert-butyl, trityl or Boc (removed at the end). [3] The lysine that will carry the fatty tail gets a special cap, **ivDde**, which can be removed on its own later. [3]

### 5.3 The compounding problem: 39 steps, and why fragments are used

Every cycle is not 100% efficient. Small shortfalls multiply:

| Efficiency per cycle | Overall after 39 cycles (0.xx³⁹) |
|---|---|
| 98.0% | about 45% |
| 99.0% | about 68% |
| 99.5% | about 82% |

(Calculated from the formula; illustrative of why long peptides are hard.) The leftover material is not just lost yield. It is a family of **look-alike impurities** (chains missing one amino acid, "deletion sequences") that are hard to separate later. This is why large-scale routes often build the molecule in **pieces (fragments)** and then join them. [3]

The patent describes joining fragments by **native chemical ligation (NCL)**, in plain words: [3]
1. Make a fragment whose end is a **hydrazide** (for example residues 1–17 on a hydrazine-chlorotrityl resin).
2. Convert it chemically (with sodium nitrite at low temperature in a buffer containing 6 M guanidine, at about pH 3.35 and −15 °C) into a reactive form, then into a **thioester** by adding a thiol.
3. Mix it with the second fragment that starts with a **cysteine**. At about pH 7 with a catalyst (MPAA) the two join into one longer chain through a natural-looking peptide bond.

```mermaid
flowchart LR
    F1["Fragment A<br/>for example residues 1 to 17<br/>built on hydrazine resin"] --> L["Native chemical ligation<br/>buffer with 6 M guanidine<br/>pH about 7"]
    F2["Fragment B<br/>for example residues 18 to 39<br/>built on Sieber amide resin<br/>with Lys20 specially protected"] --> L
    L --> FULL["Full-length 39 amino acid chain"]
```

The patent excerpt I read shows several variants of fragment splits (for example 1–15 with 16–39, and a C-terminal amide fragment 21–39 built on Sieber amide resin). [3] A manufacturer chooses the route that gives the best yield and purity.

### 5.4 Attaching the fatty side chain

At lysine 20 the temporary ivDde cap is removed selectively with **2% hydrazine in DMF**. The side-chain piece, made separately (a C20 diacid joined to glutamic acid and two polyether linker units), is activated and **attached to the lysine for about 12 hours**. [3] The side chain itself is made in its own synthesis and purified by crystallisation, then used as a raw material for the main process. [3]

### 5.5 The equipment: the peptide synthesis reactor (deep dive)

> **Full deep-dive:** [equipment/peptide-synthesis-reactor.md](equipment/peptide-synthesis-reactor.md) covers every part, the valve-by-valve cycle, and the load-cell, pressure, temperature and UV sensor chains.

**What it is.** A closed, jacketed reaction vessel with a **filter at the bottom**. The resin beads stay in the vessel while liquids drain out through the filter. This is the "necklace workbench." At small scale a similar job is done by an automated **peptide synthesizer**, a benchtop machine with reagent bottles and a reaction column; the patent example mentions a synthesizer for the HATU method. [3]

```
                       nitrogen in ──► [valve]
          solvent / reagent     │
          feed lines ─────────► │
        ┌──────────────────────┴────────────────────────┐
        │  agitator drive (motor, shaft, seal)           │  <- top of reactor
        │          │                                     │
        │  ┌───────┴─────────────────────────────────┐   │
        │  │      resin beads + liquid ("slurry")      │   │  <- jacket around the wall:
        │  │   ● ● ●  ●  ●    temperature probe        │   │     heating / cooling liquid
        │  │  ●  ●  ●   ● ●   in a thermowell          │   │
        │  └─────────────────────────────────────────┘   │
        │   ░░░░░░░░░ porous filter plate ░░░░░░░░░░░░░   │  <- keeps beads in
        └──────────────────────┬─────────────────────────┘
                               │ bottom valve
                               ▼
                    drain to waste, or to UV flow cell then waste
                    vacuum / nitrogen pressure pushes liquid through the filter
```

**Main parts (general knowledge):**
- **Vessel and jacket:** made of corrosion-resistant material (glass-lined steel or special alloys) because the reagents are aggressive. The jacket holds heat-transfer fluid to control temperature; some steps are run cool and some warm.
- **Filter plate:** porous stainless or special material at the bottom that holds back beads but lets liquid through.
- **Agitator:** gently moves the slurry. Some designs avoid an impeller and mix by **bubbling nitrogen** or by rocking, to protect the beads from being ground up.
- **Charge vessels and pumps:** separate tanks hold the piperidine solution, wash solvent, activated amino acids, and so on. Metering pumps or pressurised transfer deliver exact quantities in a fixed order set by the recipe.
- **Nitrogen supply and vacuum:** nitrogen keeps oxygen and moisture out and pushes liquids; vacuum helps drain and dry.
- **Waste handling:** every wash produces solvent waste that must be collected and treated.
- **Safety:** flammable solvents mean explosion-rated electrical equipment, grounding to prevent static, and vent systems (general knowledge).

**Sensors on this reactor (general knowledge):**
- **Temperature**: platinum resistance sensor in a thermowell. It works exactly as traced in file 03, Section 5.6: Pt100 → transmitter → 4–20 mA → PLC → screen → PID → jacket heating or cooling.
- **Pressure** in the vessel and across the filter (a rising pressure drop through the filter tells you the bed is clogging).
- **Level or weight** (load cells) so the controller knows how much liquid has been added.
- **In-line UV detector on the drain line.** This is the interesting one, explained next.

### 5.6 How the UV sensor tells you a step is finished

**Why it exists.** When piperidine removes an Fmoc cap, the cap leaves as a chemical that **absorbs ultraviolet light strongly** (general knowledge: the dibenzofulvene–piperidine adduct, measured at around 290–300 nm). The drain liquid therefore shows how much cap has just been removed. When no more is coming out, the step is complete.

**How a UV detector measures it (physics to number):**

```
  UV lamp ──► [lens] ──► flow cell (liquid passes through) ──► [filter/grating] ──► photodiode ──► amplifier
  (deuterium)              (short light path, a few mm)         (picks the wavelength)  (light→current)
```

1. A **lamp** (often deuterium) produces UV light.
2. The light goes through a **flow cell**, a small channel with quartz windows through which the drain liquid flows.
3. Molecules that absorb that wavelength take up some of the light. How much is described by the **Beer–Lambert law**: absorbance A = ε × c × l, where ε is how strongly the molecule absorbs, c is its concentration, and l is the light path length. More cap leaving means higher concentration, so higher absorbance (general knowledge).
4. A **photodiode** on the other side converts the remaining light into a tiny electric current. The electronics compare it with the light that went through when only clean solvent was present, and calculate absorbance.
5. The detector sends the number out as a **digital signal or a 4–20 mA signal** (for example 0–2 absorbance units scaled to 4–20 mA, so 0.5 AU would be 4 + 16 × 0.5/2 = 8 mA). Scaling works exactly like the temperature example in file 03, Section 5.6.
6. The controller reads it, shows an **absorbance trace** on the screen, and the recipe logic can say "repeat the deprotection until absorbance falls below a threshold, then go on to washing."

```
 absorbance
    │   ╭─╮
    │  ╱   ╲___
    │ ╱        ╲______________   <- falls back to baseline: step finished
    └──────────────────────────► time
      deprotection liquid draining
```

This is a good example of a sensor giving **process feedback** about the chemistry, not just a physical condition.

### 5.7 Who is involved
Production operators run the reactor under approved instructions. Quality Control tests raw materials and in-process samples. Engineering maintains the explosion-rated equipment and calibrates instruments. Quality Assurance reviews batch records. (See file 02.)

---

## 6. Step 3: cleavage and isolation

### 6.1 What happens

The finished chain is still anchored to the resin with all its permanent caps on. A strong acid mixture cuts it off and removes the caps at the same time.

- **Cleavage cocktail:** TFA with water, triisopropylsilane and dithiothreitol in the patent's analytical example (ratio 0.93:0.04:0.03:0.03), 2 hours at room temperature. [3] The small additives are **scavengers**: they grab the reactive fragments released from the caps so they don't damage the peptide.
- A milder alternative for some resins is 30% hexafluoroisopropanol in DCM for 1.5 hours. [3]
- The beads are filtered off, and the clear acid solution containing the peptide is **poured into 7 to 10 volumes of cold (0 °C) MTBE**. The peptide is not soluble in it, so it **precipitates as a solid**. [3]
- The solid is collected (centrifuged or filtered), washed with MTBE, and **vacuum-dried at roughly 27–40 °C overnight** to give the **crude peptide**. [3]

### 6.2 The equipment (general knowledge)

```mermaid
flowchart LR
    R["Resin with peptide"] --> CL["Cleavage reactor<br/>corrosion resistant<br/>jacketed, stirred"]
    CL --> FL["Filter<br/>remove spent resin"]
    FL --> PP["Precipitation vessel<br/>cold MTBE, stirred"]
    PP --> CE["Centrifuge or filter dryer<br/>collect solid"]
    CE --> DR["Vacuum dryer"]
    DR --> CR["Crude peptide"]
```

- **Cleavage reactor:** like the synthesis reactor but built for hot, strong acid. Temperature probe and jacket control the exotherm (heat released) when acid is added.
- **Precipitation vessel:** a cooled stirred tank. The addition rate and temperature affect the particle size and how easily the solid filters.
- **Centrifuge or agitated filter-dryer:** separates solid from liquid and, in a filter-dryer, dries it in the same closed unit, which reduces exposure to operators.
- **Vacuum system and solvent recovery:** TFA and MTBE are collected for treatment.
- **Sensors:** temperature (RTD, as in file 03), pressure/vacuum gauges, weight, and in the dryer, product temperature to know when drying is done.

The crude peptide is a mixture: the wanted tirzepatide plus related impurities such as missing amino acids, altered amino acids and incompletely removed caps.

---

## 7. Step 4: purification by preparative HPLC

### 7.1 The principle in plain words

**HPLC** is high-performance liquid chromatography: a way of separating the components of a mixture by pumping it at high pressure through a tightly packed tube (the **column**). The **reversed-phase** version works like this:

- The column is packed with tiny beads coated with **C18 chains**, which are oily (water-repelling). [3]
- The crude peptide in water-rich liquid sticks to the oily beads.
- The pumps then gradually increase the proportion of **acetonitrile** (an organic solvent) in the liquid. Different molecules let go of the beads at different acetonitrile levels depending on how oily they are, so they come off the column **one after another**.
- The wanted peptide and its impurities come out at slightly different times. The system **collects only the fractions containing the right peptide**.

The patent's laboratory example used a C18 column (10 µm particles), a mobile phase containing **0.1% TFA**, a 3-minute hold at 10% acetonitrile, then a **linear gradient from 20% to 55% acetonitrile over 23 minutes**, at ambient temperature. [3] That is a rise of about 1.5% acetonitrile per minute (35 ÷ 23). In manufacturing the same idea runs on much larger columns and volumes.

```
  % acetonitrile (B)
   55 |                         ╱
      |                     ╱
      |                 ╱                 gradient (illustrative shape)
   20 |   ______────╱
   10 |___╱  hold
      └──────────────────────────────► time (min)
        0    3                26
```

### 7.2 The equipment, part by part (general knowledge)

> **Full deep-dive:** [equipment/preparative-hplc-system.md](equipment/preparative-hplc-system.md) covers pumps, mixer, column, UV detector (physics to screen), pressure transmitters, fraction valves and control.

```
  Solvent A tank          Solvent B tank
  (water + 0.1% TFA)      (acetonitrile + 0.1% TFA)
        │                        │
     [pump A]                [pump B]        <- two high-pressure pumps
        └──────────┬─────────────┘
                [mixer]                       <- blends A and B to the set ratio
                   │
        crude peptide solution ──► [injector / load pump]
                   │
              ┌────┴────┐
              │ COLUMN  │  packed with C18 beads, held between two filter plates
              └────┬────┘
             [UV detector]  ──► signal to controller
                   │
        [fraction valve / collector] ──► fraction tanks (main cut) or waste
```

- **Solvent tanks and pumps:** two pumps deliver solvents A and B. The **gradient** is made by changing how fast each pump runs, so the mixture's composition slides from, say, 20% to 55% B on a schedule set in the method.
- **Mixer:** makes the combined liquid uniform before it reaches the column.
- **Column:** a stainless tube with a porous plate at each end holding the beads. Large production columns are often **dynamic axial compression** columns, where a piston presses the bed to keep it packed uniformly (general knowledge).
- **UV detector:** works exactly as explained in Section 5.6 (lamp, flow cell, photodiode, Beer–Lambert). Peptide bonds absorb strongly at short UV wavelengths (around 210–220 nm), so absorbance rises as peptide comes off the column (general knowledge). The trace of absorbance against time is the **chromatogram**.
- **Pressure transducers:** a diaphragm that bends slightly under pressure, with strain gauges that change resistance, giving an electrical signal. Used for pump pressure and column pressure drop. If pressure climbs, something is blocked, and the controller alarms or stops the run (general knowledge).
- **Flow meters and conductivity sensors** check pump delivery and buffer composition.
- **Fraction collection valves:** the controller opens a valve to the "product" tank while the peak is passing, and otherwise sends liquid to waste. This is automated by rules, such as "start collecting when absorbance rises above X% of the maximum, stop when it falls below Y%," and then confirmed by analysing each fraction.

### 7.3 How a reading becomes a decision

```mermaid
sequenceDiagram
    participant COL as Column outflow
    participant UV as UV detector
    participant PLC as Controller
    participant HMI as Screen
    participant FV as Fraction valve
    COL->>UV: liquid flows through flow cell
    UV->>PLC: absorbance as 4-20 mA or digital value
    PLC->>HMI: draw chromatogram trace
    PLC->>PLC: compare to collection rules, peak start threshold
    PLC->>FV: open valve to product tank
    FV->>COL: peak is collected
    PLC->>FV: close valve when absorbance falls below stop threshold
```

### 7.4 After the chromatography

- **Fraction analysis:** small samples from each fraction are analysed on a separate **analytical HPLC** to check purity. Fractions that meet the target are **pooled**; the others may be discarded or re-purified. (General knowledge.)
- **Often a second purification** with a different eluent (for example to change the counter-ion from TFA to acetate, as many peptide medicines do for tolerability). (General knowledge. I did not confirm the counter-ion used for tirzepatide.)
- **Concentration:** the pooled solution is dilute, so it is concentrated, often by **tangential flow filtration** (the same type of equipment as in file 03, Section 7.5). The patent excerpt mentions filtration conditions of about 10–34 °C, a crossflow of about 2.2 m/s, and a product concentration of about 40 mg/mL. [3]

---

## 8. Step 5: freeze-drying into drug substance

### 8.1 Why freeze-dry

A peptide kept dissolved can slowly degrade. Removing the water as a gentle step, without heating it, gives a **stable white powder** that stores well and can be weighed accurately (general knowledge). The patent excerpt I read does not describe this step [3], so this section is general practice.

### 8.2 How a freeze dryer works

> **Full deep-dive:** [equipment/freeze-dryer.md](equipment/freeze-dryer.md) covers chamber, shelves, condenser, vacuum system, both gauge types, the shelf-temperature loop, cycle control and sterilisation rules.

```
        ┌───────────── drying chamber ──────────────┐
        │  shelf  ═══════════  trays of product     │
        │  shelf  ═══════════  (shelves are heated  │       ┌────────────────┐
        │  shelf  ═══════════   or cooled by fluid) │──────►│ condenser      │ very cold plates
        └───────────────────────────────────────────┘ vapor │ (about -50 °C) │ trap water as ice
                  ▲ pressure gauge, product temp probe       └───────┬────────┘
                  │                                                   │
          heat-transfer fluid loop (chiller + heater)           vacuum pump
```

**Parts:** chamber with temperature-controlled shelves; a **condenser** much colder than the product that traps water vapour as ice; a **vacuum pump**; pressure gauges; **product temperature probes** (thermocouples or RTDs inside some containers); a refrigeration and heating loop; a controller. (General knowledge.)

**The cycle:**
1. **Freezing:** shelves are cooled (for example to −40 °C) so the solution becomes solid.
2. **Primary drying:** the chamber is put under strong vacuum and shelves are warmed slightly. Ice **sublimes** (turns directly to vapour) and flows to the condenser. Product temperature must stay below the point where the structure would collapse.
3. **Secondary drying:** shelves are warmed further (for example to 25–30 °C) to remove the bound water that remains.
4. The chamber is returned to atmospheric pressure with **dry nitrogen** and the product is sealed.

```
  Temperature / pressure over a cycle (illustrative)
   shelf temp    ____                         ╱‾‾‾‾‾‾
   (°C)       ‾‾‾    ╲___________________╱‾‾‾          secondary drying
                  freezing  primary drying
   chamber pressure:  atmospheric ──► strong vacuum held ──► back to nitrogen
   product temp:      follows shelf, then lags (sublimation cools it) ──► rises at the end
```

**Sensors and how they link up:** temperature probes (RTD or thermocouple) → transmitter → controller → HMI, as in file 03; **vacuum gauges** (a Pirani gauge senses heat loss to gas, a capacitance manometer senses a diaphragm moving, both general knowledge); and a comparison of the two gauge types is sometimes used to detect when primary drying has finished (general knowledge).

### 8.3 What comes out: drug substance

The result is a white to off-white powder. It is weighed, tested and stored in sealed containers at controlled conditions until needed. Typical tests include purity and impurity profile by HPLC, identity (mass spectrometry), peptide content, water content, residual solvents, counter-ion content, and bacterial endotoxin (general knowledge). The quality unit releases it for use, as in file 02. [9]

---

## 9. Step 6: drug product

The powder now has to become a **sterile liquid medicine in a pen**. This step is **aseptic processing**, which is why file 02 stresses clean rooms and quality controls for it.

### 9.1 Compounding (preparing the solution)

1. **Water for injection** and formulation salts are weighed into a **compounding vessel** with an agitator. The solution ingredients come from the label: sodium chloride and sodium phosphate dibasic heptahydrate for all presentations, plus benzyl alcohol, glycerin and phenol in the multi-dose presentation. [1]
2. The **tirzepatide powder** is dissolved to the target concentration.
3. **pH is adjusted** with hydrochloric acid or sodium hydroxide to the label range **6.5–7.5**. [1] This uses a **pH probe and control loop like the one in file 03, Section 5.7** (glass electrode, transmitter, controller, small acid/base additions).
4. Other checks: **temperature** (RTD), **weight** (load cells), **conductivity**, and samples for assay.

### 9.2 Sterile filtration

The solution is pushed through a **0.2 µm sterilising filter** into the sterile area. Before and after, a **filter integrity test** (for example a bubble-point or pressure-hold test, general knowledge) confirms the filter was not damaged. The US rules require written procedures to prevent microbial contamination in sterile products and "validation of all aseptic and sterilization processes." [6]

### 9.3 Aseptic filling

> **Full deep-dive:** [equipment/aseptic-filling-isolator-line.md](equipment/aseptic-filling-isolator-line.md) covers the isolator, HEPA airflow, pumps, checkweigher, differential pressure and particle monitoring, media fills and rules.

```mermaid
flowchart LR
    CP["Sterile filtered<br/>solution in tank"] --> FP["Filling pumps<br/>precise dose"]
    FP --> FN["Filling needles<br/>into cartridge, vial or syringe"]
    FN --> ST["Stopper inserted"]
    ST --> CR["Crimp or seal"]
    CR --> CW["Weight check<br/>of every container or sample"]
```

- **Where:** inside an **isolator** (a sealed glove-box-type enclosure) or a **restricted-access barrier system**, with HEPA-filtered air under positive pressure, which is what the US rules call for in aseptic processing areas. [7] Operators do not touch open product (general knowledge).
- **Containers:** the label shows single-dose pens, vials and a multi-dose KwikPen. [1] The glass cartridge or vial is pre-sterilised and washed.
- **Filling pumps:** peristaltic or rotary-piston or time-pressure pumps give a precise volume (for example 0.5 mL for a single-dose pen, 2.4 mL for a multi-dose container [1]). (General knowledge on pump types.)
- **Weight checks:** a scale or **load cell** checks the fill amount, and results feed back so the pump can be adjusted. This follows the principle that in-process controls must be in written procedures and applied to samples from each batch. [6]
- **Stoppering and sealing:** a stopper is placed, then the seal or crimp applied, to close the container.
- **Environmental monitoring:** particles counted in the air, settle plates and surface samples show whether the clean area stays clean (general knowledge).

### 9.4 Inspection and device assembly

- **Visual inspection** by trained people or automated cameras for particles, cracks and fill level.
- **Pen assembly:** the filled cartridge is placed into the pen body. Dose-setting mechanisms are tested for dose delivery accuracy (general knowledge).
- **Labelling, packaging and serialisation** (unique codes for traceability).
- **Cold storage:** the finished product is stored at **2–8 °C**, and should not be frozen. [1] **Cold chain** logistics follow, with temperature loggers in shipments (general knowledge).

### 9.5 Release
After the batch record review, the quality unit approves or rejects the batch. [9] Under US rules, each batch needs laboratory confirmation of conformance to final specifications before release, and special tests for sterile products such as sterility and pyrogen tests. [8] A stability programme then determines storage conditions and expiry. [8]

---

## 10. Testing along the way

General knowledge on typical tests, with the regulatory anchors cited:

| Stage | Test | What it tells you |
|---|---|---|
| Raw materials | Identity and purity of amino acids, reagents, solvents | Right starting materials. At least one identity test per component is required. [9] |
| During synthesis | UV trace of deprotection, sampled test cleavages analysed by HPLC and mass spectrometry | Whether each stage worked |
| Crude peptide | Purity and impurity profile by HPLC | How much work purification must do |
| Purification | Analytical HPLC on each fraction | Which fractions to pool |
| Drug substance | Identity (mass), purity, impurities, content, water, residual solvents, endotoxin | Fit to become medicine |
| Drug product | Assay (strength), pH, appearance, particles, sterility, endotoxin, container closure integrity, pen dose accuracy | Safe and correct to inject |
| Stability | Samples stored and tested over time | Shelf life and storage conditions [8] |

Related impurities are the main peptide-specific challenge: chains missing an amino acid, extra amino acids, altered amino acids, and incompletely deprotected molecules. These look very much like the real product, so the analytical methods must be sensitive and well validated (general knowledge). The US rules require that test methods have established accuracy, sensitivity, specificity and reproducibility. [8]

---

## 11. The rules over each stage

| Topic | What applies |
|---|---|
| **Overall GMP** | CGMP for finished drugs (21 CFR Part 211) covers drug product manufacture. Stage-specific rules cited in this file include in-process controls and validation of aseptic and sterilisation processes [6], HEPA air for aseptic areas [7], laboratory controls, calibration, release testing and stability [8], and batch records and review [9]. |
| **Active ingredient (API) GMP** | Manufacture of the active ingredient (drug substance) follows its own international GMP guidance for APIs (ICH Q7, general knowledge; not read for this file). |
| **Equipment calibration** | Instruments and gauges calibrated on a written schedule; failing instruments may not be used. [8] This covers the temperature, pressure, UV and weighing instruments in this file. |
| **Quality unit authority** | Approves or rejects materials, procedures and batches (file 02). [9] |
| **Regulatory pathway** | Mounjaro appears in Drugs@FDA under NDA application number 215866 [1], a drug application, in contrast to a biologic's BLA (see `medicine-types.md`). |
| **Storage and distribution** | Label storage conditions: 2–8 °C, no freezing, protect from light. [1] |

---

## 12. Side by side

```mermaid
flowchart TB
    subgraph MAB["Monoclonal antibody (file 03)"]
        M1["Cell bank"] --> M2["Seed train"] --> M3["Bioreactor<br/>12 to 14 days"] --> M4["Harvest"] --> M5["Protein A and<br/>polishing columns"] --> M6["Virus steps"] --> M7["UF/DF"] --> M8["Fill"]
    end
    subgraph TZP["Tirzepatide (this file)"]
        T1["Amino acids on resin"] --> T2["Stepwise synthesis<br/>or fragments"] --> T3["Cleave and precipitate"] --> T4["Preparative HPLC"] --> T5["Freeze dry"] --> T6["Formulate"] --> T7["Sterile filter"] --> T8["Fill into pen"]
    end
```

| Question | Antibody | Tirzepatide |
|---|---|---|
| Where does the molecule come from? | Cells make it | Chemists build it |
| Biggest manufacturing risk | Microbial or viral contamination, cell variability | Hazardous chemistry, look-alike impurities, solvent handling |
| Key "heart" equipment | Bioreactor | Synthesis reactor and preparative HPLC |
| How purified | Protein A and other columns, virus removal | Preparative HPLC |
| Sensors that matter most | Temperature, pH, dissolved oxygen | Temperature, pressure, UV absorbance, vacuum |
| Final steps | Same: sterile filter, aseptic fill | Same: sterile filter, aseptic fill |

What they **share** is notable: temperature probes and control loops, pH probes, filters, filling lines and the quality system from file 02. Once you understand the sensor chain from file 03, you can read the same pattern in any equipment.

---

## 13. Glossary

| Term | Plain meaning |
|---|---|
| **Peptide** | A short chain of amino acids (here 39). [1] |
| **Tirzepatide** | The active ingredient of Mounjaro. [1] |
| **Aib** | Aminoisobutyric acid, an unnatural amino acid in tirzepatide. [1] |
| **SPPS** | Solid-phase peptide synthesis: building a peptide on resin beads. [3] |
| **Fmoc** | A removable cap on the nitrogen end of each amino acid. [3] |
| **Resin** | The plastic beads the peptide is anchored to. [3] |
| **Coupling / deprotection** | Attaching the next amino acid / removing its temporary cap. [3] |
| **Native chemical ligation** | Joining two peptide fragments through a cysteine. [3] |
| **Cleavage** | Cutting the peptide off the resin with strong acid. [3] |
| **Scavenger** | Additive that traps reactive by-products during cleavage. |
| **HPLC / RP-HPLC** | High-performance liquid chromatography / reversed-phase version. [3] |
| **Gradient** | Planned change in solvent mix over time. |
| **Chromatogram** | The graph of detector signal against time. |
| **Beer–Lambert law** | Absorbance = ε × concentration × path length. |
| **Lyophilisation** | Freeze-drying. |
| **Sublimation** | Ice turning straight into vapour. |
| **Drug substance / drug product** | The purified peptide powder / the final medicine. |
| **Aseptic filling** | Filling a sterile product without letting microbes in. [6][7] |
| **Isolator / RABS** | Enclosed barriers that protect the filling area. |
| **KwikPen** | The label's name for a single-patient-use multi-dose pen. [1] |

---

## 14. Self-check questions

1. Why is there no bioreactor in the Mounjaro process? What replaces it?
2. List three features of the tirzepatide molecule from the label and say what each might be for.
3. Walk through one SPPS cycle. Why are caps (protecting groups) necessary?
4. If each coupling is 99% efficient, what overall yield do you expect for 39 steps? Why does this push manufacturers toward fragments?
5. Trace the UV absorbance signal from the flow cell to a decision on the screen. What law links absorbance to concentration?
6. What does the gradient in preparative HPLC do, and how does the system decide when to collect a fraction?
7. Explain primary drying in a freeze dryer. What is the role of the condenser and the vacuum?
8. Which ingredients in the multi-dose product protect against microbes, and which adjust pH?
9. Why must the filling area use HEPA air under positive pressure, and what does validation of an aseptic process mean?
10. How does a product's amino acid count influence how regulators classify it?
11. Compare which sensors matter most for the antibody process and for the peptide process.

---

## 15. Where to go deeper next

Each could become its own file with the same layout (what it is, parts, connections, sensors, rules, resources):

1. `peptide-synthesis-reactors-and-synthesizers.md`
2. `preparative-hplc-systems.md`
3. `uv-detectors-and-analytical-instruments.md` (including analytical HPLC and mass spectrometry)
4. `freeze-dryers-lyophilisation.md`
5. `aseptic-filling-isolators-and-pen-assembly.md`
6. `instrumentation-and-control-loops.md` (shared with file 03)
7. `solvent-handling-and-hazardous-area-design.md`
8. `peptide-impurities-and-analytical-control.md`
9. `regulatory-pathways-nda-vs-bla.md`

---

## 16. Resources

All web pages were read on 29 Nov 2026.

### Numbered sources

1. **US FDA, Mounjaro (tirzepatide) prescribing information**, Drugs@FDA, application number 215866 (2026 label). Used for the chemical description, molecular weight, formula, presentations and strengths, composition, pH range and storage. The label does not describe how tirzepatide is manufactured. https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
2. **Eli Lilly and Company, "Lilly reports second-quarter 2026 financial results…"** (investor release). Used for Q2 and first-half 2026 revenue by product (Mounjaro, Zepbound, total). https://investor.lilly.com/news-releases/news-release-details/lilly-reports-second-quarter-2026-financial-results-raises-full
3. **US Patent 12,304,938 B2, "Processes and intermediates for preparing tirzepatide"** (Google Patents; excerpt read). Example synthetic routes: resins, Fmoc chemistry, protecting groups, coupling and deprotection conditions, native chemical ligation, side-chain attachment, cleavage, precipitation and preparative HPLC conditions. Laboratory-scale; does not describe freeze-drying. https://patents.google.com/patent/US12304938
4. **TE Connectivity, "Understanding RTDs"** and 5. **control.com, "Temp Sensing with RTDs"**: the temperature sensor chain referred to in this file (see file 03, Section 5.6). https://www.te.com/usa-en/products/sensors/temperature-sensors/resources/understanding-rtds.html and https://control.com/technical-articles/temp-sensing-with-rtds-wiring-connection-and-transmitter-setup/
6. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§§ 211.100, 211.110, 211.113). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
7. **US eCFR, 21 CFR Part 211 Subpart C, "Buildings and Facilities"** (§ 211.42, HEPA air for aseptic processing). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-C
8. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§§ 211.160 calibration, 211.165 release testing, 211.166 stability, 211.167 special testing). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
9. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (batch records and review) https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J, and **Subpart E, "Control of Components"** (identity testing of components) https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-E

The equipment deep-dive files in the `equipment/` folder add further sources (peptide synthesis, HPLC, freeze-drying, pressure sensors, load cells, the FDA aseptic processing guidance and Annex 1).

Internal references: [01-pharma-industry-overview.md](01-pharma-industry-overview.md), [02-manufacturing-organisation-departments.md](02-manufacturing-organisation-departments.md), [medicine-types.md](medicine-types.md), [03-mab-end-to-end-process-and-bioreactor.md](03-mab-end-to-end-process-and-bioreactor.md) (temperature-loop and pH-loop sensor chains, TFF).

### Material from general knowledge (no single source consulted)

Please verify these against textbooks or product documentation before relying on them formally:

- **Why the molecule is built the way it is:** the fatty diacid and albumin binding, the role of Aib, the dual GIP/GLP-1 action, and that Zepbound is the same molecule under another brand.
- **FDA's 40-amino-acid peptide/protein dividing line** and the description of tirzepatide as regulated under an NDA (the NDA number comes from the label's database entry [1]; the classification explanation is general knowledge).
- **Equipment descriptions** in Sections 5.5, 6.2, 7.2, 8.2 and 9: synthesis reactors, filter-dryers, preparative HPLC systems and axial compression columns, freeze dryers, isolators and filling pumps; explosion-protection practice; transducers and vacuum gauges; and the sensor-to-screen explanations (UV detector working, Beer–Lambert law, pressure transducers, 4–20 mA scaling example for absorbance).
- **Chemistry background:** the UV absorbance of the Fmoc-removal by-product, scavenger roles, the 0.99³⁹-type yield arithmetic, why fragments are used, and the peptide-bond UV absorbance range for HPLC.
- **Freeze-drying cycle values** (shelf temperatures, condenser temperature) and the explanation of primary and secondary drying.
- **Roles of the formulation ingredients** (buffer, preservative, tonicity) in Section 1.3; the label lists ingredients but not their roles.
- **Peptide-specific quality topics** (related impurities, counter-ion exchange, typical test lists, ICH Q7 for API GMP).
- **The patent examples are laboratory-scale.** Lilly's real commercial process, scale, route, equipment and parameters are not public and may differ.
