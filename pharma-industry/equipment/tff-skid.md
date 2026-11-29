# Tangential Flow Filtration (TFF) Skid: Full Equipment Deep-Dive

*Equipment file · Process: tirzepatide (Mounjaro), Step 4b (concentration and buffer exchange); also used in the antibody process (file 03, UF/DF) · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

Numbers in square brackets point to the Resources at the end. Statements without a number are general knowledge; the Resources section lists which. The patent excerpt mentions crossflow filtration conditions for tirzepatide (10–34 °C, about 2.2 m/s, about 40 mg/mL) [1], but the actual membrane and skid are not public.

---

## 1. Job

After HPLC, the pure peptide is **dilute** and in **HPLC solvent** (water, acetonitrile, TFA). The TFF skid:
- **Concentrates** the peptide (removes liquid, keeps the peptide).
- **Exchanges the liquid** for a new one (diafiltration), for example to remove acetonitrile or to change the salt form (general knowledge).

**In:** pooled HPLC fractions; fresh buffer. **Out:** concentrated peptide solution in the new liquid; permeate (liquid that passed through the membrane) to waste.

## 2. Place in the process

```mermaid
flowchart LR
    HP["Pooled HPLC fractions<br/>dilute"] --> T["TFF SKID<br/>concentrate and<br/>exchange liquid"] --> FD["Freeze dryer<br/>or next step"]
```

## 3. Anatomy and parts

```
                  ┌────────────────────── RECYCLE (FEED) TANK ───────────────────┐
  new buffer ───► │  agitator   level / weight (load cells)   temperature (RTD)  │
  (diafiltration) └──────────────┬───────────────────────────────────▲───────────┘
                                 │ feed line                          │ retentate returns
                          [feed pump]                           [retentate valve]
                                 │                                    ▲
                          PT-F (feed pressure)               PT-R (retentate pressure)
                                 ▼                                    │
                           ┌───────── membrane holder with cassettes ──────────┐
                           │  feed channel ──────────────────────────► retentate │
                           │       ║ permeate passes through the membrane ║     │
                           └───────────────────┬───────────────────────────────┘
                                         PT-P (permeate pressure)
                                               ▼
                                   permeate line ► flow meter ► waste
```
*PT = pressure transmitter.*

### Part by part

| Part | What it is | How it works and connects | How it fails |
|---|---|---|---|
| **Recycle tank** | Jacketed or single-use vessel with mixer | Holds the product; liquid is pumped out to the membrane and returns; buffer is added here during diafiltration [2] | Foaming, poor mixing, level sensor error |
| **Feed pump** | Often a **lobe**, **diaphragm**, or **peristaltic** pump chosen for low shear (general knowledge) | Pushes liquid across the membrane; speed sets the **cross-flow rate**; higher cross-flow increases flux and reduces concentration build-up, but adds pump passes that can degrade product and larger hold-up volume that increases loss [2] | Seal wear, pulsation, shear damage |
| **Membrane module** | **Cassette** (flat plate; stacked layers, sometimes with screens; high packing density; scales linearly), **spiral wound**, or **hollow fibre** (narrow tubes about 0.1–2.0 mm; feed inside the lumen) [2] | The **semi-permeable membrane** lets small molecules and solvent pass (permeate) and holds back the peptide (retentate) [2] | Fouling, tears, integrity loss, wrong cut-off |
| **Membrane holder** | A stainless or plastic housing that compresses cassettes | Seals the channels, feeds, retentate and permeate ports | Leaks from wrong compression |
| **Retentate valve** | A control valve (diaphragm or pinch) | Throttling it raises pressure in the module and so **transmembrane pressure (TMP)** | Stick, drift |
| **Pressure transmitters** | Diaphragm sensors on feed, retentate and permeate lines | Needed for TMP (Section 7.2) | Drift, blockage |
| **Permeate flow meter / scale** | Flow meter or balance on the permeate collection | Measures filtrate flow (flux) | Calibration error |
| **Buffer addition line and pump or valve** | Tank, pump and flow control for diafiltration | Adds buffer at the same rate as filtrate leaves, keeping volume constant [2] | Imbalance causes volume to drift |
| **Conductivity and UV (optional)** | In-line sensors | Show the buffer exchange progress and product concentration | Fouling |
| **Piping and valves** | Sanitary pipe and diaphragm valves, minimal dead legs | Connect everything, can be steam or chemically sanitised | Dead legs, leaks |
| **Skid frame and drip trays** | Stainless frame with controller cabinet | Holds all components; leak detection | – |
| **Controller and screen** | PLC with HMI | Recipe, loops, alarms, data | Software faults |

