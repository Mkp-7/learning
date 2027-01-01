# Quality Control Equipment: A Visual Guide

*Equipment file · 26 instruments with labelled pictures and narrated videos · Written 30 Dec 2026, videos and full forms added 31 Dec 2026*

Quality control (QC) is the department that tests. Before a batch can be sold, QC must show with data that it is the right medicine, at the right strength, pure, and, for injections, sterile. This guide shows what each instrument in the QC lab looks like, what its parts are called and what it is used for.

**About the pictures.** They are computer-generated 3D models, not photographs. Each one shows a typical instrument rather than one brand, so a real one will differ in shape and colour. Some covers are drawn open or clear so you can see inside. Numbers on the screens are examples.

**About the videos.** Each instrument has a short video with a spoken explanation and captions. It shows one full run, from preparation to result. The voice is computer-made, and the numbers are examples. If GitHub shows no player, press "View raw" or the download button and the video opens on your device.

**Qualification.** How each instrument is proved fit for use (IQ, OQ and PQ, with the test scripts) is in the [master guide for qualification](qc-qualification/00-iq-oq-pq-master-guide.md).

**Short forms.** Every short form is written out under its instrument and in [section 13](#13-full-forms).

![All QC instruments at a glance](images/qc/00-overview.jpg)

---

## 1. Which instrument answers which question?

| Question | Instrument |
|---|---|
| Is this the right material? | FT-IR, LC-MS, HPLC, UV-Vis |
| How much drug is in it? | HPLC, UV-Vis, balance |
| What impurities are there? | HPLC, LC-MS, GC (solvents), ICP-MS (metals) |
| How much water is in it? | Karl Fischer (water only), moisture analyser (everything that evaporates) |
| Will it work in the body? | Dissolution, disintegration |
| Will the tablet survive handling? | Hardness, friability |
| Is the injection comfortable and stable? | pH meter, osmometer, viscometer |
| Is it sterile and safe to inject? | Sterility test, endotoxin reader, liquid particle counter |
| Is the cleanroom clean? | Airborne particle counter, microbial air sampler, incubator, microscope |
| Is the water good enough? | TOC analyser, endotoxin reader, conductivity meter |
| How long does it last? | Stability chamber, then all the tests above again |

### Which product needs which tests?

| Test | Tablet or capsule | Sterile injection |
|---|---|---|
| Identity, assay, impurities (HPLC, LC-MS, FT-IR) | Yes | Yes |
| Residual solvents and metals (GC, ICP-MS) | Yes | Yes |
| Dissolution or disintegration | Yes | No |
| Hardness and friability | Yes, usually in-process | No |
| pH and osmolality | Rarely | Yes |
| Sub-visible particles | No | Yes |
| Sterility and endotoxin | No (a microbial count is used instead) | Yes |

*This table is a general picture. The approved specification of each product decides the real test list.*

## 2. How a sample moves through the QC lab

```mermaid
flowchart LR
    S["Sample arrives<br/>and is logged"] --> W["Weighed<br/>balance"]
    W --> C["Chemistry<br/>HPLC, GC, FT-IR,<br/>ICP-MS, Karl Fischer"]
    W --> P["Tablet tests<br/>dissolution, hardness,<br/>friability"]
    S --> M["Microbiology<br/>sterility, endotoxin,<br/>bioburden"]
    C --> R["Second person<br/>reviews the data"]
    P --> R
    M --> R
    R --> D{"Within<br/>specification?"}
    D -->|Yes| Q["QA decides on release"]
    D -->|No| O["Out-of-specification<br/>investigation"]
```

## 3. Instruments covered

The selection was checked against the equipment list that the World Health Organization gives for a medium-sized medicines testing laboratory [22]. Instruments for sterile products, biologics and cleanroom monitoring were added, because manufacturers need them too.

**Chemistry instruments**

- [HPLC / UPLC system](#41-hplc--uplc-system): purity, strength and impurities
- [LC-MS (mass spectrometer)](#42-lc-ms-mass-spectrometer): molecular mass and identity
- [Headspace gas chromatograph (GC-FID)](#43-headspace-gas-chromatograph-gc-fid): residual solvents
- [UV-Vis spectrophotometer](#44-uv-vis-spectrophotometer): concentration of a solution
- [FT-IR spectrometer with ATR](#45-ft-ir-spectrometer-with-atr): raw material identity
- [ICP-MS](#46-icp-ms): trace metals
- [TOC analyser](#47-toc-analyser): organic matter in water

**Physical and wet chemistry instruments**

- [pH meter](#51-ph-meter): acidity
- [Karl Fischer titrator](#52-karl-fischer-titrator): exact water content
- [Freezing point osmometer](#53-freezing-point-osmometer): osmolality of injections
- [Analytical balance](#54-analytical-balance): accurate weighing
- [Moisture analyser (loss on drying)](#55-moisture-analyser-loss-on-drying): fast drying check
- [Rotational viscometer](#56-rotational-viscometer): thickness of a liquid

**Tablet and capsule testers**

- [Dissolution tester](#61-dissolution-tester): how fast the drug comes out
- [Disintegration tester](#62-disintegration-tester): how fast a tablet falls apart
- [Tablet hardness tester](#63-tablet-hardness-tester): force to break a tablet
- [Friability tester](#64-friability-tester): chipping and dusting

**Microbiology and particle instruments**

- [Liquid particle counter (light obscuration)](#71-liquid-particle-counter-light-obscuration): sub-visible particles
- [Endotoxin reader (LAL test)](#72-endotoxin-reader-lal-test): fever-causing bacterial residue
- [Sterility test pump and canisters](#73-sterility-test-pump-and-canisters): no living microbes
- [Microbial air sampler and plates](#74-microbial-air-sampler-and-plates): microbes in air and on surfaces
- [Airborne particle counter](#75-airborne-particle-counter): dust in cleanroom air
- [Microbiological incubator](#76-microbiological-incubator): growing microbes
- [Biosafety cabinet (Class II)](#77-biosafety-cabinet-class-ii): clean and safe working space
- [Light microscope](#78-light-microscope): looking at microbes and particles

**Shelf life**

- [Stability chamber](#81-stability-chamber): proving shelf life

---

## 4. Chemistry instruments

*What is in it, how pure is it, how much is there?*

### 4.1 HPLC / UPLC system

![Labelled picture of a HPLC / UPLC system](images/qc/01-hplc.jpg)

**Used for**

- **Assay:** how much active drug is in the sample.
- **Related substances:** how much of each impurity is there.
- **Identity:** the drug peak must come out at the same time as the reference standard.
- Reading the samples that come from dissolution and cleaning checks.

**How it works.** The pump pushes solvent through a steel column packed with very fine particles. The autosampler injects a few microlitres of sample into that flow. Each compound sticks to the packing for a different time, so they leave the column one after another. The detector shines UV light through the flow cell and draws a peak for each compound. **Peak position tells you what it is, peak area tells you how much.** UPLC is the same idea with smaller particles and higher pressure, so it is faster. [1]

**Watch one full run, step by step, with sound (1 min 48 s).** Click the picture:

[![Play the video: HPLC / UPLC system](images/qc/video/01-hplc.jpg)](videos/qc/01-hplc-how-it-works.mp4)

**Full forms.** HPLC = High-Performance Liquid Chromatography; UPLC = Ultra-Performance Liquid Chromatography; UV = Ultraviolet.

**What the analyst checks.** System suitability injections before the run, stable pressure, a flat baseline and no peaks in the blank.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#1-hplc--uplc-system) (5 own scripts, plus the shared ones).

### 4.2 LC-MS (mass spectrometer)

![Labelled picture of a LC-MS (mass spectrometer)](images/qc/02-lcms.jpg)

**Used for**

- Confirming identity by **molecular mass**, for example a peptide or an antibody.
- Finding out what an unknown impurity is.
- Measuring traces too small for a UV detector.

**How it works.** An LC separates the sample first. The electrospray source turns the liquid into tiny charged droplets, which dry and leave charged molecules (ions). The quadrupole can select one mass-to-charge ratio (m/z), and the collision cell can break ions into fragments. The pulser then kicks ions up a flight tube: light ones return first and heavy ones last, so flight time gives the mass. This picture shows a Q-TOF. QC labs also use simpler single and triple quadrupole models, which have no tall flight tube. [2]

**Watch one full run, step by step, with sound (1 min 43 s).** Click the picture:

[![Play the video: LC-MS (mass spectrometer)](images/qc/video/02-lcms.jpg)](videos/qc/02-lcms-how-it-works.mp4)

**Full forms.** LC-MS = Liquid Chromatography-Mass Spectrometry; LC = Liquid Chromatography; m/z = Mass-to-Charge Ratio; Q-TOF = Quadrupole Time-Of-Flight; TOF = Time-Of-Flight; QC = Quality Control; UV = Ultraviolet.

**What the analyst checks.** Mass calibration, clean source, good vacuum.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#2-lc-ms-mass-spectrometer) (3 own scripts, plus the shared ones).

### 4.3 Headspace gas chromatograph (GC-FID)

![Labelled picture of a Headspace gas chromatograph (GC-FID)](images/qc/03-gc.jpg)

**Used for**

- **Residual solvents** left from synthesis, purification or coating, such as methanol, acetonitrile or DMF.
- Purity of solvents used as raw materials.

**How it works.** The sample sits in a sealed vial and is warmed, so solvents move into the gas above it (the headspace). Only that gas is injected, which keeps the instrument clean. Carrier gas pushes it through a long coiled capillary column while the oven warms up in steps. Each solvent leaves at its own time and burns in a small hydrogen flame, which makes ions and an electric signal. One published method warms the vials at 80 °C and uses a 30 m column with the oven climbing from 40 °C to 240 °C. [3]

**Watch one full run, step by step, with sound (1 min 38 s).** Click the picture:

[![Play the video: Headspace gas chromatograph (GC-FID)](images/qc/video/03-gc.jpg)](videos/qc/03-gc-how-it-works.mp4)

**Full forms.** GC-FID = Gas Chromatography with a Flame Ionisation Detector; GC = Gas Chromatography; FID = Flame Ionisation Detector; DMF = Dimethylformamide.

**What the analyst checks.** Leak-free septum, flame lit, correct gas flows, clean blank.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#3-headspace-gas-chromatograph-gc-fid) (4 own scripts, plus the shared ones).

### 4.4 UV-Vis spectrophotometer

![Labelled picture of a UV-Vis spectrophotometer](images/qc/04-uvvis.jpg)

**Used for**

- Quick **concentration** checks of a drug or protein solution.
- Reading dissolution samples.
- Identity by the shape of the absorption spectrum.

**How it works.** A lamp gives the light and a grating picks one wavelength. The light passes through a quartz cell with the sample and, in a double-beam model, through a second cell with solvent only. The detector compares the two. **More drug absorbs more light** (Beer-Lambert law: absorbance = ε × concentration × path length).

**Watch one full run, step by step, with sound (1 min 22 s).** Click the picture:

[![Play the video: UV-Vis spectrophotometer](images/qc/video/04-uvvis.jpg)](videos/qc/04-uvvis-how-it-works.mp4)

**Full forms.** UV-Vis = Ultraviolet-Visible; UV = Ultraviolet.

**What the analyst checks.** Clean, scratch-free cuvettes, correct blank, and wavelength and absorbance checks with certified standards.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#4-uv-vis-spectrophotometer) (4 own scripts, plus the shared ones).

### 4.5 FT-IR spectrometer with ATR

![Labelled picture of a FT-IR spectrometer with ATR](images/qc/05-ftir.jpg)

**Used for**

- **Identity of raw materials** when they arrive, before anyone may use them.
- Checking packaging plastics.
- Identifying an unknown particle or stain.

**How it works.** Infrared light makes chemical bonds vibrate, and each bond absorbs its own energies. In the ATR accessory the powder is pressed onto a small diamond crystal. Light reflects inside the crystal and reaches a very thin layer of the sample. The spectrum works like a fingerprint and is compared with a reference spectrum. [4]

**Watch one full run, step by step, with sound (1 min 36 s).** Click the picture:

[![Play the video: FT-IR spectrometer with ATR](images/qc/video/05-ftir.jpg)](videos/qc/05-ftir-how-it-works.mp4)

**Full forms.** FT-IR = Fourier Transform Infrared; ATR = Attenuated Total Reflectance.

**What the analyst checks.** Fresh background scan, clean crystal, firm contact between sample and crystal.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#5-ft-ir-spectrometer-with-atr) (3 own scripts, plus the shared ones).

### 4.6 ICP-MS

![Labelled picture of a ICP-MS](images/qc/06-icpms.jpg)

**Used for**

- **Elemental impurities** such as lead, arsenic, cadmium, mercury and leftover catalyst metals.
- Metals that leach from containers or equipment.

**How it works.** The sample is sprayed as a mist into an argon plasma at roughly 6,000 to 10,000 K. The heat breaks everything down to single atoms and charges them. Two metal cones with tiny holes draw the ions into vacuum. A collision cell removes interfering ions, the quadrupole passes one mass at a time, and the detector counts them. [5]

**Watch one full run, step by step, with sound (1 min 42 s).** Click the picture:

[![Play the video: ICP-MS](images/qc/video/06-icpms.jpg)](videos/qc/06-icpms-how-it-works.mp4)

**Full forms.** ICP-MS = Inductively Coupled Plasma-Mass Spectrometry.

**What the analyst checks.** Clean cones and tubing, tuning solution, internal standard, very clean acids and tubes.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#6-icp-ms) (3 own scripts, plus the shared ones).

### 4.7 TOC analyser

![Labelled picture of a TOC analyser](images/qc/07-toc.jpg)

**Used for**

- Releasing **purified water** and **water for injection**.
- Checking the final rinse after equipment cleaning.

**How it works.** The analyser turns organic carbon in the water into carbon dioxide, here with UV light and an oxidiser. The carbon dioxide crosses a membrane and is measured, here by how well the water conducts electricity. Carbon already present as carbonate is measured separately and subtracted. The USP limit for these waters is **0.50 mg/L (500 ppb)** of carbon. [6]

**Watch one full run, step by step, with sound (1 min 38 s).** Click the picture:

[![Play the video: TOC analyser](images/qc/video/07-toc.jpg)](videos/qc/07-toc-how-it-works.mp4)

**Full forms.** TOC = Total Organic Carbon; UV = Ultraviolet; USP = United States Pharmacopeia; ppb = Parts Per Billion, Parts Per Million.

**What the analyst checks.** System suitability with sucrose (easy to oxidise) and 1,4-benzoquinone (hard to oxidise).

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/01-chemistry-instruments.md#7-toc-analyser) (3 own scripts, plus the shared ones).

---

## 5. Physical and wet chemistry instruments

*Basic properties: weight, water, acidity, thickness*

### 5.1 pH meter

![Labelled picture of a pH meter](images/qc/08-ph.jpg)

**Used for**

- pH of buffers, mobile phases, bulk solution and **finished injections**.
- In-process checks during formulation.

**How it works.** The glass bulb develops a small voltage that depends on hydrogen ions in the liquid. A reference electrode in the same body gives a steady voltage to compare with. The meter turns the difference into pH, about 59 mV per pH unit at 25 °C, and corrects for temperature.

**Watch one full run, step by step, with sound (1 min 22 s).** Click the picture:

[![Play the video: pH meter](images/qc/video/08-ph.jpg)](videos/qc/08-ph-how-it-works.mp4)

**Full forms.** pH = Usually read as Potential of Hydrogen; mV = Millivolt.

**What the analyst checks.** Calibrate with at least two buffers that bracket the sample, rinse between samples, never let the bulb dry out.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#8-ph-meter) (3 own scripts, plus the shared ones).

### 5.2 Karl Fischer titrator

![Labelled picture of a Karl Fischer titrator](images/qc/09-kf.jpg)

**Used for**

- **Water in freeze-dried cakes**, drug powders and solvents.
- Cases where only water must be counted, not other volatiles.

**How it works.** Iodine reacts with water in a fixed ratio. The coulometric type makes iodine at the generator electrode and counts the electric charge used. When all the water is gone, free iodine appears and the double platinum electrode senses it. This type suits small amounts, about 10 µg to 200 mg of water. For wetter samples the **volumetric** type adds iodine reagent from a burette. [7]

**Watch one full run, step by step, with sound (1 min 23 s).** Click the picture:

[![Play the video: Karl Fischer titrator](images/qc/video/09-kf.jpg)](videos/qc/09-kf-how-it-works.mp4)

**Full forms.** KF = Karl Fischer (a person's name, not an acronym).

**What the analyst checks.** Low, steady background drift, fresh drying tube, check with a certified water standard.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#9-karl-fischer-titrator) (3 own scripts, plus the shared ones).

### 5.3 Freezing point osmometer

![Labelled picture of a Freezing point osmometer](images/qc/10-osmometer.jpg)

**Used for**

- Showing that an **injection, infusion or eye drop** is close to blood in strength, so it does not hurt or damage cells.
- Checking buffers and cell culture media.

**How it works.** Dissolved particles lower the freezing point of water by 1.858 °C for each osmole per kilogram. The instrument cools the sample below 0 °C without letting it freeze, then triggers freezing. The temperature jumps up and holds at the freezing point, which a very sensitive thermistor reads. Blood is about 290 mOsm/kg. [8]

**Watch one full run, step by step, with sound (1 min 32 s).** Click the picture:

[![Play the video: Freezing point osmometer](images/qc/video/10-osmometer.jpg)](videos/qc/10-osmometer-how-it-works.mp4)

**Full forms.** mOsm/kg = Milliosmole per Kilogram.

**What the analyst checks.** Calibration standards on both sides of the expected value, no air bubbles in the tube.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#10-freezing-point-osmometer) (2 own scripts, plus the shared ones).

### 5.4 Analytical balance

![Labelled picture of a Analytical balance](images/qc/11-balance.jpg)

**Used for**

- Weighing **reference standards and samples** for almost every other test.
- Average tablet weight and weight variation.

**How it works.** The pan rests on an electromagnetic cell. The balance passes current through a coil until the magnetic force exactly holds up the load. The current needed gives the weight. The glass draft shield keeps moving air off the pan.

**Watch one full run, step by step, with sound (1 min 11 s).** Click the picture:

[![Play the video: Analytical balance](images/qc/video/11-balance.jpg)](videos/qc/11-balance-how-it-works.mp4)

**What the analyst checks.** Level bubble centred, daily check with certified weights, doors shut, sample at room temperature.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#11-analytical-balance) (2 own scripts, plus the shared ones).

### 5.5 Moisture analyser (loss on drying)

![Labelled picture of a Moisture analyser (loss on drying)](images/qc/12-moisture.jpg)

**Used for**

- Checking **granules after drying**, before they are pressed into tablets.
- Fast moisture checks on powders and excipients.

**How it works.** A built-in balance weighs the sample while a halogen lamp heats it. The instrument follows the weight until it stops falling and reports the loss as a percentage. It counts **everything** that evaporates, including solvents, so it is not the same as Karl Fischer.

**Watch one full run, step by step, with sound (1 min 13 s).** Click the picture:

[![Play the video: Moisture analyser (loss on drying)](images/qc/video/12-moisture.jpg)](videos/qc/12-moisture-how-it-works.mp4)

**Full forms.** LOD = Loss on Drying.

**What the analyst checks.** Thin even layer, a temperature that does not burn the sample, balance and temperature calibration.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#12-moisture-analyser-loss-on-drying) (2 own scripts, plus the shared ones).

### 5.6 Rotational viscometer

![Labelled picture of a Rotational viscometer](images/qc/13-viscometer.jpg)

**Used for**

- Syrups, suspensions, gels and creams.
- Concentrated antibody solutions, which must still flow through a needle.

**How it works.** A motor turns a spindle in the liquid through a calibrated spring. Thicker liquid drags more on the spindle and twists the spring further. That twist is converted into viscosity in centipoise (1 cP = 1 mPa·s). [9]

**Watch one full run, step by step, with sound (1 min 22 s).** Click the picture:

[![Play the video: Rotational viscometer](images/qc/video/13-viscometer.jpg)](videos/qc/13-viscometer-how-it-works.mp4)

**Full forms.** cP = Centipoise, a unit of viscosity (1 cP = 1 mPa·s); mPa·s = Millipascal-second.

**What the analyst checks.** Right spindle and speed so the torque reading is between 10 and 100 %, steady temperature, no bubbles.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/02-physical-instruments.md#13-rotational-viscometer) (3 own scripts, plus the shared ones).

---

## 6. Tablet and capsule testers

*Is the solid dose strong enough, and does it release the drug?*

### 6.1 Dissolution tester

![Labelled picture of a Dissolution tester](images/qc/14-dissolution.jpg)

**Used for**

- Release test for **tablets and capsules**.
- Proving that extended-release products release slowly and that a generic behaves like the brand.

**How it works.** Six 1 litre round-bottom vessels sit at **37.0 ± 0.5 °C**, body temperature. One tablet goes in each. A paddle (Apparatus 2) or a mesh basket (Apparatus 1) turns at a fixed speed, 25 mm above the vessel bottom. Liquid is drawn out at set times and measured by UV or HPLC to see what percentage has dissolved. The picture shows both types side by side; a real test uses one. [10]

**Watch one full run, step by step, with sound (1 min 41 s).** Click the picture:

[![Play the video: Dissolution tester](images/qc/video/14-dissolution.jpg)](videos/qc/14-dissolution-how-it-works.mp4)

**Full forms.** UV = Ultraviolet; HPLC = High-Performance Liquid Chromatography.

**What the analyst checks.** Speed within ±4 %, straight centred shafts, degassed medium, and exact sampling times.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/03-tablet-testers.md#14-dissolution-tester) (3 own scripts, plus the shared ones).

### 6.2 Disintegration tester

![Labelled picture of a Disintegration tester](images/qc/15-disintegration.jpg)

**Used for**

- Checking that **tablets and capsules break up** in time.
- Quick in-process check during compression and coating.

**How it works.** Six tubes with a wire mesh floor hold one tablet each. The rack moves up and down **29 to 32 times a minute** through 53 to 57 mm in liquid at 37 ± 2 °C. The test passes when every tablet has broken up and gone through the mesh in the time allowed. If one or two fail, 12 more are tested and at least 16 of the 18 must pass. It shows break-up only, not whether the drug has dissolved. [11]

**Watch one full run, step by step, with sound (1 min 18 s).** Click the picture:

[![Play the video: Disintegration tester](images/qc/video/15-disintegration.jpg)](videos/qc/15-disintegration-how-it-works.mp4)

**What the analyst checks.** Stroke rate, temperature, and no damaged mesh.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/03-tablet-testers.md#15-disintegration-tester) (2 own scripts, plus the shared ones).

### 6.3 Tablet hardness tester

![Labelled picture of a Tablet hardness tester](images/qc/16-hardness.jpg)

**Used for**

- In-process check at the **tablet press**, so tablets survive coating and packing but still dissolve.

**How it works.** A motor pushes a moving jaw towards a fixed one with the tablet between them. A load cell records the force at the moment the tablet breaks. The European method tests 10 tablets and reports mean, lowest and highest force in newtons. [12]

**Watch one full run, step by step, with sound (1 min 09 s).** Click the picture:

[![Play the video: Tablet hardness tester](images/qc/video/16-hardness.jpg)](videos/qc/16-hardness-how-it-works.mp4)

**What the analyst checks.** Remove fragments before each tablet, place each tablet the same way round, force calibration.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/03-tablet-testers.md#16-tablet-hardness-tester) (3 own scripts, plus the shared ones).

### 6.4 Friability tester

![Labelled picture of a Friability tester](images/qc/17-friability.jpg)

**Used for**

- Showing that **uncoated tablets** survive handling, packing and transport.

**How it works.** Tablets are dusted, weighed and placed in a clear drum about 287 mm across. A curved arm lifts and drops them on every turn, at about **25 rpm for 100 turns**. They are dusted and weighed again. For most products a loss of up to **1.0 %** is acceptable, and any cracked or broken tablet fails. [13]

**Watch one full run, step by step, with sound (1 min 15 s).** Click the picture:

[![Play the video: Friability tester](images/qc/video/17-friability.jpg)](videos/qc/17-friability-how-it-works.mp4)

**Full forms.** rpm = Revolutions Per Minute.

**What the analyst checks.** Drum speed, turn counter, and careful dedusting before both weighings.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/03-tablet-testers.md#17-friability-tester) (2 own scripts, plus the shared ones).

---

## 7. Microbiology and particle instruments

*Is it sterile, free of endotoxin and clean?*

### 7.1 Liquid particle counter (light obscuration)

![Labelled picture of a Liquid particle counter (light obscuration)](images/qc/18-particles.jpg)

**Used for**

- **Particle limits for injections.** For containers under 100 mL: not more than 6,000 particles of 10 µm or larger, and 600 of 25 µm or larger, per container.
- For containers over 100 mL: not more than 25 and 3 per mL.

**How it works.** A syringe draws the liquid through a thin channel crossed by a laser. Each particle casts a small shadow on the detector. The depth of the shadow gives the size, and the number of shadows gives the count. Four portions of about 5 mL are measured and the first is thrown away. [14]

**Watch one full run, step by step, with sound (1 min 32 s).** Click the picture:

[![Play the video: Liquid particle counter (light obscuration)](images/qc/video/18-particles.jpg)](videos/qc/18-particles-how-it-works.mp4)

**Full forms.** µm = Micrometre (a thousandth of a millimetre).

**What the analyst checks.** Particle-free water blank, clean glassware, no air bubbles, because bubbles are counted as particles.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#18-liquid-particle-counter-light-obscuration) (3 own scripts, plus the shared ones).

### 7.2 Endotoxin reader (LAL test)

![Labelled picture of a Endotoxin reader (LAL test)](images/qc/19-reader.jpg)

**Used for**

- Every batch of **injections**, and water for injection.
- Medical devices and rinsed containers.

**How it works.** Endotoxin comes from the outer wall of Gram-negative bacteria and can cause fever even when the bacteria are dead. A reagent made from horseshoe crab blood reacts with it. In the kinetic colour method, the plate is kept at 37 ± 1 °C and the reader times how quickly each well turns yellow. **Faster colour means more endotoxin.** Other versions look for cloudiness or a solid gel. [15]

**Watch one full run, step by step, with sound (1 min 35 s).** Click the picture:

[![Play the video: Endotoxin reader (LAL test)](images/qc/video/19-reader.jpg)](videos/qc/19-reader-how-it-works.mp4)

**Full forms.** LAL = Limulus Amebocyte Lysate; CSE = Control Standard Endotoxin; LRW = LAL Reagent Water (endotoxin-free water).

**What the analyst checks.** Standard curve, spiked samples to prove the product does not block the reaction, endotoxin-free tips and tubes.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#19-endotoxin-reader-lal-test) (3 own scripts, plus the shared ones).

### 7.3 Sterility test pump and canisters

![Labelled picture of a Sterility test pump and canisters](images/qc/20-sterility.jpg)

**Used for**

- Batch release of every **sterile product**, such as vials, syringes and eye drops.

**How it works.** The pump sends equal amounts of product into two closed canisters. A 0.45 µm membrane in each one traps any microbes. After rinsing, one canister is filled with FTM medium (30 to 35 °C) and the other with SCDM medium (20 to 25 °C). Both are incubated for **14 days**. Clear liquid passes, and cloudy liquid means growth that must be investigated. The pump is used inside an isolator or clean air cabinet, so the analyst does not add microbes. [16]

**Watch one full run, step by step, with sound (1 min 51 s).** Click the picture:

[![Play the video: Sterility test pump and canisters](images/qc/video/20-sterility.jpg)](videos/qc/20-sterility-how-it-works.mp4)

**Full forms.** FTM = Fluid Thioglycollate Medium; SCDM = Soybean Casein Digest Medium; µm = Micrometre (a thousandth of a millimetre).

**What the analyst checks.** Negative controls, proof that the media support growth, and proof that rinsing removes any antibiotic effect.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#20-sterility-test-pump-and-canisters) (3 own scripts, plus the shared ones).

### 7.4 Microbial air sampler and plates

![Labelled picture of a Microbial air sampler and plates](images/qc/21-airsampler.jpg)

**Used for**

- **Environmental monitoring** of cleanrooms during filling.
- Surfaces with contact plates and swabs, and operators' gloves with finger plates.

**How it works.** A fan pulls a measured volume of air, usually 1,000 litres, through a lid with many small holes. Microbes in the air hit the agar plate below and stick. After incubation each one grows into a visible colony, and the result is colony forming units per cubic metre (CFU/m³). A settle plate has no pump: it is simply left open. [17]

**Watch one full run, step by step, with sound (1 min 25 s).** Click the picture:

[![Play the video: Microbial air sampler and plates](images/qc/video/21-airsampler.jpg)](videos/qc/21-airsampler-how-it-works.mp4)

**Full forms.** CFU = Colony Forming Unit.

**What the analyst checks.** Airflow calibration, lid sterilised between uses, plates checked for growth before use.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#21-microbial-air-sampler-and-plates) (2 own scripts, plus the shared ones).

### 7.5 Airborne particle counter

![Labelled picture of a Airborne particle counter](images/qc/22-airparticle.jpg)

**Used for**

- Confirming the **cleanroom grade** and watching the air during filling. EU Grade A allows at most 3,520 particles of 0.5 µm or larger per m³.

**How it works.** A pump draws air through a laser beam. Each particle scatters a flash of light, and a brighter flash means a bigger particle. The result comes in seconds, but it cannot tell dust from living microbes. That is why it is used together with the air sampler above. [18]

**Watch one full run, step by step, with sound (1 min 26 s).** Click the picture:

[![Play the video: Airborne particle counter](images/qc/video/22-airparticle.jpg)](videos/qc/22-airparticle-how-it-works.mp4)

**Full forms.** EU = European Union; µm = Micrometre (a thousandth of a millimetre).

**What the analyst checks.** Zero-count check with a filter, flow calibration, short tubing, probe facing the airflow.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#22-airborne-particle-counter) (3 own scripts, plus the shared ones).

### 7.6 Microbiological incubator

![Labelled picture of a Microbiological incubator](images/qc/23-incubator.jpg)

**Used for**

- Growing **sterility test canisters, monitoring plates and water samples**.

**How it works.** A heater, a cooler and a fan keep the whole cabinet at one temperature for days. Labs keep several, because bacteria and moulds prefer different temperatures. The two sterility test ranges are 30 to 35 °C and 20 to 25 °C. [16]

**Watch one full run, step by step, with sound (1 min 21 s).** Click the picture:

[![Play the video: Microbiological incubator](images/qc/video/23-incubator.jpg)](videos/qc/23-incubator-how-it-works.mp4)

**What the analyst checks.** Temperature mapping of all shelves, an independent alarm, and not overfilling the shelves.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#23-microbiological-incubator) (4 own scripts, plus the shared ones).

### 7.7 Biosafety cabinet (Class II)

![Labelled picture of a Biosafety cabinet (Class II)](images/qc/24-bsc.jpg)

**Used for**

- Handling **live microbes**, preparing plates and opening samples without contaminating them.

**How it works.** Room air is pulled into the front grille, which protects the analyst. HEPA-filtered air flows down over the work, which protects the sample. Air leaving the cabinet also passes through a HEPA filter, which protects the room. Fast arm movements break this air curtain. [19]

**Watch one full run, step by step, with sound (1 min 25 s).** Click the picture:

[![Play the video: Biosafety cabinet (Class II)](images/qc/video/24-bsc.jpg)](videos/qc/24-bsc-how-it-works.mp4)

**Full forms.** BSC = Biosafety Cabinet; HEPA = High Efficiency Particulate Air (filter).

**What the analyst checks.** Airflow alarm, yearly certification, clear grilles, and wiping down before and after use.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#24-biosafety-cabinet-class-ii) (3 own scripts, plus the shared ones).

### 7.8 Light microscope

![Labelled picture of a Light microscope](images/qc/25-microscope.jpg)

**Used for**

- **Gram stain** and shape of microbes found in monitoring.
- Looking at crystals, powder shape and foreign particles.

**How it works.** Light from below passes through the stained slide. The objective lens enlarges the image and the eyepiece enlarges it again, so 100x and 10x give 1000x. Gram-positive bacteria stain purple and Gram-negative ones stain pink.

**Watch one full run, step by step, with sound (1 min 23 s).** Click the picture:

[![Play the video: Light microscope](images/qc/video/25-microscope.jpg)](videos/qc/25-microscope-how-it-works.mp4)

**What the analyst checks.** Clean lenses, immersion oil only on the 100x lens, a scale calibrated with a stage micrometer.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/04-microbiology-and-particle-instruments.md#25-light-microscope) (2 own scripts, plus the shared ones).

---

## 8. Shelf life

*Does it stay good until the expiry date?*

### 8.1 Stability chamber

![Labelled picture of a Stability chamber](images/qc/26-stability.jpg)

**Used for**

- Storing product for months or years to set the **expiry date** and storage conditions.

**How it works.** The chamber holds temperature and humidity steady while packs wait on the shelves. Samples are pulled at set months and sent through the tests above. ICH conditions for ordinary products are 25 °C and 60 % RH (long term) and 40 °C and 75 % RH (accelerated, 6 months). Refrigerated products such as many injections are stored at 5 ± 3 °C. [20]

**Watch one full run, step by step, with sound (1 min 28 s).** Click the picture:

[![Play the video: Stability chamber](images/qc/video/26-stability.jpg)](videos/qc/26-stability-how-it-works.mp4)

**Full forms.** ICH = International Council for Harmonisation of Technical Requirements for Pharmaceuticals for Human Use; RH = Relative Humidity.

**What the analyst checks.** Mapping of all shelves, continuous recording, alarms, and backup power.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qc-qualification/05-stability-chamber.md#26-stability-chamber) (4 own scripts, plus the shared ones).

---

## 9. Easy to mix up

| Pair | Difference |
|---|---|
| **HPLC and GC** | HPLC pushes *liquid* through the column. GC pushes *gas*, so it only works for things that evaporate. |
| **LC-MS and ICP-MS** | LC-MS weighs whole molecules. ICP-MS destroys the molecule and counts metal atoms. |
| **Karl Fischer and loss on drying** | Karl Fischer counts only water. Loss on drying counts everything that evaporates. |
| **Disintegration and dissolution** | Disintegration means the tablet fell apart. Dissolution means the drug went into solution. |
| **Hardness and friability** | Hardness is the force to snap one tablet. Friability is the wear when many tumble together. |
| **Sterility and endotoxin** | Sterility looks for *living* microbes. Endotoxin is a residue that stays harmful after they die. |
| **Air particle counter and air sampler** | The counter counts all dust at once. The sampler finds only living microbes, after days of incubation. |
| **Liquid and airborne particle counters** | One tests the product. The other tests the room. |

## 10. Other QC equipment you may hear about

These have no picture here because they are less common or simpler.

| Equipment | What it is used for |
|---|---|
| Conductivity meter | Ion content of water, next to TOC |
| Automatic titrator | Strength of acids, bases and some raw materials |
| Polarimeter | Whether the molecule is the correct mirror-image form |
| Refractometer | Quick identity or concentration of liquids |
| Melting point apparatus | Identity and purity of a solid |
| Capillary electrophoresis | Charge and size variants of antibodies |
| ELISA plate washer and reader | Potency and leftover host cell protein in biologics |
| Real-time PCR machine | Leftover host cell DNA, mycoplasma and virus tests |
| Laser diffraction analyser and sieve shaker | Particle size of powders |
| X-ray powder diffractometer | Crystal form of a drug |
| Container closure integrity tester | Whether a vial or syringe leaks |
| Microbial identification system | Names the species of a microbe that was found |
| Autoclave | Sterilises media and tools |
| Fume hood | Protects the analyst from solvent vapour |
| Tapped density tester | How a powder settles, which shows how well it will flow |
| Thin-layer chromatography plates and UV viewing cabinet | Simple identity and impurity checks |
| Atomic absorption spectrophotometer | Single metals, an older alternative to ICP-MS |
| Ovens, vacuum oven and muffle furnace | Drying samples, and burning them to weigh the ash |
| Colony counter | Counts colonies on agar plates |
| Leak and burst strength testers | Blister packs, bottles and cartons |
| Black and white inspection booth | Looks for visible particles in injections |
| Centrifuge, sonicator, vortex mixer, hot plate | Preparing samples |

## 11. Rules that apply to every instrument

- **Calibrate** on a written schedule. An instrument that fails calibration must not be used. [21]
- **Qualify** before first use: Installation Qualification (IQ), Operational Qualification (OQ), Performance Qualification (PQ). See the [master guide with the test scripts](qc-qualification/00-iq-oq-pq-master-guide.md).
- **Check before use:** weights for the balance, buffers for the pH meter, system suitability for HPLC.
- **Keep all the data,** including failed runs. A failing result starts an investigation. It is not simply tested again until it passes. [21]

## 12. Self-check questions

1. A freeze-dried cake must contain less than 1 % water. Which instrument do you choose, and why not the other moisture method?
2. A tablet disintegrates in 5 minutes but fails dissolution. How is that possible?
3. A vial passes the sterility test but fails endotoxin. What could have happened?
4. Which three instruments would you use to prove that a drum of white powder is the right material and is clean?
5. Why does the airborne particle counter give a result in seconds, while the microbial air sampler needs days?
6. On the HPLC picture, trace the path of the solvent from bottle to detector.

## 13. Full forms

| Short | Full form |
|---|---|
| ATR | Attenuated Total Reflectance |
| BMBL | Biosafety in Microbiological and Biomedical Laboratories (a handbook) |
| BSC | Biosafety Cabinet |
| CDC | Centers for Disease Control and Prevention (United States) |
| CFR | Code of Federal Regulations (United States) |
| CFU | Colony Forming Unit |
| cP | Centipoise, a unit of viscosity (1 cP = 1 mPa·s) |
| CSE | Control Standard Endotoxin |
| DMF | Dimethylformamide |
| DNA | Deoxyribonucleic Acid |
| ELISA | Enzyme-Linked Immunosorbent Assay |
| EMA | European Medicines Agency |
| EU | European Union. In an endotoxin result, EU means Endotoxin Unit |
| FID | Flame Ionisation Detector |
| FTIR, FT-IR | Fourier Transform Infrared |
| FTM | Fluid Thioglycollate Medium |
| GC | Gas Chromatography |
| GC-FID | Gas Chromatography with a Flame Ionisation Detector |
| HEPA | High Efficiency Particulate Air (filter) |
| HPLC | High-Performance Liquid Chromatography |
| ICH | International Council for Harmonisation of Technical Requirements for Pharmaceuticals for Human Use |
| ICP-MS | Inductively Coupled Plasma-Mass Spectrometry |
| IQ | Installation Qualification |
| KF | Karl Fischer (a person's name, not an acronym) |
| LAL | Limulus Amebocyte Lysate |
| LC | Liquid Chromatography |
| LC-MS | Liquid Chromatography-Mass Spectrometry |
| LOD | Loss on Drying. In method validation, LOD means Limit of Detection |
| LRW | LAL Reagent Water (endotoxin-free water) |
| MIT | Massachusetts Institute of Technology |
| mOsm/kg | Milliosmole per Kilogram |
| m/z | Mass-to-Charge Ratio |
| NIH | National Institutes of Health (United States) |
| OQ | Operational Qualification |
| PCR | Polymerase Chain Reaction |
| pH | Usually read as Potential of Hydrogen |
| PMDA | Pharmaceuticals and Medical Devices Agency (Japan) |
| ppb, ppm | Parts Per Billion, Parts Per Million |
| PQ | Performance Qualification |
| QA | Quality Assurance |
| QC | Quality Control |
| Q-TOF | Quadrupole Time-Of-Flight |
| RH | Relative Humidity |
| rpm | Revolutions Per Minute |
| SCDM | Soybean Casein Digest Medium |
| TOC | Total Organic Carbon |
| TOF | Time-Of-Flight |
| UPLC | Ultra-Performance Liquid Chromatography |
| USP | United States Pharmacopeia |
| UV | Ultraviolet |
| UV-Vis | Ultraviolet-Visible |
| WHO | World Health Organization |

## 14. Resources

Read on 30 Dec 2026.

1. **Agilent, 1260 Infinity II LC system manual** (modules and stack). https://www.agilent.com/cs/library/usermanuals/public/G7111ASystem.pdf
2. **Agilent, TOF and Q-TOF LC/MS concepts guide** (ion path, pulser, flight tube, ion mirror). https://www.ucl.ac.uk/chemistry/sites/chemistry/files/g3335-90231_tof_q-tof_concepts_0.pdf
3. **Residual solvents by static headspace GC-FID,** journal article (temperatures and column). https://pmc.ncbi.nlm.nih.gov/articles/PMC2902303
4. **MIT Breakerspace, FTIR spectrometer** (ATR principle and use). https://breakerspace.mit.edu/instruments/ftir.html
5. **University of Texas, ICP-MS** (components and plasma temperature). https://www.jsg.utexas.edu/icp-ms/icp-ms/
6. **Lab Manager, USP <643> and pharmaceutical water** (limit and suitability solutions). It does not explain oxidation and detection, so that part is general knowledge. https://www.labmanager.com/usp-643-and-pharmaceutical-water-using-toc-for-purified-water-and-wfi-36132
7. **Metrohm, 852 Titrando** (coulometric and volumetric Karl Fischer, water range). https://www.metrohm.com/en/product/28520050.html
8. **News-Medical, theory of osmolality and freezing point measurement.** https://www.news-medical.net/whitepaper/20171026/The-Theory-of-Osmolality-and-Freezing-Point-Measurement.aspx
9. **Brookfield, More Solutions to Sticky Problems** (spindle, spring, guard leg, 10 to 100 rule). https://gcp-web.sjsu.edu/people/burford.furman/docs/me120/MoreSolutionsToStickyProblems.pdf
10. **Harmonised pharmacopoeia text, Dissolution** (PMDA copy). https://www.pmda.go.jp/files/000249044.pdf
11. **Harmonised pharmacopoeia text, Disintegration** (PMDA copy). https://www.pmda.go.jp/files/000276109.pdf
12. **European Pharmacopoeia 2.9.8, Resistance to crushing of tablets** (teaching copy). https://dl1.cuni.cz/pluginfile.php/1089715/mod_resource/content/4/hardness.pdf
13. **Harmonised pharmacopoeia text, Tablet friability** (PMDA copy). https://www.pmda.go.jp/files/000237659.pdf
14. **Harmonised pharmacopoeia text, Sub-visible particles** (PMDA copy). https://www.pmda.go.jp/files/000283856.pdf
15. **Harmonised pharmacopoeia text, Bacterial endotoxins** (PMDA copy). https://www.pmda.go.jp/files/000280573.pdf
16. **Merck, Sterility testing** (membrane filtration, media, 14 days). https://www.sigmaaldrich.com/ID/en/applications/microbiological-testing/sterility-testing
17. **RSSL, Selecting active air samplers.** https://rssl.com/insights/life-science-pharmaceuticals/environmental-monitoring-selecting-active-air-samplers
18. **News-Medical, Cleanroom classification** (Grade A limit at 0.5 µm). https://www.news-medical.net/whitepaper/20260501/Cleanroom-classification-for-pharmaceutical-applications-and-contamination-control.aspx
19. **CDC/NIH BMBL, 6th edition, Appendix A** (Class II cabinets). https://www.ehs.ucsb.edu/sites/default/files/docs/bs/BMBL_6_Appendix_A.pdf
20. **EMA, ICH Q1A(R2) Stability testing.** https://www.ema.europa.eu/system/files/documents/scientific-guideline/wc500002651_en.pdf
21. **US eCFR, 21 CFR Part 211 Subpart I, Laboratory controls** (§§ 211.160, 211.165, 211.167). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
22. **WHO Technical Report Series 957, Annex 1, Good practices for pharmaceutical quality control laboratories** (equipment list in the appendix). https://gmp-compliance.org/files/guidemgr/WHO_TRS_957_Annex1.pdf

### General knowledge (verify before formal use)

- UV-Vis, pH meter, analytical balance, moisture analyser and microscope sections.
- All "What the analyst checks" lines, unless the number is in the source for that section.
- How the airborne counter detects particles, the 4-hour settle plate limit shown on the picture, and the blood osmolality figure.
- The product test table, sections 9 and 10, and the IQ, OQ and PQ line.
- The videos. They follow the same sources as the text, with general knowledge for routine steps and example numbers.
- The shape and layout of the drawn instruments. They were modelled from these sources and general knowledge of typical instruments, not copied from any one maker.
