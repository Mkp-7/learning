# Disintegration tester: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pharmacopoeia fixes stroke, temperature and the size of tubes and mesh. So one OQ script measures them all.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-DT-1 |
| PQ | none | PQ-DT-1 |

## DT: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Basket parts:** Measure tubes, discs and mesh opening with a calliper or gauge. | Mesh 1.8 to 2.2 mm [1] [2] |
| IQ-4 | **Bath:** Fill, check for leaks, check circulation. | No leak |

## DT: own scripts

### OQ-DT-1: Movement, temperature and timer verification

**Objective:** To verify that the basket moves and the bath heats as the pharmacopoeia asks.

**Prerequisites:** Stopwatch, ruler or height gauge, calibrated thermometer.

**Procedure:**

1. **Strokes:** count for three minutes at each station and divide by three.
2. **Stroke length:** measure the highest and lowest point of the basket.
3. **Position:** measure the mesh below the surface at the top, and above the bottom at the lowest point.
4. **Temperature:** measure each beaker at the start and after 60 minutes.
5. **Timer:** run 5 and 30 minutes.

**Acceptance criteria:**

- Strokes: 29 to 32 per minute [2]
- Stroke length: 53 to 57 mm [2]
- Position: at least 15 mm below the surface and 25 mm above the bottom [2]
- Temperature: 37 ± 2 °C [2]
- Timer: within 1 to 2 seconds per 5 minutes, basket lifts at the end (typical)

### PQ-DT-1: Test of known tablets

**Objective:** To show that the tester gives the right decision.

**Prerequisites:** OQ passed. A batch that passes, and slow tablets if you have them.

**Procedure:**

1. Test six tablets of each kind on every station.

**Acceptance criteria:**

- Same decision as the reference result

**When to repeat.** Once a year; temperature is recorded in every test.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |

## Sources

Read on 30 and 31 Dec 2026.

1. **Qualification of laboratory equipments** (slides: hardness, friability and disintegration testers). https://www.slideshare.net/VaishaliDandge/qualification-of-laboratory-equipments-249516111
2. **Harmonised pharmacopoeia text, Disintegration** (PMDA copy). https://www.pmda.go.jp/files/000276109.pdf
