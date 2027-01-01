# Sterility test pump and canisters: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pump itself is simple, so it has one OQ script. The large part is PQ: proof that the method finds microbes and does not add any.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-STER-1 |
| PQ | none | PQ-STER-1 and PQ-STER-2 |

IQ-8, OQ-2 and OQ-3 are added only if the instrument has a computer or stores electronic records.

## STER: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Pump and place:** Check pump, bottle holder, foot switch and drain. Check that it fits in the isolator or clean bench. | Complete, surfaces can be disinfected |
| IQ-4 | **Canister sets:** Record type, 0.45 µm membrane, sterility certificate and expiry date. | As in the method |
| OQ-1 | **Controls:** test start, stop, foot switch, open pump head and alarms | Each works; pump stops when the head is open (typical) |

## STER: own scripts

### OQ-STER-1: Pump and filtration verification

**Objective:** To verify flow, equal filling, pressure stop and an undamaged membrane.

**Prerequisites:** Stopwatch, two measuring cylinders, water, pressure tool and integrity test of the maker.

**Procedure:**

1. **Flow:** set a low, middle and high speed (maximum for one model is 240 rpm [1]) and collect water for one minute.
2. **Equal split:** pump 200 mL through a set and collect each side.
3. **Pressure stop:** run the pressure sensor test in the menu.
4. **Membrane:** test used sets after the highest volume and speed.

**Acceptance criteria:**

- Flow: within the maker's limit, often 10 % (typical)
- Split: difference 10 % or less (typical)
- Pressure: 37 to 53 psi (2.5 to 3.6 bar) [1]
- Membrane: no defect (typical)

### PQ-STER-1: Method suitability with your product

**Objective:** To show that microbes still grow when your product is tested.

**Prerequisites:** OQ passed. FTM and SCDM, rinse fluid, six named test organisms at 100 CFU or less.

**Procedure:**

1. **Growth promotion:** add each organism to a fresh bottle and incubate up to 3 days for bacteria and 5 days for fungi.
2. **Suitability:** filter the product and rinse, add the organism to the last rinse, add media and incubate up to 5 days. Compare with a control without product.

**Acceptance criteria:**

- Clear growth in every bottle (typical)
- Growth like the control for all organisms (typical)

### PQ-STER-2: Negative control runs

**Objective:** To show that analyst, place and equipment add no microbes.

**Prerequisites:** Method suitability passed. Sterile rinse fluid; decontaminated isolator or clean bench.

**Procedure:**

1. Run at least three full tests with sterile fluid and incubate for 14 days [2].
2. If an isolator is used, put biological indicators (10⁶ spores) at the worst places of the full load and run the hydrogen peroxide cycle three times.

**Acceptance criteria:**

- No growth in any canister
- No indicator grows (typical)

**When to repeat.** Pump service once a year [1]. Method suitability again when product, volume or media change.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| CFU | Colony Forming Unit |
| FTM | Fluid Thioglycollate Medium |
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| psi | Pound-force per Square Inch, a unit of pressure |
| rpm | Revolutions Per Minute |
| SCDM | Soybean Casein Digest Medium |

## Sources

Read on 30 and 31 Dec 2026.

1. **Merck, Steritest Symbio pump user guide** (speed range, pressure sensor test, yearly service). https://b2b.sigmaaldrich.com/deepweb/assets/sigmaaldrich/product/documents/192/650/symbio-user-guide-pf16598en-ms.pdf
2. **Merck, Sterility testing** (membrane filtration, media, 14 days). https://www.sigmaaldrich.com/ID/en/applications/microbiological-testing/sterility-testing
