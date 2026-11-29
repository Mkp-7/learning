# 03 · A Biologic from Start to Finish: Making a Monoclonal Antibody, with the Bioreactor Explained Part by Part

*Domain: pharma manufacturing · Level: in depth · Written 29 Nov 2026 · Builds on [01-pharma-industry-overview.md](01-pharma-industry-overview.md), [02-manufacturing-organisation-departments.md](02-manufacturing-organisation-departments.md) and [medicine-types.md](medicine-types.md)*

**How to read this file.** It follows one real kind of biologic, a **monoclonal antibody (mAb)**, from a frozen vial of cells to a sealed vial of medicine. Whenever the story reaches a machine, the file stops and explains that machine: what it is made of, how it works, how it is connected, and how the numbers on its screen get there. The **bioreactor** gets the deepest treatment (Section 5), including a full walk through one sensor: how a temperature reading is born inside the vessel, travels through wires, appears on a screen, and triggers a change.

Numbers in square brackets, like [3], point to the Resources section. Typical values (for example "37 °C" or "pH 7.0") are **illustrative of common practice**, not a recipe for any real product. Real values are set by each product's approved process. The Resources section lists which statements come from the cited sources and which come from general knowledge.

---

## Contents

1. [What we are making](#1-what-we-are-making)
2. [The whole process on one page](#2-the-whole-process-on-one-page)
3. [Step 1: cells and media](#3-step-1-cells-and-media)
4. [Step 2: growing the cells up (the seed train)](#4-step-2-growing-the-cells-up-the-seed-train)
5. [Step 3: the production bioreactor, in full depth](#5-step-3-the-production-bioreactor-in-full-depth)
6. [Step 4: harvest and clarification](#6-step-4-harvest-and-clarification)
7. [Step 5: purification (downstream)](#7-step-5-purification-downstream)
8. [Step 6: from bulk drug substance to filled vial](#8-step-6-from-bulk-drug-substance-to-filled-vial)
9. [Testing along the way (QC) and who does what](#9-testing-along-the-way)
10. [The rules that sit over each stage](#10-the-rules-that-sit-over-each-stage)
11. [Glossary](#11-glossary)
12. [Self-check questions](#12-self-check-questions)
13. [Where to go deeper next](#13-where-to-go-deeper-next)
14. [Resources](#14-resources)

---

## 1. What we are making

### 1.1 What a monoclonal antibody is

Your immune system makes **antibodies**: Y-shaped proteins that stick to a specific target (a virus, a cancer cell marker, an inflammation signal). A **monoclonal antibody** is a single, identical kind of antibody, produced in large quantity as a medicine. All the antibody molecules in a vial are meant to be copies of each other, and each one is built to latch onto the same target.

```
          target-binding tips
            (the "business end")
              \         /
               \       /
          ──────\     /──────      <- two "arms" (Fab): each holds one
         /       \   /       \        target-binding site
        │         \ /         │
        │          │          │
                   │               <- the "stem" (Fc): the part that
                   │                  Protein A grabs during purification
                   │
```

A typical antibody has a molecular weight of about 150,000 daltons (general knowledge), vastly bigger than aspirin at about 180. That size is why it must be made by living cells and not by a chemical reaction.

### 1.2 Why this makes a good teaching example

- It is a **biologic**, so it shows the biological production logic from [medicine-types.md](medicine-types.md): complex, heat-sensitive, vulnerable to microbial contamination, and needing aseptic principles from the earliest steps. [9]
- It uses the most common industrial recipe in biotech (cells in a stirred-tank bioreactor, then a standard series of purification steps), so what you learn transfers to many products.
- Almost every type of pharma equipment appears somewhere along the path: sterilisers, bioreactors, pumps, filters, chromatography skids, filling lines.

### 1.3 Why the process matters more for a biologic

For a tablet, you can often confirm the product by testing the finished tablet. For a biologic, the molecule is large and complicated, and small changes in how the cells were grown can change the product (general knowledge, consistent with [9]). This is why the phrase "**the process defines the product**" is so common in biotech, and why the sensors and control loops in Section 5 are not a technical detail but part of product quality.

---

## 2. The whole process on one page

The process has two halves. **Upstream** is where living cells make the antibody. **Downstream** is where the antibody is separated from everything else and made into a medicine.

```mermaid
flowchart LR
    subgraph UP["UPSTREAM  (cells make the antibody)"]
        A["Frozen cell bank vial"] --> B["Thaw and wake up"]
        B --> C["Seed train: small to large flasks and bags"]
        C --> D["Production bioreactor<br/>about 12 to 14 days"]
    end
    subgraph DOWN["DOWNSTREAM  (purify it)"]
        E["Harvest and clarify<br/>remove cells"] --> F["Protein A capture<br/>chromatography"]
        F --> G["Low pH virus<br/>inactivation hold"]
        G --> H["Polishing<br/>chromatography"]
        H --> I["Virus filtration"]
        I --> J["Concentrate and<br/>buffer exchange<br/>UF/DF"]
    end
    subgraph FIN["FINISHING"]
        K["Bulk drug substance"] --> L["Formulate and<br/>sterile filter"]
        L --> M["Aseptic fill<br/>into vials or syringes"]
        M --> N["Inspect, label, pack"]
    end
    D --> E
    J --> K
```

A rough timeline for one batch (general knowledge, illustrative):

```
 Weeks 1-3         Day 0 ................. Day 14     Day 14-18         Days 18+
 ┌───────────┐    ┌───────────────────────────┐    ┌──────────────┐   ┌───────────┐
 │ Seed train│ -> │ Production bioreactor run │ -> │ Harvest +    │ ->│ Fill and  │
 │ (scale-up)│    │ (cells grow, make mAb)    │    │ purification │   │ release   │
 └───────────┘    └───────────────────────────┘    └──────────────┘   └───────────┘
```

---

## 3. Step 1: cells and media

### 3.1 The cell line

Most commercial antibodies are produced in **Chinese Hamster Ovary (CHO) cells** (general knowledge). The cells were engineered once, long before manufacturing, to carry the genetic instructions for the antibody. One engineered cell was selected, multiplied, and frozen as a **cell bank**.

Two layers of banks are typical (general knowledge):

| Bank | What it is | Use |
|---|---|---|
| **Master Cell Bank (MCB)** | The original, thoroughly tested stock, stored in many vials | Source for everything; rarely used |
| **Working Cell Bank (WCB)** | Made from one MCB vial; also tested | Each manufacturing campaign starts from a WCB vial |

The banks are kept in liquid-nitrogen storage at about −150 °C or colder, with backup and monitoring (general knowledge). Cell banks are tested for viral and other contamination because the whole product comes from them. The international guideline for this is ICH Q5A, "Viral Safety Evaluation of Biotechnology Products Derived from Cell Lines of Human or Animal Origin." The EMA page lists the current revision, Q5A(R2), as effective 14 June 2024. [10]

### 3.2 The growth medium

Cells in a tank cannot eat food from a kitchen. They are given **culture medium**: a precisely made liquid containing sugars (glucose), amino acids, vitamins, salts, trace metals and growth-supporting proteins or chemicals, dissolved in purified water (general knowledge). Modern mediums are usually "chemically defined," meaning every ingredient is known, which helps consistency.

Equipment: medium is mixed in a **preparation tank or single-use bag** with an agitator, weighed ingredients, and a **conductivity and pH check**, then pushed through a **0.2 µm sterilising-grade filter** into the bioreactor or a holding bag (general knowledge). Notice the same 0.2 µm filter size used on bioreactor gas lines [1].

---

## 4. Step 2: growing the cells up (the seed train)

One frozen vial holds only a few million cells, while a production bioreactor needs billions of cells in thousands of litres. Getting from one to the other takes several expansion steps, called the **seed train** (general knowledge).

```mermaid
flowchart LR
    V["Thawed vial<br/>about 1 mL"] --> S1["Shake flask<br/>about 0.1 L"]
    S1 --> S2["Larger flasks or rocking bags<br/>about 1 to 20 L"]
    S2 --> S3["Seed bioreactor<br/>about 50 to 200 L"]
    S3 --> S4["N-1 bioreactor<br/>about 500 L"]
    S4 --> P["Production bioreactor<br/>about 2,000 L"]
```

*(Volumes are illustrative; real trains vary a lot.)*

At each step, a portion of the culture is transferred to a larger container with fresh medium, about every 3 to 4 days, when the cells have multiplied enough. Equipment along the way:

- **Shake flasks on an orbital shaker** inside a CO₂ incubator (small scale).
- **Rocking-motion bags** (a bag on a platform that rocks, mixing without an impeller).
- **Small stirred-tank bioreactors**, single-use or stainless steel.

The same sensors and controls in Section 5 are used in the seed bioreactors, only on a smaller scale. A common modern trick is the **N-1 step**, where the last seed bioreactor is run at high density to give the production bioreactor a fast start (general knowledge).

Counting cells at each transfer is a QC and operations task. The usual device is an automated cell counter that stains cells with a dye to tell **viable cell density (VCD)** (live cells per millilitre) and **viability** (percentage alive) (general knowledge).

---

## 5. Step 3: the production bioreactor, in full depth

### 5.1 What a bioreactor is, in plain words

A bioreactor is a **tank that keeps cells alive and productive**. Cells are fussy. They need the right temperature, acidity, oxygen, food and gentle mixing, and they must be kept completely free of other microbes. The bioreactor's whole job is to hold all of these things steady for about two weeks, while the cells multiply and release antibody into the liquid.

It is called a **stirred-tank bioreactor** because the main method of mixing is an impeller turning inside a tank. It is by far the most common type for mAbs. [1][2]

### 5.2 What gets controlled

Think of the bioreactor as a living room with six thermostats:

| What is controlled | Typical target (illustrative) | Why it matters |
|---|---|---|
| **Temperature** | About 36.5 to 37 °C at first, often lowered to about 31 to 34 °C later | Cells grow best near body temperature; a lower temperature later can slow growth and favour antibody production (general knowledge) |
| **pH** (acidity) | About 6.8 to 7.2 | Cell enzymes work in a narrow window; waste products (lactic acid, CO₂) push pH down |
| **Dissolved oxygen (DO)** | About 30 to 60% of air saturation | Cells need oxygen to burn sugar for energy, but oxygen barely dissolves in water |
| **Agitation** (stirring speed) | Set so that mixing is good but not harsh | Spreads oxygen, food and heat; too fast damages cells |
| **Gas flow and composition** | Mix of air, oxygen, nitrogen and CO₂ | The main way oxygen goes in and CO₂ comes out |
| **Nutrient feeds and level** | Feed added in portions or continuously; volume tracked | Replaces consumed food (glucose, amino acids) |

Also monitored: **pressure**, **foam**, **volume or weight**, and often **viable cell density and metabolite levels** (glucose, lactate) through samples. Cell-density probes exist (general knowledge). Note that the US rules for in-process control require written procedures describing the controls and tests on samples from each batch to assure uniformity [5].

### 5.3 The anatomy of a stirred-tank bioreactor

```
                         ┌── motor and drive (turns the shaft)
                         │
        gas OUT ──► [exhaust filter 0.2 µm] ──► [condenser]       ◄── dry gas leaves
        pressure ───[pressure sensor / relief valve]
                         │
 ┌───────────────────────┼──────────────────── HEAD PLATE (lid) ─────────────────────┐
 │  ports:  seed in │ feed in │ acid/base in │ antifoam in │ sample │ probes (sensors)│
 └────┬──────┬───────┬─────────┬───────────────────────────────────────────┬─────────┘
      │      │       │         │      shaft                                │
      │      │       │         │        │                                  │
 ╔════╧══════╧═══════╧═════════╧════════╧══════════════════════════════════╧═════════╗
 ║  VESSEL WALL   ░ ░ ░ jacket (water flows here to heat or cool) ░ ░ ░             ║
 ║                                                                                   ║
 ║    ~~~~~~~~~~~~~~~~~~~~~~~~ liquid level (culture) ~~~~~~~~~~~~~~~~~~~~~~~~~~     ║
 ║  ┃baffle        │  ● temperature probe     ● pH probe      ● DO probe      baffle┃ ║
 ║  ┃              │  (in thermowell)                                               ┃ ║
 ║  ┃        ┌─────┴─────┐  upper impeller                                         ┃ ║
 ║  ┃        └─────┬─────┘                                                         ┃ ║
 ║  ┃              │                                                               ┃ ║
 ║  ┃        ┌─────┴─────┐  lower impeller                                         ┃ ║
 ║  ┃        └───────────┘                                                         ┃ ║
 ║  ┃    o  o  o  o  o   <- sparger: releases gas bubbles                          ┃ ║
 ╚══╧═══╧═══════════════╧═══════════════════════════════════════════════════════════╧═╝
        │ bottom valve: harvest / drain          │ load cells under vessel (weight)
```

*(A simplified, not-to-scale schematic. Real designs differ in layout.)*

### 5.4 The parts, one by one

#### The vessel
The tank that holds the culture. It can be **glass** (small scale), **stainless steel** (large, reusable, cleaned and steam-sterilised in place), or a **pre-sterilised single-use plastic bag** supported by a rigid holder (these are thrown away after each batch). [1][2] Single-use saves cleaning and cleaning-validation effort but creates plastic waste and has its own supplier-quality considerations (general knowledge).

#### The jacket (temperature control surface)
A hollow layer around (or under) the vessel wall where water is circulated. Warm water adds heat, cold water removes heat. Heated blankets and internal heating coils are alternatives. [1][2] In larger plants a **temperature control unit (TCU)** supplies the water, with a heater, a cooler, a pump and valves (general knowledge). Section 5.6 shows how it is driven.

#### The impeller, shaft and drive (the stirring system)
- **Impeller:** the paddle-like blades that stir the liquid. It also helps distribute heat and breaks up large gas bubbles into smaller ones, so its size, height and shape determine how much power can be put in. [1][2]
- **Shaft:** the rod connecting the motor to the impeller (general knowledge).
- **Drive motor:** usually on top, with a **variable-frequency drive (VFD)** that changes the motor speed on command, and a **tachometer** that reports the actual rpm (general knowledge).
- **Shaft seal:** where the shaft enters the sterile tank, something must stop microbes getting in. Stainless tanks use a **mechanical seal** (often double, with a sterile barrier fluid). Some designs avoid a hole altogether by transmitting motion through **magnetic coupling**. In a single-use bag, the impeller is built into the bag and is driven from outside (general knowledge).
- Impeller types vary (general knowledge): **pitched-blade** and **marine** impellers push liquid up or down in a gentle axial pattern, while **Rushton** turbines throw liquid sideways in a radial pattern. Cell culture usually prefers gentler axial types because mammalian cells are fragile and have no cell wall.

#### The baffles
Fixed vertical plates on the inside wall. They stop the whole liquid from just spinning round in a vortex, so the impeller mixes properly. [1][2]

#### The sparger
The device at the bottom that **blows gas into the liquid as bubbles**. [1][2]
- **Microsparger:** sintered or drilled plate, makes small bubbles (more surface area, better oxygen transfer, but can make foam and harms cells at the bubble burst). Often stainless steel. [1][2]
- **Macrosparger (ring sparger):** a pipe ring with holes, makes larger bubbles, lower oxygen transfer, gentler. [1][2]
Which is used depends on how much oxygen the bioreactor needs.

#### Overlay gas inlet
Gas can also be blown over the surface (headspace). That provides oxygen by diffusion across the surface and helps remove CO₂. [1][2]

#### Ports on the head plate
Dedicated openings for adding the seed culture, feed medium, supplements, acid and base, and for drawing samples and harvesting. They reduce the contamination risk compared with syringes and needles. [1][2] Valves and clamps close unused lines. [1] Port connections use **aseptic connectors** or steam-sterilisable fittings (general knowledge).

#### Exhaust (off-gas) line
Gas leaving the vessel passes through a **0.2 µm sterile filter** so microbes cannot enter backwards. If foam climbs into this filter it can block it, which raises pressure. [1] Many systems add a **condenser** (a cold surface) so water vapour drops back instead of wetting the filter (general knowledge).

#### Pressure safety
A **pressure sensor** monitors the vessel. A **safety interlock** stops aeration if pressure exceeds a set limit [1], and a **pressure relief valve or rupture disc** is the mechanical last resort (general knowledge).

#### Foam control
Bubbling creates foam. A **foam probe** sits above the liquid. When foam reaches its tip, it completes an electrical circuit and triggers a small dose of **antifoam** from a pump. [1][2]

#### Weight or level
Many production bioreactors sit on **load cells** (strain-gauge weight sensors) so the controller knows the culture volume as feeds go in and samples go out (general knowledge).

#### Feed and addition pumps
**Peristaltic pumps** squeeze flexible tubing with rollers, pushing liquid along without touching the pump parts, which suits sterile work. Flow is proportional to roller speed, and is checked by weighing (general knowledge). They deliver feed, acid, base and antifoam.

#### Gas supply: mass flow controllers
Compressed air, oxygen, nitrogen and CO₂ each pass through a **mass flow controller (MFC)**, a device that measures and regulates how much gas flows. [1] A thermal MFC works by gently heating a small gas stream and measuring how much heat the flow carries away, which tells the flow rate; an internal valve then opens or closes to reach the setpoint (general knowledge).

#### Probes (sensors) at a glance

| Sensor | Measures | Principle (short) |
|---|---|---|
| Temperature | °C | Platinum resistance (RTD), Section 5.6 |
| pH | Acidity | Glass electrode voltage, Section 5.7 |
| Dissolved oxygen | % air saturation | Optical luminescence or polarographic, Section 5.8 |
| Pressure | Vessel pressure | Diaphragm strain or capacitance (general knowledge) |
| Foam | Presence of foam | Conductivity circuit [1] |
| Weight | Culture mass | Load cell strain gauges |
| Agitator speed | rpm | Tachometer |
| Off-gas CO₂/O₂ (optional) | Gas composition | Infrared / paramagnetic or similar (general knowledge) |
| Viable cell density (optional) | Live cell amount | Capacitance (general knowledge) |

### 5.5 How a machine like this is connected: utilities and the control system

#### Utilities (what feeds the bioreactor)

```mermaid
flowchart TB
    STEAM["Clean steam<br/>sterilises vessel and lines"] --> BR(("Bioreactor"))
    WFI["Purified water<br/>medium make-up and rinsing"] --> BR
    GAS["Compressed air, O2, N2, CO2<br/>via mass flow controllers"] --> BR
    TCU["Hot and cold water<br/>via temperature control unit<br/>to the jacket"] --> BR
    POWER["Electric power<br/>motor, pumps, instruments"] --> BR
    BR --> OFF["Off-gas through sterile filter"]
    BR --> HARV["Harvest line"]
```

**Sterilisation.** Stainless steel vessels and their lines are normally **sterilised in place (SIP)** with pressurised steam, then cooled, and kept under slight positive pressure so that air leaks out rather than in (general knowledge). **Cleaning in place (CIP)** with cleaning solutions comes between batches. The facility design requires, for aseptic processing, "an air supply filtered through high-efficiency particulate air filters under positive pressure" [6]. Single-use bags arrive pre-sterilised, so SIP is skipped (general knowledge).

#### The control system (the electronic brain)

Four layers, from the metal to the human (general knowledge):

1. **Field devices:** sensors and actuators on the vessel.
2. **Transmitters and I/O cards:** convert raw sensor signals into standard electrical signals and then into numbers.
3. **Controller (PLC or DCS):** the computer that runs the control logic, 10 or more times per second.
4. **Operator interface (HMI/SCADA):** the screen where people see and change things, plus a **data historian** that stores everything.

```mermaid
flowchart LR
    S["Sensor in the vessel"] --> T["Transmitter<br/>signal conditioning"]
    T -->|"4-20 mA or digital"| IO["Input card<br/>analog to digital"]
    IO --> PLC["Controller PLC/DCS<br/>scaling, alarms, PID"]
    PLC --> HMI["Operator screen HMI"]
    PLC --> HIST["Data historian<br/>batch record data"]
    PLC --> OUT["Output card<br/>digital to analog"]
    OUT --> ACT["Actuator<br/>valve, pump, VFD"]
    ACT --> VESSEL["Bioreactor"]
    VESSEL --> S
    HMI -->|"operator changes setpoint"| PLC
```

This **closed loop** is the heart of automation: measure, compare with the target, act, then measure again. Everything in the next three sections is a specific example of this loop.

### 5.6 The temperature loop, from physics to the screen and back

This section follows one number, the culture temperature, through the whole chain.

#### Step A: the sensor, a platinum resistance thermometer (RTD, often "Pt100")

**The principle.** The electrical resistance of platinum metal rises predictably as temperature rises. An RTD is a **passive** sensor: it makes no signal of its own. An instrument must pass a small current through it and measure the resulting voltage to work out the resistance. [3]

**Pt100 in numbers.** "Pt100" means platinum with **100 Ω at 0 °C** and a standard temperature coefficient of about 0.385 Ω per °C. [3]

| Temperature (°C) | Resistance (Ω) |
|---|---|
| 0 | 100.00 |
| 10 | 103.90 |
| 20 | 107.79 |
| 50 | 119.40 |
| 100 | 138.50 |

(from [3])

For the culture temperature of 37 °C, the resistance is about **114.4 Ω** (calculated from the standard platinum equation R = 100 × (1 + 0.0039083·T − 0.0000005775·T²), general knowledge). Near 37 °C, each 1 °C change alters the resistance by roughly **0.39 Ω**, so a change of 0.1 °C is only about 0.04 Ω. The electronics must therefore measure tiny resistance changes accurately.

**Accuracy classes.** Pt100 sensors are sold in tolerance classes. Class A is ±(0.15 + 0.002·|T|) °C, class B is ±(0.3 + 0.005·|T|) °C. [3] At 37 °C that is about ±0.22 °C for class A (calculated from the formula in [3]).

**How it is built for a bioreactor** (general knowledge):
- The platinum element (a thin film on ceramic, or fine wire) sits in the tip of a metal tube called the **sheath**.
- The sheath goes into a **thermowell**, a closed-end stainless tube welded into the vessel, so the sensor never touches the culture and can be removed for calibration without opening the sterile boundary. A little heat-conducting paste or fill helps heat travel from the thermowell wall to the sensor.
- Lead wires run out through a **connection head** into a cable.
- The sensor measures the temperature of the **liquid** because the thermowell tip is submerged in the culture and well mixed by the impeller.

**Two small problems and their fixes.**
1. **Self-heating.** The measuring current itself warms the sensor (power = current² × resistance). Typically a current of 1 mA or less is used, with 5 mA a maximum before the error becomes a concern. At 1 mA through 100 Ω, only about 0.1 mW is dissipated. [3]
2. **Wire resistance.** Long cables add their own resistance, which would be misread as heat. With a slope of about 0.385 Ω per °C, 1 Ω of extra lead resistance would read about 2.6 °C too high. The fix is more wires. A **2-wire** hookup does not compensate, a **3-wire** hookup measures and cancels most of the lead error (the common industrial choice), and a **4-wire** hookup measures the sensor's resistance without the leads' influence and gives the best accuracy. [3]

```
   Pt100 element                         3-wire connection
      ┌────┐         wire 1 ─────────────────────────┐
      │ Rt │─────────wire 2 ──────────────────────── │  to transmitter
      └────┘─────────wire 3 ─────────────────────────┘
        │              (wire 3 lets the instrument measure and subtract lead resistance)
   thermowell tip
   in the culture
```

#### Step B: the transmitter turns resistance into a standard signal

An RTD gives only a resistance, so a **transmitter** converts it into a standard industrial signal. [4] Inside, the transmitter:
1. Pushes a tiny known current through the sensor and measures the voltage (so resistance = voltage ÷ current) (general knowledge).
2. Uses the standard resistance-to-temperature table or equation to convert resistance to °C. This is called **linearisation**, since resistance vs temperature is a slight curve (general knowledge).
3. Scales that temperature into a **4–20 mA current**: 4 mA means the bottom of the configured range, 20 mA the top. [4]

In the example in [4] a transmitter was configured for a 3-wire Pt100, a 0–150 °C range and a 4–20 mA output, powered from an 8–36 V DC loop. The scaling is linear:

**Current (mA) = 4 + 16 × (T − T_low) ÷ (T_high − T_low)** [4]

Why 4 mA and not 0 mA at the bottom? Because a reading of 0 mA can then only mean a **broken wire or dead loop**, not "zero degrees." That "live zero" is a built-in fault detector (general knowledge).

**Worked example for a bioreactor** (illustrative range 0–100 °C):

| Culture temp | Calculation | Transmitter output |
|---|---|---|
| 0 °C | 4 + 16 × 0/100 | 4.00 mA |
| 36.5 °C | 4 + 16 × 0.365 | **9.84 mA** |
| 37.0 °C | 4 + 16 × 0.370 | 9.92 mA |
| 100 °C | 4 + 16 × 1 | 20.00 mA |

Here each 1 mA equals 6.25 °C, so 0.1 °C is a change of only 0.016 mA (16 microamps). Real bioreactors often use a narrower range to get finer resolution.

#### Step C: the controller reads the number

The 4–20 mA signal runs by cable to an **analog input card** in the controller. The standard arrangement puts a **250 Ω resistor** (a shunt) across the input so the current becomes a voltage by Ohm's law: 4 mA × 250 Ω = 1 V and 20 mA × 250 Ω = 5 V. [4] An **analog-to-digital converter (ADC)** turns that voltage into a number (a count). For 9.84 mA, the voltage is 2.46 V.

The controller program then **scales the count back into engineering units**, using the reverse formula [4]:

**T (°C) = (I − 4) ÷ 16 × (T_high − T_low) + T_low**

For 9.84 mA with a 0–100 °C range: (9.84 − 4) ÷ 16 × 100 = **36.5 °C**.

The program typically also applies a small **filter** (averages out electrical noise), checks for a **broken-wire fault** (below about 3.6 mA, for example), and keeps the value in a memory location called a **tag**, for example `BR01.TIC101.PV` ("Bioreactor 1, Temperature Indicating Controller 101, Process Value") (general knowledge on tag naming).

#### Step D: the number appears on the screen

The HMI screen reads the tag and shows **36.5 °C** next to the setpoint, usually with:
- the **PV** (process value, what is measured) and **SP** (setpoint, what is wanted),
- the **output %** (how hard the controller is working),
- a trend line over time,
- alarm limits (e.g. high alarm 37.5 °C, low alarm 35.5 °C), which turn the number yellow or red and sound a horn (general knowledge).

All values are also written to the **data historian**, which becomes part of the batch record evidence. (See batch records in file 02: the batch record documents each significant step including equipment used and test results. [8])

#### Step E: how the controller decides to change something (PID)

The controller compares the measured temperature to the setpoint. The difference is the **error**.

```
Error = Setpoint − Measured      example: 37.0 − 36.5 = +0.5 °C  (too cold, so heat)
```

A **PID controller** computes its output from three ideas:
- **P (proportional):** respond in proportion to the error right now. Bigger error, bigger action.
- **I (integral):** add up the error over time, so a small error that will not go away eventually triggers more action.
- **D (derivative):** look at how fast the error is changing, to avoid overshooting.

Illustrative arithmetic with only the P part and a gain of 10% per °C: output = 10 × 0.5 = **5% heating**. As the culture warms to 36.9 °C the error shrinks to 0.1 °C and the output falls to 1%, so the temperature settles near 37.0 °C without wild swings. The **I term** removes the small leftover error.

#### Step F: the actuator and the heat path

The controller's output becomes another 4–20 mA signal (or digital command) to the **temperature control system**. A common arrangement is **split-range** control: output 0–50% opens the **cooling** valve (chilled water) and 50–100% opens the **heating** valve (hot water or an electric heater), so one controller handles both directions (general knowledge). Hot or cold water then flows through the **jacket**. [1][2]

The heat then travels:

```
 jacket water  ──heat──►  vessel wall  ──heat──►  culture liquid  ──►  thermowell tip  ──►  Pt100
                          (metal)       (mixed by the impeller)         (reads it)
```

That route takes time, so the PID loop has built-in lag, and the controller must be "tuned" (its P, I and D values chosen) so the loop is responsive without oscillating (general knowledge). Interesting wrinkle: at high cell density, the cells and the agitator themselves generate heat, so late in a run the system is often **cooling** more than heating (general knowledge).

#### Step G: one full loop, summarised

```mermaid
sequenceDiagram
    participant C as Culture 36.5 C
    participant R as Pt100 in thermowell
    participant X as Transmitter
    participant P as Controller PLC
    participant H as HMI screen
    participant V as Heating valve and jacket
    C->>R: heat conducts to sensor, resistance about 114.0 ohm
    R->>X: resistance across 3 wires
    X->>P: 9.84 mA current signal
    P->>P: convert to 36.5 C, compare to setpoint 37.0, PID output 5 percent
    P->>H: show PV 36.5 and SP 37.0
    P->>V: command heating valve open 5 percent
    V->>C: warm water in jacket heats the wall and the culture
    Note over C,V: repeats continuously, many times per second
```

(The resistance at 36.5 °C is about 114.0 Ω by the standard equation.)

#### Step H: keeping the reading honest

- **Calibration.** Instruments and gauges must be calibrated on a written schedule, and any that fail their specifications may not be used. [7] For a temperature probe, calibration means comparing it with a reference thermometer, for example in a stable bath, at one or more points, and recording the difference (general knowledge).
- **Change control.** Changing a setpoint, a range, or an alarm limit is a controlled change (see ICH Q10 change management [11]).
- **Alarms and deviations.** If temperature drifts out of range, the excursion is investigated; US rules require any departure from written production procedures to be "recorded and justified." [5]

### 5.7 The pH loop

**What pH is.** A number describing acidity: below 7 is acidic, above 7 is basic. Cells make acids as waste (lactic acid) and dissolve CO₂ (which forms carbonic acid), so pH tends to fall during a run.

#### The sensor: glass electrode (general knowledge)

```
     Cable / connector
          │
   ┌──────┴───────┐
   │ inner Ag/AgCl wire in buffer    ─┐   measuring half-cell
   │ thin pH-sensitive glass bulb     │   (voltage depends on pH outside)
   │                                 ─┘
   │ reference half-cell (Ag/AgCl + KCl gel) with a porous junction
   └──────────────┘   ← sits in the culture
```

- The tip is a **thin bulb of special glass**. The glass develops a voltage across its thickness that depends on how many hydrogen ions are on the outside compared with the inside.
- A **reference electrode** gives a steady comparison voltage, touching the liquid through a small porous junction.
- The two together make a tiny battery whose voltage changes with pH, following the **Nernst relationship**: about **59 mV per pH unit at 25 °C and about 61.5 mV per pH unit at 37 °C**. At pH 7 the ideal voltage is about 0 mV.
- The voltage source has **very high internal resistance**, so a special high-impedance amplifier must read it. Many modern sensors build this electronics into the sensor head and send a digital signal. (All general knowledge.)
- The probe must survive **steam sterilisation** (it is autoclaved or steamed in place with the vessel), which can shift its reading, so it is typically **calibrated before sterilisation** with buffer solutions (for example pH 7 and pH 4) and then **adjusted after sterilisation** to match an offline measurement of a culture sample (general knowledge).

#### Reading it on the screen
The path is the same as for temperature: sensor → amplifier or transmitter → controller input → scaled to pH units → HMI. Numbers like 7.02 appear with setpoint and alarms.

#### How the change is made

pH goes down in culture, so the typical correction is to **add base**; to push pH down, **add CO₂**.

```mermaid
flowchart TB
    M["Measured pH"] --> C{"Compare with<br/>setpoint and deadband"}
    C -->|"too high"| CO2["Open CO2 mass flow controller<br/>CO2 dissolves, forms carbonic acid, pH falls"]
    C -->|"too low"| BASE["Run base pump<br/>for a short pulse<br/>for example sodium carbonate solution<br/>pH rises"]
    C -->|"within band"| NONE["Do nothing"]
```

A **deadband** is a small window around the setpoint (for example setpoint 7.00, band ±0.10) inside which no correction is made. This prevents the system from constantly adding acid and base back and forth, which wastes chemicals and stresses cells (general knowledge).

### 5.8 The dissolved-oxygen loop

**The challenge.** Oxygen dissolves poorly in water, and thousands of litres of dense cells use it quickly. The reactor has to keep delivering oxygen continuously. The rate at which oxygen transfers from bubbles into the liquid is called **kLa** (an "oxygen transfer coefficient") and depends on stirring speed, bubble size and gas flow (general knowledge).

#### Two sensor types (general knowledge)

**Optical sensor (luminescence quenching).** At the tip is a small spot of material containing a **luminescent dye**. The sensor shines blue-ish light on it, and the dye glows back (red). Oxygen molecules touching the dye "quench" the glow, making it fainter and shorter-lived. The instrument measures the glow's **lifetime** (or phase shift), and converts it to oxygen level. Advantages: no chemicals consumed, no warm-up wait, sensor does not use up oxygen.

**Polarographic (Clark-type) electrode.** A gas-permeable membrane at the tip lets oxygen diffuse in to a metal cathode held at a fixed voltage. There oxygen is **chemically reduced**, which creates a small electric current (nanoamps) proportional to the oxygen pressure outside. It needs polarisation time after power-up, and the electrolyte must be maintained.

DO is usually shown as **% of air saturation**. The sensor is calibrated at the process temperature: first with air-saturated medium (set as 100%), and a zero point from nitrogen-sparged liquid or electronic zero.

#### The control strategy: a cascade

When DO falls below target, the controller does not just do one thing. It steps through options in order, from the least harmful to the most:

```mermaid
flowchart LR
    LOW["DO below setpoint, for example 40 percent"] --> A["1. Raise stirring speed<br/>up to a set maximum"]
    A --> B["2. Raise total gas flow"]
    B --> C["3. Enrich the gas mix with oxygen"]
    C --> OK["DO returns to setpoint"]
```

Stirring and gas flow cost cell health (shear and foam), so oxygen enrichment is often used last. [1] (The exact order is process specific; general knowledge.)

### 5.9 Agitation, pressure and foam: the supporting loops

- **Agitation loop:** the controller sends a speed command to the motor's VFD, and the tachometer reports actual rpm back. The loop holds the speed steady. Speed matters because it sets mixing time, oxygen transfer, and the **shear** (mechanical stress) on cells. In scale-up, engineers compare **power per volume** and **impeller tip speed** (general knowledge).
- **Pressure loop:** a pressure sensor watches the vessel. A clogged exhaust filter (for instance from foam) would cause pressure to rise, so an interlock stops gas input above a limit. [1]
- **Foam loop:** when foam closes the circuit at the foam-probe tip, a short antifoam dose is pumped in. [1][2]

### 5.10 A 14-day run, step by step

```
 Day:      0        3        5        7        9       12      14
           │        │        │        │        │        │       │
 Temp:  37 °C ──────────────►│ shift to ~33 °C ───────────────────►  (illustrative)
 pH:    7.0 ± 0.1 ──────────────────────────────────────────────────►
 DO:    40 % air sat ───────────────────────────────────────────────►
 Feed:     │        ▲        ▲        ▲        ▲        ▲       │
           │      feed      feed     feed     feed     feed       │
 Cells: [lag][──── growth (exponential) ────][ plateau ][ decline ]
 mAb:    ░░░░░░░ ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓ (rises to harvest)
```

An illustrative sketch of cell numbers and antibody concentration over a run (shape is typical; numbers are illustrative):

```
  viable cells                                        antibody concentration (titre)
  (million/mL)                                        (g/L)
   25 |            ****                                  5 |                    ******
   20 |         ***    ***                               4 |                ****
   15 |       **          **                             3 |            ****
   10 |     **               **                          2 |        ***
    5 |   **                    ***                      1 |    ****
    0 |***________________________***____                0 |****
      +--+--+--+--+--+--+--+--+--+--+-- day               +--+--+--+--+--+--+--+--+--+--+-- day
      0  2  4  6  8  10 12 14                            0  2  4  6  8  10 12 14
```

Typical milestones (general knowledge, illustrative):

| Day | What happens |
|---|---|
| **0** | Vessel is sterilised and filled with medium. Probes are checked. The seed culture is transferred in (**inoculation**), usually to start at about 0.3 to 1 million cells/mL. |
| **1 to 5** | Cells multiply exponentially. Oxygen demand rises. Stirring and oxygen enrichment ramp up. |
| **About 3 to 5** | Temperature is often **shifted down** to slow growth and favour antibody production. |
| **Daily** | Samples are drawn through the sampling port. Cell density, viability, glucose, lactate and pH are measured offline, and the offline pH may be used to re-adjust the pH probe. Feeds are added on a schedule. |
| **About 10 to 14** | Cell viability declines. The run ends when antibody level is high enough or viability drops below a limit. |
| **Harvest** | Culture is pumped out to harvest. |

### 5.11 What can go wrong, and what the system does

| Problem | What you would see | Typical response |
|---|---|---|
| **Temperature probe drifts** | Control looks perfect, but the real culture is a bit hot or cold; offline checks reveal it | Calibration checks, redundant second probe, investigation |
| **Broken sensor cable** | Signal drops below about 4 mA | Controller flags a fault (that is the point of the live zero) |
| **DO probe fouls or ages** | Readings lag or drift | Compare with offline measurement, replace, record deviation |
| **Foam overflow** | Exhaust filter blocks, pressure rises | Antifoam dosing, pressure interlock stops gas [1] |
| **Contamination (microbes)** | Rapid pH and cell changes, cloudy culture | Batch may be rejected; investigation required |
| **Power or utility failure** | Loops stop | Backup power, safe-state settings, deviation |

Under US rules, written procedures must prevent microbiological contamination, and for sterile products they must include "validation of all aseptic and sterilization processes." [5] Reprocessing or any rework requires quality unit approval. [5]

---

## 6. Step 4: harvest and clarification

At the end of the run the liquid contains the **antibody** (the wanted product), **cells and cell debris**, and a mixture of unwanted cell proteins, DNA and medium components. First the solids come out.

**Equipment (general knowledge):**
- **Centrifuge** (spins solids out), or
- **Depth filters** (thick layered filters that trap cells and debris), followed by a **0.2 µm filter**.
- **Pumps and tubing**, plus **pressure sensors** across the filters. A rising pressure difference shows the filter is filling up.

```mermaid
flowchart LR
    BR["Bioreactor<br/>cells plus antibody liquid"] --> CF["Centrifuge or depth filter<br/>cells and debris removed"]
    CF --> F2["0.2 micron filter"]
    F2 --> CCF["Clarified harvest<br/>antibody in clear liquid"]
```

The clear liquid is called the **clarified harvest** (or "harvested cell culture fluid"). It is held in a bag or tank at a controlled temperature before purification.

---

## 7. Step 5: purification (downstream)

The goal is to remove everything that is not the antibody: host-cell proteins, DNA, medium components, aggregates (clumped antibody), and any viruses. Each step removes different impurities by a different principle, which together give far more safety than any one alone (a principle regulators call **orthogonal** steps, general knowledge).

### 7.1 Protein A capture chromatography

**The idea.** Fill a column with tiny beads (the **resin**) coated with **Protein A**, a bacterial protein that sticks to the **Fc stem** of antibodies. Pour the clarified harvest through. Antibodies stick to the beads, and nearly everything else flows through.

```
   Load              Wash              Elute (low pH)       Clean / regenerate
   harvest ↓         buffer ↓          acidic buffer ↓      cleaning solution ↓
  ┌───────────┐     ┌───────────┐     ┌───────────┐        ┌───────────┐
  │ ●  ●  ●   │     │ ●  ●  ●   │     │           │        │           │
  │ beads grab│     │ impurities│     │ antibody  │        │ column    │
  │ antibody  │     │ washed out│     │ released  │        │ cleaned   │
  └─────┬─────┘     └─────┬─────┘     └─────┬─────┘        └─────┬─────┘
        ↓ waste            ↓ waste           ↓ product            ↓ waste
```

**Equipment: the chromatography skid and column** (general knowledge):
- **Column:** a tube packed with resin, with a porous plate at each end to hold the beads and spread the flow. Large production columns can be tens of centimetres to over a metre in diameter.
- **Pumps:** move liquids at controlled flow rates.
- **Valves:** a set of automated valves selects which buffer or sample goes in.
- **Sensors on the skid:** **UV detector** (measures how much protein is in the outflow by light absorbance at 280 nm), **conductivity meter** (measures salt level), **pH meter**, **pressure sensors**, **flow meters**, and **air sensors** that stop the run if bubbles would enter the column.
- **Controller and software:** runs the "recipe" (load, wash, elute, clean) and records a **chromatogram** (a graph of UV vs volume).

The antibody is released by lowering the pH (for example to about 3 to 3.5), and the UV peak tells the system when to start and stop collecting the product (general knowledge).

```
  UV signal
     │
     │      flow-through            elution peak
     │    ╭──╮                      ╭──╮
     │   ╱    ╲___wash___________╱    ╲___
     │  ╱                         product collected here
     └──────────────────────────────────── volume or time
```

### 7.2 Low-pH virus inactivation

The eluted product is already acidic. Holding it at a low pH (commonly around pH 3.5 to 3.8) for a set time (often 30 to 60 minutes or more) **inactivates enveloped viruses** that might somehow be present (general knowledge). Then the liquid is neutralised with base.

**Equipment:** a **jacketed tank or single-use bag** with a mixer, **pH probe**, temperature probe, a timer in the control system, and a base pump. The sensors and loops are the same ideas as in Section 5.

### 7.3 Polishing chromatography

One or two more columns with different working principles remove what Protein A missed (general knowledge):
- **Ion exchange** (separates by electrical charge) in **bind-and-elute** or **flow-through** mode.
- **Hydrophobic interaction** or **mixed mode** (separates by water-repelling character).

They remove remaining host-cell proteins, DNA, leaked Protein A, and clumped antibody.

### 7.4 Virus filtration

A **nanofilter** with pores around 20 nm is used. Antibodies are small enough to pass through, but virus particles are physically blocked (general knowledge). The filter system is tested for integrity before and after use, and the pressure is controlled. It is a physical "size" barrier, a different principle than the acid step.

### 7.5 Ultrafiltration and diafiltration (UF/DF)

- **Ultrafiltration (UF):** squeezes water out so the antibody becomes more concentrated.
- **Diafiltration (DF):** fresh formulation buffer is added while old buffer is washed out, switching the antibody into its final buffer.

**Equipment: tangential flow filtration (TFF) skid** (general knowledge):

```
            ┌──────────────────┐
  retentate │   pump           │
   loop ◄───┤  ┌────────────┐  │   Product recirculates along the membrane surface
            │  │ membrane   │──┼──► permeate (water and small molecules) leaves
            │  │ cassette   │  │
            └──┴────────────┴──┘
          pressure sensors in / out, flow meter, tank with level and temperature
```

The liquid flows **parallel to** (tangentially across) the membrane rather than straight into it, which keeps the membrane from clogging. Membranes with a cut-off around **30 kDa** keep the 150 kDa antibody and let smaller molecules pass (general knowledge). Sensors: inlet and outlet **pressures**, **permeate flow**, **conductivity** (shows buffer exchange), and **pH**. The final concentration is often confirmed by UV.

### 7.6 The product at the end of purification

The result is the **bulk drug substance**: a highly purified antibody solution. It is passed through a **0.2 µm filter** into sterile bags or containers and stored cold or frozen until it is formulated and filled (general knowledge).

```mermaid
flowchart LR
    H["Clarified harvest"] --> PA["Protein A<br/>captures antibody"]
    PA --> VI["Low pH hold<br/>kills enveloped viruses"]
    VI --> PL["Polishing columns<br/>remove leftover impurities"]
    PL --> VF["Virus filter<br/>size barrier"]
    VF --> UF["UF/DF<br/>concentrate and swap buffer"]
    UF --> BDS["Bulk drug substance"]
```

---

## 8. Step 6: from bulk drug substance to filled vial

This stage is called **drug product** manufacturing (the bulk is "drug substance"). The product enters its final container.

1. **Formulation.** Final ingredients are added (general knowledge): a buffer to hold pH, a sugar or amino acid to stabilise the protein, a **surfactant** (to stop it sticking to surfaces) and the water. Concentration is adjusted. Equipment: jacketed or single-use mixing vessel with mixer, probes, load cells.
2. **Sterile filtration.** Through a **0.2 µm** sterilising filter, tested for integrity.
3. **Aseptic filling.** The most contamination-sensitive step. A **filling line** inside a controlled space (an **isolator** or a restricted-access barrier system) fills precisely measured doses into sterilised **vials or syringes** using pumps and needles, then **stoppers** are placed and **crimp caps** sealed (general knowledge). The US rules call for HEPA-filtered air under positive pressure in aseptic processing areas [6], and for written, validated aseptic procedures [5].
4. **Optional freeze-drying (lyophilisation).** Some antibodies are dried in a freeze-dryer for better stability (general knowledge).
5. **Inspection, labelling, packaging.** Each container is checked for particles or cracks, labelled, and packed with a leaflet.
6. **Release.** After the batch record review, the quality unit approves or rejects the batch. [8] See file 02 for the department handoffs. Finished product then enters storage and stability testing. [7]

```mermaid
flowchart LR
    BDS["Bulk drug substance"] --> FM["Formulation"]
    FM --> SF["Sterile filter 0.2 micron"]
    SF --> FL["Aseptic filling<br/>in isolator or barrier system"]
    FL --> ST["Stoppering and capping"]
    ST --> IN["Visual inspection"]
    IN --> PK["Label and pack"]
    PK --> QA["Batch record review<br/>and release decision"]
```

---

## 9. Testing along the way

Testing is carried out at every stage. Typical examples (general knowledge, illustrative):

| Stage | Test | What it tells you |
|---|---|---|
| Cell bank | Identity, sterility, viruses | Source is safe and correct |
| Medium | Conductivity, pH, bioburden | Raw material ready |
| Bioreactor | Viable cell density, viability, glucose, lactate, pH | Culture health (offline checks) |
| Bioreactor | Microbial contamination (bioburden) | Contamination detection |
| Harvest | Antibody concentration (titre), by chromatography | Yield |
| Purification | Host-cell protein, DNA, residual Protein A | Purity |
| Purification | Aggregates, charge variants, size | Product quality |
| Bulk | Potency (binding activity), identity | It does what it should |
| Final product | Sterility, endotoxin, particles, pH, protein content, container integrity | Safe to inject |
| Storage | Stability programme | Shelf life and storage conditions [7] |

US rules ask for written in-process controls and tests on samples of each batch [5], batch conformance to final specifications before release (including identity and strength) [7], and a stability programme whose results determine storage conditions and expiry dates [7]. Special requirements apply to sterile products, such as testing for sterility and pyrogens. [7]

**Who does what** (see file 02):

| Activity | Department |
|---|---|
| Running the bioreactor and purification | Production / Operations |
| Cell counts, assays, release tests | Quality Control |
| Reviewing batch records, deviations, release | Quality Assurance |
| Keeping the bioreactor, utilities and instruments working and calibrated | Engineering and Maintenance |
| Process monitoring, validation, scale-up | Validation / MS&T |
| Media and materials handling | Warehouse and Supply Chain |
| Filings and changes to the approved process | Regulatory Affairs |

---

## 10. The rules that sit over each stage

| Topic | Rule or guideline (summary) |
|---|---|
| **Biologics are contamination-sensitive** | FDA notes biologics tend to be heat-sensitive and susceptible to microbial contamination, so aseptic principles must be applied from the very first manufacturing steps. [9] |
| **In-process control** | Written procedures must describe in-process controls and tests on samples from each batch to assure batch uniformity and integrity. In-process specifications must be consistent with final specifications. [5] |
| **Sterile processing** | Written procedures to prevent microbiological contamination, including "validation of all aseptic and sterilization processes." [5] |
| **Facility air** | "An air supply filtered through high-efficiency particulate air filters under positive pressure" for aseptic processing. [6] |
| **Calibration** | Instruments and gauges must be calibrated on a written schedule and may not be used if they fail specifications. [7] |
| **Deviations** | Any deviation from written production procedures must be recorded and justified. [5] |
| **Batch records** | Batch records document each significant step, including dates, equipment used, and who performed and checked each step. The quality unit reviews them before release. [8] |
| **Viral safety** | ICH Q5A covers viral safety evaluation of biotechnology products from cell lines; the current revision is Q5A(R2). [10] |
| **Quality system** | ICH Q10 describes monitoring process performance and product quality, CAPA and change management across the product lifecycle. [11] |

Not all rules that apply to biologics are listed here. For example, US biologics have additional regulations beyond 21 CFR Part 211 (general knowledge), and the details of EU requirements for biological products are not covered in this file.

---

## 11. Glossary

| Term | Plain meaning |
|---|---|
| **Monoclonal antibody (mAb)** | A single type of antibody made in large quantity as a medicine. |
| **CHO cells** | Chinese Hamster Ovary cells, the most common production cells. |
| **Cell bank (MCB/WCB)** | Frozen, tested stock of production cells. |
| **Seed train** | The series of growing steps from a vial to the production tank. |
| **Upstream / downstream** | Making the product in cells / purifying it. |
| **Bioreactor** | Tank that keeps cells alive and productive. |
| **Impeller / baffle / sparger** | Stirrer blades / wall plates that improve mixing / gas bubbler. [1][2] |
| **Jacket** | Hollow wall layer carrying heating or cooling water. [1][2] |
| **Thermowell** | Closed tube in the vessel that holds the temperature sensor. |
| **RTD / Pt100** | Platinum resistance temperature sensor, 100 Ω at 0 °C. [3] |
| **Transmitter** | Converts a sensor signal into a standard 4–20 mA signal. [4] |
| **4–20 mA loop** | Standard analog signal with a live zero at 4 mA. [4] |
| **PLC / DCS** | Industrial computers that run control logic. |
| **HMI / SCADA** | The operator screens and supervisory system. |
| **PV / SP** | Process value (measured) / setpoint (wanted). |
| **PID** | Proportional-integral-derivative control method. |
| **Deadband** | Window around the setpoint where no correction is made. |
| **DO** | Dissolved oxygen. |
| **kLa** | How quickly oxygen transfers from bubbles into liquid. |
| **MFC** | Mass flow controller (gas). [1] |
| **SIP / CIP** | Steam-in-place / clean-in-place. |
| **VCD** | Viable cell density. |
| **Titre** | Concentration of product in the culture. |
| **Protein A** | Capture ligand that binds the Fc part of antibodies. |
| **UF/DF, TFF** | Ultrafiltration/diafiltration; tangential flow filtration. |
| **Bulk drug substance** | Purified product before final formulation and filling. |
| **Drug product** | The final filled medicine. |

---

## 12. Self-check questions

1. Draw the whole mAb process in six boxes, and mark which are upstream and which downstream.
2. Why does a cell culture need a seed train, and why not just inoculate the big tank from the vial?
3. Name the six things a bioreactor controls and one sensor for each.
4. A Pt100 reads 114.4 Ω. Roughly what is the temperature? Why does a 3-wire connection help?
5. A 0–100 °C transmitter outputs 12 mA. What temperature is that? What would 0 mA tell you?
6. Describe what happens, step by step, between a drop in temperature and the heating valve opening.
7. Why do pH control systems use CO₂ in one direction and a base in the other? What is a deadband for?
8. How does an optical oxygen sensor "see" oxygen, and how does it differ from a polarographic one?
9. What is the DO cascade, and why is oxygen enrichment usually the last resort?
10. Why does Protein A capture the antibody and not the impurities? Why is a low-pH step followed by neutralisation?
11. Which departments touch a batch between inoculation and release?
12. Why must instrument calibration be recorded, and what does a bad calibration do to the batch record's trustworthiness?

---

## 13. Where to go deeper next

Each of these could become its own file, using the same layout (what it is, how it works, parts, connections, sensors, rules, resources):

1. `bioreactor-single-use-vs-stainless.md`
2. `instrumentation-and-control-loops.md` (sensors, transmitters, PLC, PID in more depth)
3. `sterilisation-sip-cip-and-clean-utilities.md`
4. `chromatography-skids-and-columns.md`
5. `tff-ultrafiltration-diafiltration.md`
6. `aseptic-filling-isolators-and-rabs.md`
7. `cell-banking-and-seed-train.md`
8. `viral-safety-and-clearance.md`
9. `process-validation-and-scale-up.md`

---

## 14. Resources

All web pages were read on 28–29 Nov 2026.

### Numbered sources

1. **Cytiva, "Parts of a stirred tank bioreactor and their function."** Vessel types, jacket and temperature control options, impellers and baffles, spargers, ports, probes, foam probe, exhaust filter, safety interlock, gassing system. https://www.cytivalifesciences.com/en/us/insights/parts-of-a-stirred-tank-bioreactor-and-their-function
2. **Pall, "Bioreactor parts and their function."** The same content as source 1 for the parts listed. https://www.pall.com/en/biotech/blog/bioreactor-parts-and-their-function.html
3. **TE Connectivity, "Understanding RTDs."** Principle of RTDs, Pt100 resistance table, tolerance classes, self-heating, 2/3/4-wire connections. https://www.te.com/usa-en/products/sensors/temperature-sensors/resources/understanding-rtds.html
4. **control.com, "Temp Sensing with RTDs: Wiring Connection and Transmitter Setup."** 3-wire RTD to transmitter, 4–20 mA scaling, 250 Ω shunt, scaling back to temperature in the PLC. https://control.com/technical-articles/temp-sensing-with-rtds-wiring-connection-and-transmitter-setup/
5. **US eCFR, 21 CFR Part 211 Subpart F, "Production and Process Controls"** (§§ 211.100, 211.110, 211.113, 211.115). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
6. **US eCFR, 21 CFR Part 211 Subpart C, "Buildings and Facilities"** (§ 211.42, HEPA air for aseptic processing). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-C
7. **US eCFR, 21 CFR Part 211 Subpart I, "Laboratory Controls"** (§§ 211.160, 211.165, 211.166, 211.167). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
8. **US eCFR, 21 CFR Part 211 Subpart J, "Records and Reports"** (§§ 211.186, 211.188, 211.192, 211.194). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
9. **US FDA (CBER), "What Are 'Biologics' Questions and Answers."** Definition of biologics and their sensitivity to heat and contamination. https://www.fda.gov/about-fda/center-biologics-evaluation-and-research-cber/what-are-biologics-questions-and-answers
10. **European Medicines Agency, ICH Q5A(R1) and Q5A(R2) pages.** Existence, scope and effective date (14 June 2024) of the viral safety guideline. The guideline text itself was not read. https://www.ema.europa.eu/en/ich-q5a-r1-quality-biotechnological-products-viral-safety-evaluation-biotechnology-products-derived
11. **ICH Q10 "Pharmaceutical Quality System"** (HHS-hosted copy). Process monitoring, CAPA, change management. https://www.hhs.gov/guidance/sites/default/files/hhs-guidance-documents/FDA/Q10-Pharmaceutical-Quality-System.pdf

Internal references: [01-pharma-industry-overview.md](01-pharma-industry-overview.md), [02-manufacturing-organisation-departments.md](02-manufacturing-organisation-departments.md), [medicine-types.md](medicine-types.md).

### Material from general knowledge (no single source consulted)

Several web sources I tried (for example the NCBI/PubMed Central review articles on antibody manufacturing and bioreactor sensors, and the Eppendorf pH-control page) could not be read in this session, so the following were written from general knowledge. They are widely taught, but please verify against a textbook or the product's actual documentation before relying on them formally:

- **The mAb process** (Sections 2, 3, 4, 6, 7, 8): CHO cells, cell-bank structure, the seed-train volumes, medium composition, the process steps and their typical operating values (temperatures, pH values, run length, titre, hold times), Protein A and polishing chromatography details, virus inactivation conditions, virus filter and UF/DF membrane sizes, the equipment lists for chromatography and TFF skids, and the fill-finish equipment.
- **Bioreactor details not covered by sources 1 and 2** (Section 5.4): impeller types and shaft/seal designs, TCU operation, load cells, peristaltic pumps, MFC working principle, condensers, rupture discs, SIP/CIP practice.
- **Sensor and control principles** (Sections 5.5 to 5.9): the platinum resistance equation and the 114.4 Ω value at 37 °C, how transmitters measure resistance and linearise, live-zero fault detection, ADC and tag naming, PID explanation and the example numbers, split-range control, pH glass-electrode and Nernst slope values (about 59 mV/pH at 25 °C and 61.5 mV/pH at 37 °C), calibration practice, optical and polarographic oxygen sensor principles, the DO cascade and kLa.
- **Illustrative figures**: all typical values in tables and graphs (temperature shifts, VCD and titre curves, run timeline, deadband sizes) are teaching illustrations, not data from a real product.
- **Testing and department tables** (Section 9) and the broader "other rules" remark in Section 10.
