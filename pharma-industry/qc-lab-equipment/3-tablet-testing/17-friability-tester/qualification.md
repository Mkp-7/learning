# Friability tester: IQ, OQ and PQ Test Scripts

[All QC instruments](../../README.md) · [Qualification master guide](../../qualification-master-guide.md)

**IQ** (Installation Qualification) asks: is it installed correctly? **OQ** (Operational Qualification) asks: does each function work? **PQ** (Performance Qualification) asks: does it work for our own samples, with our own people?

**How to use this page.** Scripts that are the same for every instrument (IQ-1 to IQ-8 and OQ-1 to OQ-3) are written once, in the [master guide](../../qualification-master-guide.md#6-shared-iq-scripts). This page has only what is special: a few extra checks for the shared scripts, and this instrument's own scripts. Every script ends with the same [closing steps](../../qualification-master-guide.md#closing-steps-for-every-script).

**About the limits.** A number in square brackets points to the source at the end of the page. The word "(typical)" means general knowledge, not a checked source. The approved protocol, the maker's specification and the pharmacopoeia in force always decide.

---

[Picture, video and explanation](README.md) · Instrument group B ([what is this?](../../qualification-master-guide.md#3-how-much-testing-does-an-instrument-need))

The pharmacopoeia fixes drum size, speed and number of turns. So one OQ script is enough.

| Phase | Shared scripts | Own scripts |
|---|---|---|
| IQ | IQ-1 to IQ-7 | none |
| OQ | OQ-1 | OQ-FRI-1 |
| PQ | none | PQ-FRI-1 |

## FRI: extra checks in the shared scripts

| Add to | Check | Accept if |
|---|---|---|
| IQ-4 | **Drum dimensions:** Measure inner diameter (283 to 291 mm), depth (36 to 40 mm) and arm radius. | As in the pharmacopoeia [1] |
| IQ-4 | **Surface:** Check that the drum is clear, smooth and free of static dust. | No scratch, no crack |

## FRI: own scripts

### OQ-FRI-1: Rotation and drop verification

**Objective:** To verify speed, number of turns and the free fall of the tablets.

**Prerequisites:** Stopwatch or tachometer, level. Drum size already checked in IQ.

**Procedure:**

1. Count the turns for four minutes.
2. Set 100 turns and count them.
3. Check the level, and watch that tablets fall from the arm on every turn.
4. If there are two drums, run half of one sample in each.

**Acceptance criteria:**

- 25 ± 1 rpm [1] [2]
- Exactly 100 turns, stops by itself [2]
- Level; free fall on each turn (typical)
- Two drums differ by 0.1 to 0.2 % or less (typical)

### PQ-FRI-1: Test of known tablets

**Objective:** To show that the full test gives the right result.

**Prerequisites:** OQ passed. Calibrated balance; about 6.5 g of tablets, or ten tablets if one weighs more than 650 mg [1].

**Procedure:**

1. Dust, weigh, run 100 turns, dust and weigh again.
2. Repeat with a second analyst.

**Acceptance criteria:**

- Loss 1.0 % or less, no broken tablet, both analysts agree [1]

**When to repeat.** Once a year.

---

## Full forms used on this page

| Short | Full form |
|---|---|
| IQ | Installation Qualification |
| OQ | Operational Qualification |
| PQ | Performance Qualification |
| rpm | Revolutions Per Minute |

## Sources

Read on 30 and 31 Dec 2026.

1. **Harmonised pharmacopoeia text, Tablet friability** (PMDA copy). https://www.pmda.go.jp/files/000237659.pdf
2. **Qualification of laboratory equipments** (slides: hardness, friability and disintegration testers). https://www.slideshare.net/VaishaliDandge/qualification-of-laboratory-equipments-249516111