## 4. Operating principle

**Tangential versus dead-end.** In ordinary (normal-flow) filtration liquid flows straight into the membrane and retained material builds up as a cake. In TFF the feed flows **across** the membrane surface while part of it is pushed through; the sweeping flow carries retained molecules along instead of letting them pile up. [2] That makes TFF suited to fine, size-based separations. [2]

**Choosing the membrane cut-off.** The cut-off (nominal molecular weight limit, NMWL) should be about **one-third to one-fifth of the product's molecular weight**; the product is therefore 3 to 5 times larger than the cut-off. [2] For tirzepatide (about 4.8 kDa [3]) that implies a cut-off of roughly 1–1.6 kDa (calculated; the patent excerpt does not state the membrane). For the antibody in file 03 (about 150 kDa), a 30 kDa cut-off falls inside the one-third to one-fifth range (50 to 30 kDa).

**Transmembrane pressure.** The force that pushes liquid through the membrane: **TMP = (P_feed + P_retentate) ÷ 2 − P_permeate**, and the pressure drop along the feed channel is ΔP = P_feed − P_retentate. [2] Typical TMP values are roughly 5–50 psid. Flux rises with TMP until it levels off; the best operating point is near the "knee" of the flux-versus-TMP curve. [2]

*Worked example (illustrative):* feed 2.0 bar, retentate 1.2 bar, permeate 0.2 bar → TMP = (2.0 + 1.2)/2 − 0.2 = **1.4 bar**; ΔP = 0.8 bar.

**Concentration polarisation.** Retained molecules accumulate in a layer at the membrane surface, so the concentration at the wall exceeds the bulk concentration; this limits flux and can cause solubility problems and fouling. Turbulence-promoting screens and lower flux reduce it. [2]

**Key formulas** [2]:
- Flux: J = permeate flow ÷ membrane area.
- Volume concentration factor: VCF = starting volume ÷ current retentate volume.
- Required area = permeate volume ÷ (flux × process time).
- Diavolumes: N = buffer volume added ÷ retentate volume.
- A fully passing contaminant remaining in the retentate: 100 × e^(−N) %.
- Product loss in constant-volume diafiltration: Loss (%) = 100 × [1 − e^((R−1)(ln VCF + N))], where R is the membrane retention. [2]

