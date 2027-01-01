# LC-MS (mass spectrometer)

[All QC instruments](../../README.md) · [Qualification scripts](qualification.md)

![Labelled picture of a LC-MS (mass spectrometer)](picture.jpg)

**Used for**

- Confirming identity by **molecular mass**, for example a peptide or an antibody.
- Finding out what an unknown impurity is.
- Measuring traces too small for a UV detector.

**How it works.** An LC separates the sample first. The electrospray source turns the liquid into tiny charged droplets, which dry and leave charged molecules (ions). The quadrupole can select one mass-to-charge ratio (m/z), and the collision cell can break ions into fragments. The pulser then kicks ions up a flight tube: light ones return first and heavy ones last, so flight time gives the mass. This picture shows a Q-TOF. QC labs also use simpler single and triple quadrupole models, which have no tall flight tube. [1]

**Watch one full run, step by step, with sound (1 min 43 s).** Click the picture:

[![Play the video: LC-MS (mass spectrometer)](video-cover.jpg)](how-it-works.mp4)

**Full forms.** LC-MS = Liquid Chromatography-Mass Spectrometry; LC = Liquid Chromatography; m/z = Mass-to-Charge Ratio; Q-TOF = Quadrupole Time-Of-Flight; TOF = Time-Of-Flight; QC = Quality Control; UV = Ultraviolet.

**What the analyst checks.** Mass calibration, clean source, good vacuum.

**Qualification.** [IQ, OQ and PQ test scripts for this instrument](qualification.md) (3 own scripts, plus the shared ones).

## Sources

Read on 30 Dec 2026.

1. **Agilent, TOF and Q-TOF LC/MS concepts guide** (ion path, pulser, flight tube, ion mirror). https://www.ucl.ac.uk/chemistry/sites/chemistry/files/g3335-90231_tof_q-tof_concepts_0.pdf

The line "What the analyst checks" is general knowledge unless a source number says otherwise, so verify it before formal use.
