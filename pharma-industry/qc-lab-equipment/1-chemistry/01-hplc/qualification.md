# HPLC / UPLC system: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group C ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

Each module is tested as one script: pump, temperature, injector, detector. PQ then tests the whole system with a real method.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-8 | none |
| OQ | OQ-1 to OQ-3 | OQ-HPLC-1 to OQ-HPLC-4 |
| PQ | none | PQ-HPLC-1 |

## HPLC: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Modules and column path:** Compare pump, degasser, autosampler, column oven, detector and software with the purchase order. Follow every tube from bottle to waste. | All modules present, serial numbers recorded, no leak at the fittings |
| IQ-5 | **Solvents and waste:** Check solvent tray above the pump, waste bottle in a tray, air extraction or filter caps. | As in the installation manual |
| IQ-8 | **Software link:** Open the chromatography data system and check that each module is seen with the right serial number and firmware. | All modules online, versions recorded |

## HPLC: own scripts

### OQ-HPLC-1: Pump performance verification

**Objective:** To verify that the pump delivers the set flow and solvent mixture, without leaks.

**Prerequisites:** Calibrated flow meter (or volumetric flask and stopwatch), restriction capillary in place of the column, water, water with 0.5 % acetone.

**Procedure:**

1. **Leak:** block the outlet, let the pressure build up, stop the pump and watch the pressure.
2. **Flow:** set 0.5 mL/min, wait for steady pressure and read the flow six times. Repeat at the highest flow you use, for example 5.0 mL/min.
3. **Gradient:** with acetone water in line B and the detector at 265 nm, run steps of 0, 20, 40, 60, 80 and 100 % B, then a straight ramp.

**Acceptance criteria:**

- Leak: pressure drop within the maker's limit, no visible drops (typical)
- Flow: mean within 5 % of the setpoint, RSD 0.50 % or less [1]. Many labs set 2 % (typical)
- Gradient: each step within 2 % of the setpoint, ramp r² 0.999 or more [1]

### OQ-HPLC-2: Temperature verification (column oven and autosampler)

**Objective:** To verify that column and samples are kept at the set temperature.

**Prerequisites:** Calibrated thermometer with a thin probe, vial with water.

**Procedure:**

1. **Column oven:** fix the probe at the column position. Set 40 °C, wait until steady and read every minute for ten minutes. Repeat at 80 °C or your highest setpoint.
2. **Autosampler:** put the probe in a vial with water, set 4 °C, wait at least one hour and read.

**Acceptance criteria:**

- Column oven: within 2 °C at 40 °C and 3 °C at 80 °C, stable within 1.0 °C [1]
- Autosampler: 2 °C to 7 °C at a 4 °C setpoint [1]

### OQ-HPLC-3: Injector performance verification

**Objective:** To verify that every injection has the same volume and leaves nothing behind.

**Prerequisites:** Normal and strong caffeine standard, blank, test column.

**Procedure:**

1. **Precision:** inject the same vial six times and calculate the RSD of area and height.
2. **Carryover:** inject the strong standard, then a blank, and compare the peaks.

**Acceptance criteria:**

- Precision: area RSD 1 % or less, height RSD 2 % or less [1]
- Carryover: area 0.20 % or less, height 0.40 % or less at 20 µL [1]

### OQ-HPLC-4: Detector performance verification

**Objective:** To verify wavelength, noise and linear response of the detector.

**Prerequisites:** Caffeine standards at five levels (or the built-in holmium filter for the wavelength), pure solvent. Lamp on for at least one hour.

**Procedure:**

1. **Wavelength:** scan caffeine and note the positions near 205, 245 and 273 nm.
2. **Noise and drift:** record the baseline for 20 minutes.
3. **Signal to noise:** inject the dilute standard and compare the peak with the noise.
4. **Linearity:** inject the five levels and draw area against concentration.

**Acceptance criteria:**

- Wavelength: each within 2 nm [1]
- Diode array: noise 0.050 mAU or less, drift 5 mAU per hour or less. Variable wavelength: 0.040 and 0.500 [1]
- Signal to noise: 3000 or more in the maker's test [1]
- Linearity: r² 0.999 or more, response factor RSD 5 % or less [1]

### PQ-HPLC-1: System suitability with a routine method

**Objective:** To show that the complete system gives right results with your own method, on more than one day.

**Prerequisites:** OQ passed. Your most demanding method with its column and standard, and a batch with a known result.

**Procedure:**

1. Run a blank, the standard six times and the resolution solution.
2. Check tailing, plates, resolution and RSD against the method.
3. Test the known batch.
4. Repeat on another day, with a second analyst if possible.

**Acceptance criteria:**

- All system suitability limits of the method are met; area RSD often 2.0 % or less for an assay (typical)
- Known batch: difference within the protocol limit, for example 2.0 % (typical)

**When to repeat.** Usually once a year, and after repair of pump, injector or detector (repeat the tests that the repair can affect).

---

## Full forms used on this page

| Short | Full form |
|---|---|
| AU, mAU | Absorbance Unit, Milli-Absorbance Unit |
| HPLC | High-Performance Liquid Chromatography |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| r, r² | Correlation Coefficient, Coefficient of Determination |
| RSD | Relative Standard Deviation (standard deviation ÷ mean × 100 %) |
| UPLC | Ultra-Performance Liquid Chromatography |

## Sources

Read on 30 and 31 Dec 2026.

1. **Agilent, Standard equipment qualification plan for LC** (tests, setpoints and limits). https://www.agilent.com/cs/library/service/public/Standard_EQP_LC.pdf
