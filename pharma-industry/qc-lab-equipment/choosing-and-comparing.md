# Which Test, Which Instrument

[All QC instruments](README.md)

## Which instrument answers which question?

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

## Easy to mix up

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

## Other QC equipment you may hear about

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

## Rules that apply to every instrument

- **Calibrate** on a written schedule. An instrument that fails calibration must not be used. [1]
- **Qualify** before first use: Installation Qualification (IQ), Operational Qualification (OQ), Performance Qualification (PQ). See the [master guide with the test scripts](qualification-master-guide.md).
- **Check before use:** weights for the balance, buffers for the pH meter, system suitability for HPLC.
- **Keep all the data,** including failed runs. A failing result starts an investigation. It is not simply tested again until it passes. [1]

## Self-check questions

1. A freeze-dried cake must contain less than 1 % water. Which instrument do you choose, and why not the other moisture method?
2. A tablet disintegrates in 5 minutes but fails dissolution. How is that possible?
3. A vial passes the sterility test but fails endotoxin. What could have happened?
4. Which three instruments would you use to prove that a drum of white powder is the right material and is clean?
5. Why does the airborne particle counter give a result in seconds, while the microbial air sampler needs days?
6. On the HPLC picture, trace the path of the solvent from bottle to detector.

## Sources

1. **US eCFR, 21 CFR Part 211 Subpart I, Laboratory controls** (§§ 211.160, 211.165, 211.167). https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-I
2. **WHO Technical Report Series 957, Annex 1, Good practices for pharmaceutical quality control laboratories** (equipment list in the appendix). https://gmp-compliance.org/files/guidemgr/WHO_TRS_957_Annex1.pdf The selection of the 26 instruments was checked against this list. Instruments for sterile products, biologics and cleanroom monitoring were added, because manufacturers need them too.

### General knowledge (verify before formal use)

- The product test table, "Easy to mix up", "Other QC equipment" and the qualification line under the rules.
- How the airborne counter detects particles, the 4-hour settle plate limit shown on the picture, and the blood osmolality figure.
- The videos. They follow the same sources as the text, with general knowledge for routine steps and example numbers.
- The shape and layout of the drawn instruments. They were modelled from the sources and general knowledge of typical instruments, not copied from any one maker.
