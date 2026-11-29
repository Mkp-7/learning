# Supporting Equipment: Dispensing, Side-Chain Synthesis, Solvent Recovery, Autoclave, Cold Storage

*Equipment file · Process: tirzepatide (Mounjaro), whole-site support · Written 29 Nov 2026 · Follows [00-equipment-depth-standard.md](00-equipment-depth-standard.md) · Process context: [04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md](../04-mounjaro-tirzepatide-end-to-end-process-and-equipment.md)*

This file covers the machines that do not sit on the main product path but are still needed. Water, steam, nitrogen, air, temperature loops, vacuum, HVAC and power are in [water-and-utilities.md](water-and-utilities.md). Lilly's actual equipment is not public; everything here is typical practice (general knowledge, see Resources) except where a rule is cited.

---

## 1. Raw-material dispensing (weighing) booth

**Job:** weigh protected amino acids, resin, reagents and excipients accurately without cross-contamination or operator exposure.

```
 [HEPA supply air from above] ─► [weighing zone with balance] ─► [low-level return air grilles at the back]
```
**Parts:** booth with laminar downflow, HEPA filters, differential pressure gauge, floor and bench balances (load cells), barcode scanner, label printer, containment hood.
**Operation:** the operator scans the material barcode (identity and status check), weighs to the batch record target, a second person or the system verifies, and the container gets a label with the material, lot and weight. US rules require that components be handled so as to prevent contamination, with identification of each lot and quality-unit release before use, and that weighing be checked by a second person or a validated system. [1]
**Instrumentation:** load cell chain: strain gauge bridge (mV/V) → amplifier → ADC → indicator → screen shows grams; tare changes the zero offset; alarm if outside tolerance. Differential pressure sensor across the HEPA (strain or capacitance diaphragm) → transmitter → monitoring screen. Air velocity sensor (hot-wire: electric heating cools in proportion to air speed).
**Failure modes:** wrong material (barcode check prevents), balance drift (daily check weight), airflow loss (alarm), cross-contamination (cleaning and verification).

## 2. Side-chain synthesis reactor and crystalliser

