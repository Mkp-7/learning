# Headspace gas chromatograph (GC-FID): IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The temperatures and gas flows decide the result. A leak is the most common fault, so the leak test comes first.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-GC-1 to OQ-GC-3 |
| PQ | none | PQ-GC-1 |

## GC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Safety:** Check hydrogen sensor or shut-off, exhaust of hot oven air, space behind the oven. | Installed and tested |
| IQ-4 | **Column and liner:** Record type, length, inner diameter and serial number of the test column, and the type of liner and septum. | As in the protocol |
| IQ-5 | **Gases:** Check type, purity and pressure of carrier gas, hydrogen and air. Check gas filters and leak-test every connection. | Purity as in the manual; no leak |

## GC: own scripts

### OQ-GC-1: Gas and inlet verification

**Objective:** To verify that the gas path is tight and the gas flows are right. A leak spoils every later test, so this script comes first.

**Prerequisites:** Blank ferrule, calibrated pressure meter and gas flow meter.

**Procedure:**

1. **Leak:** close the column outlet and vents, bring the inlet to the test pressure, close the supply and watch the pressure for five minutes.
2. **Pressure:** set 25 psi and read the meter.
3. **Flows:** measure hydrogen, air and make-up gas one by one at the detector.

**Acceptance criteria:**

- Leak: change between −2.0 and +0.5 psi in 5 minutes [1]; European network guide: 15 kPa or less [2]
- Pressure: within 1.2 psi [1]
- Flows: within 10 % of the setpoint or 0.5 mL/min, whichever is larger [1]

### OQ-GC-2: Temperature verification (column oven and headspace sampler)

**Objective:** To verify all heated zones that affect the result.

**Prerequisites:** Calibrated thermometer with a thin probe, test mix.

**Procedure:**

1. **Column oven:** fix the probe near the column, set 100 °C, wait and read for ten minutes. Repeat at 230 °C.
2. **Oven programme:** run the same programme three to six times and compare the retention times.
3. **Headspace:** measure vial oven, loop and transfer line at the setpoints of your method.

**Acceptance criteria:**

- Column oven: within 1.0 % of the setpoint in kelvin, stable within 0.5 °C [1]
- Programme: RSD of retention time 1 % or less [1]; 2 % or less [2]
- Headspace: vial oven, loop and transfer line within 4 °C, vial heater within 2 °C [1]; vial heater within 4 °C [2]

### OQ-GC-3: Injection and detector performance verification

**Objective:** To verify that injector, headspace sampler and detector give steady, correct signals.

**Prerequisites:** Test mix or solvent standards at five levels, six vials with 0.5 % ethanol in water, empty vial. Flame lit and stable.

**Procedure:**

1. **Noise and drift:** record the baseline for 20 minutes.
2. **Injection precision:** inject the test mix six times.
3. **Headspace precision:** run the six ethanol vials.
4. **Carryover:** run the high standard, then an empty vial.
5. **Linearity:** inject the five levels and draw the line.

**Acceptance criteria:**

- Noise 0.10 pA or less, drift 2.50 pA per hour or less [1]
- Injection: area RSD 3 % or less [1] [2]
- Headspace: area RSD 5 % or less [2]
- Carryover: 1 % or less [1]; 0.2 % or less [2]
- Linearity: r² 0.999 or more [2]

### PQ-GC-1: Residual solvent test with a routine method

**Objective:** To show that the real method works on this system and with your product.

**Prerequisites:** OQ passed. Solvent standard at the limit, product with and without a known added amount of solvent.

**Procedure:**

1. Run a blank, the standard six times and the sensitivity solution.
2. Check the resolution of the critical pair.
3. Test the product with and without added solvent and calculate the recovery.

**Acceptance criteria:**

- All limits of the method are met; signal to noise at the limit often 10 or more, RSD often 15 % or less (typical)
- Recovery often 80 to 120 % (typical)

**When to repeat.** Usually once a year. After a change of column only system suitability is needed, not a new OQ.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| FID | Flame Ionisation Detector |
| GC | Gas Chromatography |
| GC-FID | Gas Chromatography with a Flame Ionisation Detector |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| psi | Pound-force per Square Inch, a unit of pressure |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, GC operational qualification** (GC, FID and headspace tests and limits). https://www.agilent.com/cs/library/service/Public/GC%20Hardware_Operational%20Qual-Col2.pdf
2. **EDQM, OMCL Network guideline, Qualification of GC equipment (Annex 2).** https://www.edqm.eu/documents/52006/128968/omcl-annex-2-qualification-of-gc-equipment.pdf/16e74fd7-cdb9-1efc-2514-8d0cf782dc6a