*Worked example (illustrative, using the source's formula):* a 20-fold concentration (VCF = 20, ln ≈ 3.0), 7 diavolumes, retention R = 0.99: exponent = (0.99 − 1)(3.0 + 7) = −0.10, loss = 100 × (1 − e^−0.10) ≈ **9.5%** of product. [2] A lower retention would be much worse, so the membrane choice matters.

*Concentration worked example (illustrative):* pooled HPLC volume 500 L at 1 mg/mL (0.5 kg peptide); concentrate to 40 mg/mL (the concentration mentioned in the patent excerpt [1]): VCF = 40 and final volume ≈ 12.5 L (0.5 kg ÷ 40 g/L), ignoring losses.

**Diafiltration.** Fresh buffer is added to the recycle tank at the same rate that permeate leaves, so the retentate volume stays constant. A non-retained contaminant falls as e^(−N): 5 diavolumes leave about 0.7% (100 × e^−5), 7 leave about 0.09%. Practical notes: add about two extra diavolumes as margin, removal of non-retained species is typically limited to about 14 diavolumes, and constant-volume diafiltration is more efficient than batch diafiltration. [2]

## 5. One full run, step by step

| Step | What happens | Pump | Retentate valve | Permeate | Watching |
|---|---|---|---|---|---|
| 1 | **Flush and test** the membrane (water flux, integrity) | ON | Set | Waste | Water permeability, pressure |
| 2 | **Equilibrate** with the process liquid | ON | Set | Waste | Pressures |
| 3 | **Load** the recycle tank with HPLC pool | OFF → ON | – | – | Tank weight |
| 4 | **Concentrate** (UF): recirculate; permeate removed; volume falls | ON at set cross-flow | Throttled to hold TMP | To waste | TMP, flux, VCF, temperature |
| 5 | **Diafilter**: add new buffer at the permeate rate; constant volume | ON | Held | To waste | Conductivity, N counter, level |
| 6 | **Final concentration** to target | ON | Held | To waste | Weight, concentration |
| 7 | **Recover** product; flush the system with a little buffer | ON low | Open | – | Recovery |
| 8 | **Clean** membrane and store | ON | – | Waste | Water flux after cleaning |

```mermaid
flowchart LR
    L["Load tank"] --> C["Concentrate<br/>remove permeate"] --> D["Diafilter<br/>constant volume"] --> F["Final concentrate"] --> R["Recover product"] --> CL["Clean and store membrane"]
```

## 6. Connections

```mermaid
flowchart TB
    FEED["HPLC pool tank"] --> RT(("Recycle tank"))
    BUF["Buffer tank"] --> RT
    RT --> FP["Feed pump"] --> MOD["Membrane module"]
    MOD -->|"retentate"| RV["Retentate valve"] --> RT
    MOD -->|"permeate"| FM["Flow meter or scale"] --> W["Waste"]
    TCU["Temperature control unit"] --> RT
    PWR["Power"] --> FP
    AIR["Compressed air for valves"] --> MOD
    CTRL["Controller and screen"] --> FP
    CTRL --> RV
```

Utilities: electricity, compressed air for valves, jacket fluid, water for rinsing and cleaning, cleaning chemicals, nitrogen if the product is oxygen sensitive.

## 7. Instrumentation

### 7.1 Temperature
Pt100 chain from [file 03, Section 5.6](../03-mab-end-to-end-process-and-bioreactor.md): important because pumping adds heat to a recirculating loop and the patent's range is 10–34 °C. [1] Action: the controller drives the recycle tank jacket to hold temperature.

### 7.2 Pressure and TMP (three diaphragm transmitters, one calculation)
Each transmitter works as in the [HPLC file](preparative-hplc-system.md), Section 7.4: a thin diaphragm flexes, strain gauges or a capacitor convert that into an electrical signal, and a transmitter sends 4–20 mA. [4] The controller reads feed, retentate and permeate pressures, calculates **TMP** and **ΔP** as in Section 4, and shows them on the screen with trends.
**Action:** if TMP is above its limit, the retentate valve opens a little or pump speed drops; if ΔP rises, the module is probably fouling or the cross-flow is too high. A control loop on the retentate valve (PID) holds TMP at its setpoint during concentration.
*Worked example (illustrative):* three transmitters at 0–4 bar = 4–20 mA. Signals 12, 9.6 and 4.8 mA mean 2.0, 1.4 and 0.2 bar; TMP = (2.0 + 1.4)/2 − 0.2 = **1.5 bar**. (Calculated.)

### 7.3 Weight or level
Load cells under the recycle tank (the [peptide reactor file](peptide-synthesis-reactor.md), Section 7.2 explains the chain) give the retentate volume. During diafiltration, the controller adds buffer to match the permeate mass leaving, holding the tank weight constant. Action: a small PID or ratio loop on the buffer pump.

### 7.4 Permeate flow
A flow meter (for example electromagnetic or Coriolis, general knowledge) or a scale on the permeate container measures filtrate flow; flux = flow ÷ area. A falling flux at constant TMP indicates fouling or concentration polarisation. [2]

### 7.5 Conductivity (buffer exchange progress)
**Conductivity** measures how well the liquid carries electricity between two electrodes. It depends on dissolved salts. As the old liquid is replaced by the new one the reading moves toward the new buffer's value, and diafiltration can end when the permeate conductivity matches the buffer. The sensor includes temperature compensation, because conductivity changes with temperature (general knowledge). Chain: electrode pair → excitation (alternating voltage) → transmitter → 4–20 mA or digital → controller → screen.

### 7.6 UV absorbance (optional)
An in-line UV cell uses the Beer–Lambert principle (see the [HPLC file](preparative-hplc-system.md), Section 7.3) to follow product concentration; it is valid only in the linear range, so a short path-length cell is needed for concentrated peptide. [5]

## 8. Control

- **Phases:** flush, equilibrate, load, concentrate, diafilter, final concentrate, recover, clean.
- **Loops:** TMP via the retentate valve; cross-flow via pump speed; temperature via jacket; buffer addition to match permeate; end of phase by VCF or diavolume count.
- **Interlocks:** pump stops on high feed pressure, low tank level, or leak detection; the permeate valve cannot be open with no feed flow.
- **How a change is made:** the TMP setpoint, cross-flow and number of diavolumes are recipe values set during process development and qualification, so changes follow controlled change approved by quality. [6]
- **Records:** flux, TMP, volumes, conductivity trend, and membrane lot and use count are part of the batch record. [7]

## 9. Cleaning, sanitisation and maintenance

- **Membrane cleaning:** flush, then cleaning solution (for example sodium hydroxide, general knowledge), then water, then verify with a **water flux** or **normalised water permeability** test; repeat use only if recovery is satisfactory (general knowledge).
- **Storage:** in a preservative solution.
- **Skid cleaning and sanitisation:** hot water or chemical sanitisation of lines.
- **Membrane area safety margin:** add at least about 20% extra area to cover lot-to-lot variation. [2]
- **Maintenance:** pump seals, valve diaphragms, sensor calibration on schedule. [8]

## 10. Qualification and rules

- Calibration of pressure, flow, weight and conductivity instruments. [8]
- **Membrane use limits** (number of cycles) validated by cleaning and product recovery studies.
- **Integrity testing** of membranes before use (general knowledge).
- Records. [7] IQ/OQ/PQ (general knowledge).

## 11. Failure modes

| Problem | What you see | Response |
|---|---|---|
| **Fouling** | Flux falls at constant TMP; ΔP rises | Reduce flux or clean; investigate |
| **Product loss to permeate** | Permeate shows peptide on UV | Check membrane integrity and cut-off |
| **Membrane leak** | Product in permeate, pressure low | Replace; investigate |
| **Gel layer / polarisation** | Flux limit | Increase cross-flow or dilute feed [2] |
| **Foaming** | Level instability | Reduce return velocity; investigate |
| **Volume drift in diafiltration** | Level moves | Check scale and pump calibration |
| **Over-heating** | Temperature climbs | Increase cooling, reduce pump speed |
| **Sensor drift** | TMP wrong | Compare transmitters; recalibrate |

## 12. Variants and scale

- **Cassette** (flat plate), **spiral wound** (efficient and cheap for very large areas but not linearly scalable), **hollow fibre** (low shear but high pumping capacity). [2]
- **Single-use TFF** systems with pre-sterilised flow paths (general knowledge).
- **Batch versus constant-volume diafiltration**; constant-volume is more efficient. [2]
- **Alternative:** rotary evaporation or nanofiltration for peptide concentration (general knowledge).

## 13. Glossary

| Term | Meaning |
|---|---|
| **TFF** | Tangential flow filtration [2] |
| **Retentate / permeate (filtrate)** | What is held back / what passes through [2] |
| **NMWL** | Nominal molecular weight limit of a membrane [2] |
| **Cross-flow** | Flow along the membrane surface [2] |
| **TMP** | Transmembrane pressure [2] |
| **Flux** | Permeate flow per area [2] |
| **VCF** | Volume concentration factor [2] |
| **Diavolume** | Buffer volume added divided by retentate volume [2] |
| **Concentration polarisation** | Build-up of retained molecules at the wall [2] |
| **Conductivity** | Ability of a liquid to carry current, due to ions |

## 14. Self-check questions

1. Why does tangential flow keep a membrane from clogging as fast as dead-end filtration?
2. For a 4.8 kDa peptide, what range of cut-offs follows the one-third to one-fifth rule?
3. Calculate TMP for feed 2.0 bar, retentate 1.2 bar, permeate 0.2 bar.
4. After 5 diavolumes, how much of a freely passing contaminant remains?
5. How does the controller keep the volume constant during diafiltration?
6. Why add about 20% extra membrane area?
7. What does falling flux at constant TMP tell you?

## 15. Resources

All pages read on 29 Nov 2026.

1. **US Patent 12,304,938 B2** (excerpt): crossflow filtration conditions mentioned (about 10–34 °C, about 2.2 m/s, about 40 mg/mL). https://patents.google.com/patent/US12304938
2. **Millipore, "Tangential Flow Filtration" technical guide** (PDF hosted by the Hebrew University purification site): principle, cut-off selection, modules, TMP, cross-flow, polarisation, formulas, concentration and diafiltration, membrane area margin. https://wolfson.huji.ac.il/purification/PDF/dialysis/MILLIPORE_TFF.pdf
3. **US FDA, Mounjaro prescribing information**: molecular weight 4813.53 Da. https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
4. **Wikipedia, "Pressure sensor"**: diaphragm, piezoresistive and capacitive sensing, differential. https://en.wikipedia.org/wiki/Pressure_sensor
5. **Wikipedia, "Beer–Lambert law"**. https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law
6. **US eCFR, 21 CFR Part 211 Subpart F** (§ 211.100). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-F
7. **US eCFR, 21 CFR Part 211 Subpart J** (§ 211.188). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J
8. **US eCFR, 21 CFR Part 211 Subpart I** (§ 211.160 calibration). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I

### General knowledge (verify before formal use)

- Pump types, conductivity sensor principle, flow meter types, cleaning chemistry and storage, single-use TFF, alternatives to TFF, the controller loops and interlocks, and all worked examples apart from the one taken from the Millipore guide.
- Which membrane and skid Lilly uses is not public.