**Job:** make the fatty-diacid-linker side chain that is attached to Lys20 of tirzepatide (the structure comes from the label's description of a C20 fatty diacid moiety linked through a linker [2]; the actual route is not public).
**Parts:** jacketed glass-lined or stainless reactor, agitator, condenser, temperature control loop, addition vessels with dosing pumps, filter-dryer or centrifuge for the crystals (see [cleavage-reactor-and-agitated-filter-dryer.md](cleavage-reactor-and-agitated-filter-dryer.md) for the jacket, agitator and filter-dryer details and sensor chains). **Crystalliser** = a reactor where cooling or anti-solvent addition makes dissolved solid form crystals; cooling rate sets crystal size.
**Added instrument:** **focused beam reflectance or in-line particle probes** (a laser spot scanning in a probe window counts chord lengths of particles in the slurry); **pH and temperature probes**.
**Failure modes:** uncontrolled cooling gives fine crystals that clog filters; poor mixing gives local excess of reagent.

## 3. Solvent recovery and waste handling

**Job:** peptide synthesis uses large volumes of DMF, piperidine, TFA, acetonitrile and MTBE. Recovery and safe disposal protect people and the environment.
**Parts:** distillation columns (reboiler, packed column, condenser, reflux drum, receiver tanks), vent scrubbers, solvent tanks with grounding and nitrogen blanketing, waste collection drums, flame arrestors, hazardous-area (explosion-protected) electrics.
**How distillation works:** heat the mixture in the reboiler; the more volatile solvent evaporates more, rises through packing that gives many contact stages between rising vapour and falling liquid, and is condensed at the top and partly returned (reflux) to sharpen the separation.
**Instrumentation:** RTDs at column levels (temperature profile shows composition), pressure transmitters, level radar or differential pressure level sensors, flow meters, oxygen analyser on nitrogen-blanketed tanks, gas detectors for flammable vapour. Chain: sensor → 4–20 mA (intrinsically safe barrier in hazardous area) → controller → screen; **action:** reflux valve and reboiler steam valve adjust temperature and purity; safety interlocks stop heating on high pressure or high temperature through independent safety instrumented systems.
**Rules:** waste is regulated environmentally (general knowledge); good manufacturing rules also require sewage and waste to be disposed of safely and in a sanitary manner. [1]

## 4. Autoclave / steam steriliser

**Job:** sterilise equipment parts, filters assemblies, garments and some materials with saturated steam.
**Parts:** pressure vessel with jacket, door with interlock and seals, steam supply and trap, vacuum pump, drain, chamber and load temperature probes, pressure transducer, controller, printer or electronic record.
**Operation:** air is removed (vacuum pulses) because trapped air stops steam contact; saturated steam at about 121 °C (about 1 bar gauge) held for a validated time kills microbes; the chamber is dried by vacuum (general knowledge).
**Instrumentation:** **RTD probes** (Pt100 chain as in the bioreactor file) in the chamber drain and inside load items; **pressure transmitter**; **F0 value** computed by the controller as the equivalent minutes at 121 °C: F0 = Σ Δt × 10^((T − 121.1)/10); the screen shows the cycle phase, temperature, pressure and F0; the controller opens the steam valve to hold temperature. *Worked example:* 15 minutes at 121.1 °C gives F0 = 15; 10 minutes at 131.1 °C would give 10 × 10 = 100 (general knowledge formula, z = 10 °C).
**Validation:** thermocouple mapping and biological indicators (spore strips) placed in worst-case spots.
**Failure modes:** air pockets, wet loads, door seal leak, steam quality.

## 5. Cold storage, cold-chain and warehouse

**Job:** hold raw materials, in-process bulk and finished product at the right temperature. The label requires the pens and vials to be stored in a refrigerator at 2–8 °C [2], and freezing is to be avoided (stated in the label's storage instructions; read the storage section to check specifics before using this for anything beyond learning [2]).
**Parts:** walk-in cold rooms or refrigerated warehouses, refrigeration compressors, evaporators, defrost control, temperature mapping sensors, alarm panel, backup power, data loggers, validated shipping boxes and refrigerated trucks.
**Instrumentation:** **RTD or thermistor** probes in several mapped locations → data logger → monitoring system (continuous recording with alarm and escalation by text or call) → trend screen; **action:** thermostat controller switches compressor and defrost; alarm on excursion triggers a quality assessment. A **thermistor** has resistance that falls steeply with temperature, so a divider circuit gives large voltage change; calibration against reference thermometers. Shipping uses loggers in each shipment that record time at temperature.
**Failure modes:** door left open, compressor fail, defrost spikes, probe drift, shipping excursions; response: quarantine, stability data review and quality decision.

## 6. Cleanroom garment, gowning and material airlocks

Pass-boxes with interlocked doors and UV or hydrogen peroxide decontamination, gowning rooms, differential pressure monitoring between rooms to keep air flowing from cleaner to less clean areas; pressure difference of 10–15 pascals between adjacent classified rooms is a figure given in FDA aseptic guidance. [3] Sensors: differential pressure transmitters with screens at each door.

## 7. Glossary

| Term | Meaning |
|---|---|
| **Crystalliser** | Vessel where dissolved solid is made to form crystals |
| **Reflux** | Returning part of condensed vapour to a distillation column |
| **F0** | Sterilisation effect expressed as minutes at 121.1 °C |
| **Intrinsically safe** | Electrics limited so they cannot ignite flammable vapour |
| **Excursion** | A reading outside the allowed range |
| **Pass-box** | Interlocked transfer chamber between rooms |

## 8. Self-check questions

1. Why must air be removed before steam sterilisation?
2. Compute F0 for 20 minutes at 121.1 °C.
3. Why does a distillation column need reflux?
4. How does a hot-wire sensor measure air speed?
5. What happens, step by step, after a cold-room alarm?

## 9. Resources

All pages read on 29 Nov 2026 unless noted.

1. **US eCFR, 21 CFR Part 211 Subparts B, C, E, F** (building and facilities § 211.50-211.58 incl. sewage and refuse; components § 211.80-211.94; production § 211.101, 211.103). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211
2. **US FDA, Mounjaro prescribing information**: structure description, storage. https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/215866Orig1s052lbl.pdf
3. **US FDA, "Sterile Drug Products Produced by Aseptic Processing" guidance** (first ~100,000 characters read): pressure differential between rooms. https://www.fda.gov/media/71026/download

### General knowledge (verify before formal use)

- Distillation, autoclave, F0 formula, hot-wire anemometer, thermistor behaviour, crystalliser details, cold storage practice, gowning practice.
- Lilly's actual route and equipment are not public.
